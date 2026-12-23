# 第 06 集：绝不让自旋锁持有人休眠——原子模式与并发原语

| 元信息项 | 内容 |
|---|---|
| **标题** | 绝不让自旋锁持有人休眠——原子模式与并发原语 |
| **预计时长** | 18 分 00 秒 |
| **核心源码** | `ostd/src/task/atomic_mode.rs`、`ostd/src/task/preempt/guard.rs`、`ostd/src/irq/guard.rs`、`ostd/src/sync/{spin.rs, rwlock.rs, rcu/mod.rs, wait.rs}`、`ostd/src/cpu/local/{static_cpu_local.rs, cell.rs}` |
| **核心论文** | USENIX ATC '25 *Converos: Practical Model Checking for Verifying Rust OS Kernel Concurrency*（Figure 6、Table 1–2：12 模块 20 个真实并发缺陷与 4 人月投入；Figure 14 `Mutex::try_lock` 提前释放；Figure 15 `RwLock` 26 秒活锁） |

---

## 本集讲解思路与结构总览

本集聚焦内核并发编程中最易引发系统卡死的核心不变量：**如何用 Rust 类型系统与运行时检查协同约束原子执行上下文，并借助形式化模型检验补齐并发活性与状态机盲区**。

1. **痛点钩子（00:00–01:45）**：还原“持自旋锁休眠/被抢占导致同核永久死锁”的典型事故，说明单靠人工约定难以管住庞大的内核并发路径。
2. **朴素方案翻车（01:45–04:45）**：剖析“先加锁再关抢占”“守卫可跨线程转移”“每核变量裸访问中途迁移”三种常见实现为何必然出事。
3. **核心设计与源码拆解（04:45–14:15）**：沿四条主线逐行拆解 OSTD 并发基础设施：
   - 原子模式基石：`InAtomicMode`、`!Send` 守卫（`DisabledPreemptGuard`/`DisabledLocalIrqGuard`）与 `might_sleep()`；
   - 正序加锁：`SpinLock<T, PreemptDisabled/LocalIrqDisabled>` 与支持 `upread` 的 `RwLock`；
   - 无锁读与安全阻塞：`Rcu<P>` 与 `WaitQueue`/`Waiter`/`Waker`；
   - 每核高速通道：`cpu_local!`（`.cpu_local` 段 + 原子模式借用）与 `cpu_local_cell!`（x86 `gs:` 单指令无锁读写）。
4. **顶会论文缺陷实证与下集预告（14:15–18:00）**：深度复盘 Converos 论文在 Asterinas 中揪出的 `Mutex::try_lock` 提前释放与 `RwLock` 26 秒活锁两个真实案例，引出第 07 集的安全策略注入。

---

## 分段逐字稿

### `[00:00 - 01:45]` 开篇痛点钩子：一颗核心上的永久死锁

**【画面/动效提示】**
深色时间轴画布，聚焦单颗 CPU 核心（CPU 0）。冷青色任务 A 拿到暖红色自旋锁 `lock` 后，误入一个等待队列函数触发休眠；调度器切出任务 A，换上冷青色任务 B（或触发灰绿色硬件中断）。任务 B 试图获取同一把 `lock`，进入红色死循环自旋图标疯狂转动；下方任务 A 处于睡眠态永远等不到 CPU 0 回来释放锁，整颗核心温度图标飙红并彻底冻结。

**【口播】**
内核并发调试里，最让人头疼的事故之一，往往只需要两行看起来极其无辜的代码就能触发。

CPU 0 上，任务 A 刚拿到一把自旋锁，正准备修改一条全局链表。修改到一半，它顺手调用了一个工具函数，而那个函数在某个冷门分支里会申请内存或者等待事件，悄悄让当前任务进入了休眠。调度器立刻把任务 A 切走，换上同样运行在 CPU 0 上的任务 B。巧合的是，任务 B 也需要访问那条链表，于是去抢同一把自旋锁。

死局瞬间形成：任务 B 抱着 CPU 0 死命空转，等任务 A 放锁；可任务 A 已经挂在休眠队列里，只要任务 B 不让出 CPU，任务 A 永远没有机会恢复执行。哪怕没有主动休眠，只要持锁期间被时钟中断强行抢占，或者硬件中断处理程序进来抢同一把锁，整颗核心一样会当场锁死。

在传统 C 语言内核里，规则全靠开发者默念口诀：“拿了自旋锁千万别休眠”“中断要用的锁记得关中断”。可一旦内核膨胀到几万行，函数调用链深达十几层，靠人脑记住每一条路径会不会休眠，几乎是不可能完成的任务。Asterinas 的 OSTD 怎么把这套并发纪律写进 Rust 类型系统，又怎么用模型检验把漏网之鱼全部揪出来？这集我们彻底讲透。

---

### `[01:45 - 04:45]` 朴素方案翻车：顺序、所有权与核间迁移的三重陷阱

**【画面/动效提示】**
画面切分三条并行时间轴，依次演示三种朴素并发实现的翻车现场：
1. 时间轴一（反序加锁）：先执行 `CAS(lock)` 成功，正准备执行 `disable_preempt()` 前被一道闪电（时钟中断）切入，任务被换出，后继任务在同核卡死。
2. 时间轴二（可 `Send` 守卫）：CPU 0 创建关抢占守卫，通过通道把守卫传给 CPU 1 析构；CPU 0 抢占计数永久卡在 `1`，CPU 1 抢占计数下溢成 `-1` 触发暖红色故障。
3. 时间轴三（裸 Per-CPU 访问）：任务在 CPU 0 算出 Per-CPU 槽位地址，中途被迁移到 CPU 1 执行写入，与 CPU 0 上正在运行的新任务同时撞上同一块内存，爆出红色数据竞争警告。

**【口播】**
很多同学初写操作系统内核时，会随手写出三段看似合理的代码，结果全都在多核压力测试里翻了车。

第一处翻车，是反序加锁。有人写自旋锁时，先用一个原子 CAS 指令把锁标志位抢到手，再调用关闭抢占或关闭本地中断的函数。这两条语句之间藏着一个致命的时间窗口：万一刚抢到锁、还没来得及关抢占，时钟中断恰好落下来把当前任务切走，同核上的下一个任务进来抢锁，立刻死锁。正确顺序只能是反过来——先进入不可抢占的原子模式，再去碰锁标志位。

第二处翻车，是把关抢占或关中断的 RAII 守卫当成普通 Rust 结构体，默认允许它实现 `Send`。Rust 的 RAII 确实能保证守卫离开作用域时自动恢复状态，可一旦这个守卫能被发送到另一个线程、甚至在另一颗核心上析构，灾难就来了。抢占禁用计数和中断开关标志都是每颗核心私有的硬件或调度状态。CPU 0 加一、CPU 1 减一，结果 CPU 0 永远无法恢复抢占，CPU 1 的计数直接下溢崩溃。

第三处翻车，出现在每核变量（Per-CPU）上。为了避开全局锁竞争，内核喜欢为每颗 CPU 准备一份私有变量。可如果任务先读了当前核心编号，拿到对应的内存指针，还没来得及写入，调度器就把它迁移到了另一颗核心上。这时它手里攥着的还是旧核心的槽位指针，一笔写下去，正好撞上旧核心正在运行的新任务，立刻酿成静默的数据竞争。

这三处翻车指向同一个根源：内核里的并发安全，离不开对“当前执行流是否处于本核原子模式”的精确刻画。

---

### `[04:45 - 07:15]` 核心基石：`InAtomicMode`、`!Send` 守卫与 `might_sleep()`

**【画面/动效提示】**
左码右图双栏展示。左侧高亮 `ostd/src/task/atomic_mode.rs`、`preempt/guard.rs` 与 `irq/guard.rs` 核心代码；右侧绘制核心状态机：暖红色原子模式护罩（`InAtomicMode`）包裹当前 CPU 执行流，两个入口令牌 `DisabledPreemptGuard` 与 `DisabledLocalIrqGuard` 均挂着醒目的 `!Send` 锁链锚定在当前核心。下方展示一个冷青色任务带着护罩试图跨入 `might_sleep()` 大门，大门瞬间亮起红灯直接触发确定性 Panic 拦截。

**【口播】**
针对这三重陷阱，OSTD 在 `ostd/src/task/atomic_mode.rs` 里提炼出了一个核心抽象——`InAtomicMode`。

`InAtomicMode` 是一个 `unsafe trait`，任何实现了它的类型，都在向编译器作出庄严承诺：只要这个守卫值还活着，当前执行流就严格处于“原子模式”——不会发生任务抢占，不会迁移到其他 CPU 核心，也绝不允许休眠。为了方便通用函数接收各种原子守卫，OSTD 还配套提供了 `AsAtomicModeGuard` trait。

在底层，谁实现了 `InAtomicMode`？主要有两位守门人。第一位是 `ostd/src/task/preempt/guard.rs` 里的 `DisabledPreemptGuard`，创建时把本核的抢占禁用计数加一，析构时减一；之所以用计数器做嵌套，是因为内核里经常在已经关抢占的函数内部再次进入临界区，只有当最外层守卫析构、计数归零时，当前核心才会重新允许调度器切出任务。第二位是 `ostd/src/irq/guard.rs` 里的 `DisabledLocalIrqGuard`，创建时保存当前中断标志并关闭本地中断，析构时按原状态恢复，同样支持多层嵌套而不会误开中断。

注意看它们的字段定义：两者内部都专门放了一个 `PhantomData<*const ()>`（或同等的 `!Send` 标记）。这一行零开销的类型标记，直接剥夺了守卫的 `Send` 能力。只要有人企图把关抢占守卫或自旋锁守卫发给别的线程、或者放进跨线程转移的闭包里，Rust 编译器当场报错，彻底杜绝跨核释放把每核计数搞乱的可能。

```rust
// ostd/src/task/atomic_mode.rs (simplified)
pub unsafe trait InAtomicMode {}

pub trait AsAtomicModeGuard {
    fn as_atomic_mode_guard(&self) -> &dyn InAtomicMode;
}

#[track_caller]
pub fn might_sleep() {
    // Panic immediately if preemption or local IRQ is currently disabled
    debug_assert_eq!(preempt_count(), 0, "sleeping in atomic mode");
}
```

那怎么防止有人在原子模式下不小心调用了休眠函数呢？靠 `might_sleep()`。OSTD 规定，内核中所有可能引发阻塞、让出 CPU 或进入睡眠队列的接口，入口第一件事就是调用 `might_sleep()`。它会检查当前核心的原子模式嵌套状态——只要抢占被关着或者本地中断被关着，哪怕本次调用其实不必真正睡下去，函数也会当场触发确定性 panic，并顺着 `#[track_caller]` 精准报出违规调用者的行号。这样一来，原本需要特定极端时序才会偶发的幽灵死锁，在开发测试的第一时间就被提前抓了个现行。

---

### `[07:15 - 09:45]` 正序加锁：`SpinLock` 策略泛型与 `RwLock` 可升级读锁

**【画面/动效提示】**
左侧展示 `ostd/src/sync/spin.rs` 与 `rwlock.rs` 的关键定义；右侧用 Mermaid 流程对比 `SpinLock<T, PreemptDisabled>` 与 `SpinLock<T, LocalIrqDisabled>` 的加锁/解锁对称流程（先建原子守卫 -> 再 CAS 抢锁 -> 逆序释放），下方附带 `RwLock` 三态流转图（普通读 `read` / 独占写 `write` / 唯一可升级读 `upread` -> 平滑升级 `upgrade`）。

```mermaid
flowchart LR
    subgraph LockOrder["OSTD SpinLock Acquire & Release"]
        A["1. Enter Atomic Mode (PreemptDisabled / LocalIrqDisabled)"] --> B["2. Atomic CAS Acquire Lock"]
        B --> C["Critical Section (Guard is !Send + InAtomicMode)"]
        C --> D["3. Release Lock Flag"]
        D --> E["4. Drop Atomic Guard"]
    end
```

**【口播】**
有了 `InAtomicMode` 作为底座，OSTD 的锁原语设计就顺理成章了。先看 `ostd/src/sync/spin.rs` 里的 `SpinLock<T, G>`。

这里的第二个泛型参数 `G` 实现了 `SpinGuardian` trait，默认是 `PreemptDisabled`，如果这把锁会被硬件中断处理程序访问，声明时就写成 `SpinLock<T, LocalIrqDisabled>`。

调用 `lock()` 时，OSTD 严格执行正序流程：第一步，先调用 `G::guard()` 构造出对应的原子模式守卫，把抢占或本地中断关死；第二步，才在循环里用原子交换指令去抢占锁标志位。抢锁成功后，返回的 `SpinLockGuard` 内部直接持有着这个原子模式守卫。因此，`SpinLockGuard` 自动继承了 `!Send`，也自动实现了 `AsAtomicModeGuard`。退出临界区析构时，先释放锁位，再由 Rust 字段析构顺序自动释放原子模式守卫，严丝合缝。

再看读多写少场景下的 `ostd/src/sync/rwlock.rs`。除了常规的 `read()` 和 `write()`，OSTD 的 `RwLock` 还提供了非常实用的可升级读锁——`upread()`，返回 `RwLockUpgradeableGuard`。

为什么需要可升级读锁？内核里经常遇到“先查表，查到需要修改再改写”的模式。如果先拿普通读锁，查完发现要改，只能释放读锁再去抢写锁；可就在释放和重抢的缝隙里，表项可能早已被别的核改掉了，你不得不从头重查。如果允许两个普通读者同时原地升级成写锁，双方互等对方放读锁，又会立刻死锁。`upread()` 折中得恰到好处：同一时刻全局只允许存在一个可升级读者，它能和任意数量的普通读者并发读取；一旦确认需要修改，调用 `upgrade()` 等待在场普通读者退出，就能原子地平滑切换为独占写锁，既保留了读并发，又消除了间隙失效和双向升级死锁。

---

### `[09:45 - 12:00]` 无锁读与安全阻塞：`Rcu<P>` 与 `WaitQueue`

**【画面/动效提示】**
上下分屏动效：
- 上半屏演示 `Rcu<P>`：多个冷青色读者携带暖红 `InAtomicMode` 令牌直接指向旧对象读取（零锁竞争）；写者生成新对象并原子切换指针，旧对象进入淡出等待区，待所有旧读者退出原子模式跨过宽限期（Grace Period）后安全回收。
- 下半屏演示 `WaitQueue`：任务先通过 `Waiter` 把自己登记进等待队列，再复查条件，条件不满足才调用 `might_sleep()` 休眠；并发到达的 `Waker` 精准唤醒该 `Waiter`，规避丢失唤醒窗口。

**【口播】**
当读并发极高、连维护读写锁的原子引用计数都嫌太重时，OSTD 提供了 `ostd/src/sync/rcu/mod.rs` 里的 `Rcu<P>`。

读-拷贝-更新的核心要求，是读侧临界区里不能发生调度切换，否则宽限期没法界定。OSTD 把这条约束直接写进了函数签名：调用 `rcu.read(&guard)` 必须传入一个 `InAtomicMode` 守卫的借用。返回的数据引用，生命周期严格绑定在 `&guard` 上。读侧全程不需要改写任何共享缓存行，多核并发读几乎是零竞争；写侧修改数据时，先构造好新对象再原子替换指针，旧对象则像第 04 集见过的 `RcuDrop` 那样，等到所有核心都经过一次宽限期、确保在场读者全部退出原子模式后，再安全释放内存。

有不用睡的同步原语，自然也有需要休眠等待的同步原语，那就是 `ostd/src/sync/wait.rs` 里的 `WaitQueue`、`Waiter` 和 `Waker`。

内核写阻塞等待最容易踩的坑叫“丢失唤醒”：线程 A 检查条件发现不满足，正准备挂进队列睡觉，线程 B 恰好在这半微秒间把条件置为满足并喊了一声唤醒；接着线程 A 才把自己塞进队列沉沉睡去，从此再也没人喊它。`WaitQueue` 把等待过程拆成 `Waiter` 和 `Waker` 配对操作，底层用原子状态位记录唤醒信号是否已经到达，并通过 `wait_until` 模式强制“先将 `Waker` 入队、再复查条件、仍不满足才由 `Waiter` 休眠”。即便唤醒信号在复查条件与真正睡眠的缝隙间提前到达，原子状态位也会立刻接住这次信号，让 `Waiter` 直接返回而不陷入沉睡，从结构上关死了丢失唤醒的窗口。而最关键的一笔在于，`Waiter` 的睡眠入口严格调用了 `might_sleep()`——只要调用方手里还攥着一把自旋锁或者关着中断，代码根本走不到真正的调度切换，当场就会被拦截下来。

---

### `[12:00 - 14:15]` 每核高速通道：`cpu_local!` 与 `cpu_local_cell!`

**【画面/动效提示】**
左侧高亮 `ostd/src/cpu/local/static_cpu_local.rs` 与 `cell.rs` 的宏用法对比；右侧展示 `.cpu_local` 链接段在启动时被复制成 CPU 0、CPU 1、CPU 2 三份独立副本，暖红色 `gs:` 段基址寄存器分别指向各自副本。演示两种路径：
1. `cpu_local!` 存放复杂结构体，必须传入 `&guard: &dyn InAtomicMode` 才能借出 `&T`；
2. `cpu_local_cell!` 存放标量计数器，直接编译为单条 x86 汇编指令 `addq $1, %gs:offset`，无需关抢占即可安全执行。

**【口播】**
最后来看看怎样安全地解决开篇提到的第三处翻车——每核变量。OSTD 在 `ostd/src/cpu/local/` 下给出了两套各司其职的宏：`cpu_local!` 和 `cpu_local_cell!`。

先看 `cpu_local!`。它把静态变量放进专门的 `.cpu_local` 链接段，系统启动时按核心数量克隆多份，并把每颗核心的专属基址存进架构寄存器里——在 x86-64 上就是 `gs` 段基址寄存器。当你需要访问一个复杂结构体的每核实例时，调用 `MY_VAR.get_with(&guard)`，函数同样强制要求你递交一个 `InAtomicMode` 守卫引用。因为守卫保证了借用期间不会发生核间迁移，拿到的不可变引用 `&T` 在整个生命周期内都稳稳指向当前核心自己的副本，绝不会跑到别的核心去串门。

```rust
// ostd/src/cpu/local/ (usage pattern)
cpu_local! {
    static PER_CPU_CACHE: SpinLock<LocalCache> = SpinLock::new(LocalCache::new());
}

cpu_local_cell! {
    static IRQ_NEST_LEVEL: u32 = 0;
}

// Complex per-CPU access requires an InAtomicMode guard
let guard = disable_preempt();
let cache = PER_CPU_CACHE.get_with(&guard);

// Scalar per-CPU access compiles to a single gs:-relative instruction
IRQ_NEST_LEVEL.add_assign(1);
```

可如果每核变量只是一个简单的整数计数器，比如统计中断次数或者抢占层数，每次读写都要先关抢占再开抢占，既啰嗦又有额外开销。这时就轮到 `cpu_local_cell!` 出场了。

它专门面向整型、指针等原生标量类型，底层直接生成基于 `gs:` 段寄存器相对寻址的单条 x86 机器指令，比如一条 `mov` 或 `add` 指令直接完成寻址加读写。单条指令在 CPU 硬件层面天然不可被抢占打断——指令执行前如果发生迁移，它就在新核上操作新核的 `gs:` 槽位；指令执行完再迁移，旧核的数据早已写完。连抢占都不用关，零锁开销、绝对安全。

---

### `[14:15 - 18:00]` Converos 论文实证与下集预告：20 个并发缺陷与 26 秒活锁

**【画面/动效提示】**
切入 USENIX ATC '25 **Converos** 论文实证面板：
- 顶部数据栏高亮：**12 个核心并发模块**、**4 人月投入**、**20 个真实深层并发缺陷**、**规约/代码比 0.3–2.3**。
- 左侧代码对照框（对应 Converos Figure 14）：标红 `Option::then_some` 误用，动画展示 `MutexGuard` 被提前构造又立刻 `Drop` 强行解锁的错误时序，随后切换为惰性求值的 `then` 修复版。
- 右侧时序图（对应 Converos Figure 15）：多核读写线程在 `RwLock` 上高频交错竞争，写者不断自旋退让，计时条一路飙升至 **26 秒活锁** 标红告警。
- 结尾 20 秒切回 Framekernel 全景架构图，点亮“原子模式与并发原语”模块，镜头移向下一集“安全策略注入（调度器与分配器）”。

**【口播】**
讲到这里，你可能会产生一个错觉：有了 Rust 借用检查、`InAtomicMode` 和 `!Send` 守卫，内核并发是不是就已经高枕无忧了？

答案是远远不够。Rust 类型系统能极其出色地消灭数据竞争和内存破坏，却管不了业务逻辑层面的死锁、活锁和状态机疏漏。在 USENIX ATC '25 上，Asterinas 团队发表了另一篇重磅论文 **Converos**，专门用 PlusCal 和 TLA+ 对 Rust 内核并发模块做实用化模型检验。

Converos 没有去写一份大而全、动辄膨胀十倍的庞大形式化证明，它采用多层次多粒度规约，配合支持缺失事件的增量一致性校验，把规约与源码的行数比控制在 0.3 到 2.3 之间。团队仅投入 4 人月，检验了 Asterinas 的 12 个核心并发模块，竟然实打实揪出了 **20 个深层真实并发缺陷**。

我们挑论文里最发人深省的两个案例来看。

第一个案例，是论文 Figure 14 披露的 **`Mutex::try_lock` 提前释放缺陷**。开发者在实现尝试加锁逻辑时，随手写了一句 `condition.then_some(MutexGuard::new(self))`。熟悉 Rust 标准库的朋友一眼就能看出暗雷：`then_some` 是及早求值的，不管前面的 `condition` 是真是假，括号里的 `MutexGuard::new(self)` 都会被立刻执行！如果此时锁明明被别人拿着、`condition` 为假，这个刚构造出来的临时 `MutexGuard` 会瞬间被丢弃并触发 `Drop`——直接把别人正在持有的互斥锁给强行解开了！互斥不变量瞬间崩塌，而编译器全程绿灯放行。把这个调用换成惰性求值的 `then(|| MutexGuard::new(self))`，缺陷才彻底消除。

第二个案例，是论文 Figure 15 曝光的 **`RwLock` 26 秒活锁缺陷**。在多核高并发场景下，多个读者和试图获取写锁或升级锁的线程在状态位更新时形成了极隐蔽的循环退让：每当写者准备接管时，总有新涌入的读者把状态位改走，迫使写者反复重试却始终进不去临界区。模型检验顺着状态空间把这条极端交错路径精准揪了出来，实测复现时竟然造成了长达 **26 秒的活锁停顿**。靠人工压测，这种 Bug 可能藏在代码库里几年都未必能稳定复现，而 Converos 帮团队定位根因并彻底重构了唤醒与状态流转逻辑。

这两个案例给所有系统工程师敲响了警钟：用 `InAtomicMode` 和类型系统锁死内存安全与上下文纪律，再用模型检验扫清并发活性与逻辑死角，两股力量合在一起，才是高可靠操作系统内核的真正护城河。

到现在为止，硬件敏感资源、物理内存、特权切换、设备驱动和并发原语都已经稳稳立住了。不过内核里还有两个极其核心、又经常需要根据业务定制算法的组件——任务调度器和内存分配器。既然要把它们留在纯 Safe Rust 的上层策略空间里自由替换，如果有人写出了一个带 Bug 甚至故意作恶的坏调度器，把同一个任务同时派给两颗核心去跑，OSTD 该怎么在不信任它们的前提下守住底线？下一集，我们拆解 OSTD 的安全策略注入机制。我们下集见。

---

## 参考源码与论文核验清单

- **源码核验**：
  - `ostd/src/task/atomic_mode.rs`：`unsafe trait InAtomicMode`、`AsAtomicModeGuard`、`might_sleep()`
  - `ostd/src/task/preempt/guard.rs`：`DisabledPreemptGuard`（`!Send` + `InAtomicMode`）
  - `ostd/src/irq/guard.rs`：`DisabledLocalIrqGuard`（`!Send` + `InAtomicMode`）
  - `ostd/src/sync/spin.rs`：`SpinLock<T, PreemptDisabled / LocalIrqDisabled>`、`SpinGuardian`、先入原子模式再抢锁
  - `ostd/src/sync/rwlock.rs`：`RwLock`、`upread()`、`RwLockUpgradeableGuard`
  - `ostd/src/sync/rcu/mod.rs`：`Rcu<P>`、读侧绑定 `InAtomicMode` 守卫与宽限期回收
  - `ostd/src/sync/wait.rs`：`WaitQueue`、`Waiter`、`Waker` 与 `might_sleep()` 检查
  - `ostd/src/cpu/local/{static_cpu_local.rs, cell.rs}`：`cpu_local!`（`.cpu_local` 链接段、`get_with(&guard)`）与 `cpu_local_cell!`（x86 `gs:` 单指令无锁访问）
- **论文核验**：
  - USENIX ATC '25 *Converos: Practical Model Checking for Verifying Rust OS Kernel Concurrency*：Figure 6 & Table 1–2（12 个核心并发模块、4 人月、20 个真实并发缺陷、规约/代码比 0.3–2.3）、Figure 14（`Mutex::try_lock` `then_some` 误用导致提前释放）、Figure 15（`RwLock` 26 秒活锁）

## PR Review 关注点

1. **技术准确性**：核对 `Mutex::try_lock` 误用 `then_some` 导致临时 `MutexGuard` 提前 `Drop` 解锁的机制描述与 Converos Figure 14 一致；核对 `cpu_local!`（需 `InAtomicMode` 守卫）与 `cpu_local_cell!`（`gs:` 单指令无锁）的适用边界区分清晰。
2. **节奏与视觉**：第 03 段按“原子模式基石 → 锁原语 → RCU 与等待队列 → 每核变量”四小节递进，每节配独立动效或 Mermaid 图解，避免抽象概念堆叠。
3. **术语与色彩规范**：全文不含 `U+6808` 对应汉字，无禁用黑话与对比套话；动效提示统一遵守暖红=OSTD/`unsafe` TCB、冷青=Safe Rust 内核服务、灰绿=用户态/硬件中断。
