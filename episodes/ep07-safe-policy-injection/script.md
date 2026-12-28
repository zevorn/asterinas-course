# 第 07 集：连调度器和分配器都不信任——OSTD 安全策略注入

## 元信息

| 项目 | 内容 |
|---|---|
| **标题** | 连调度器和分配器都不信任：OSTD 安全策略注入 |
| **预计时长** | 16–18 分钟（纯口播约 4,100 字） |
| **核心机制** | `Scheduler` / `LocalRunQueue` 安全策略注入、`switched_to_cpu` 原子防线、`GlobalFrameAllocator` 与 `Frame::from_unused` / `MetaSlot` 二次校验、`GlobalHeapAllocator` 与 `HeapSlot` 线性令牌 / `Slab` 切分 |
| **核心论文** | USENIX ATC '25 *Asterinas: A Linux ABI-Compatible, Rust-Based Framekernel OS with a Small and Sound TCB*（Table 4/5/6、Table 8） |
| **色彩语义** | **暖红** = OSTD / `unsafe` TCB，**冷青** = Safe Rust 内核服务与外部策略，**灰绿** = 用户态进程与外部输入 |

---

## 本集讲解思路与结构总览

传统操作系统中，调度器、物理页帧分配器与内核堆分配器天然属于核心可信计算基（TCB）：它们一旦出错，双核并发执行同一线程、物理页重复分配或堆块别名冲突都会瞬间击穿内存安全。如果把这些高频演进的策略算法全部塞进 OSTD，暖红色 TCB 就会失控膨胀；可如果把它们挪到冷青色 Safe Rust 层，一个存在逻辑缺陷的策略又可能反向诱发 OSTD 内部未定义行为（UB）。

本集围绕 OSTD **“机制归框架、策略归外层、边界做二次校验”** 的零信任策略注入原理展开，按四段式结构解析：

| 阶段 | 时间范围 | 核心议题 | 关键机制 / 数据 |
|---|---|---|---|
| 一、痛点钩子 | `00:00 - 01:45` | 纯安全 Rust 写的调度器与分配器，为何依然能把内核安全边界击穿 | 逻辑缺陷诱发底层内存破坏 |
| 二、朴素方案翻车 | `01:45 - 04:45` | 机制与策略耦合、直接信任外部策略返回值导致的三类灾难 | 双核踩踏执行帧、物理页重分配、裸指针别名 |
| 三、核心机制与三道零信任防线 | `04:45 - 14:15` | 调度器、页帧分配器、堆分配器三大安全注入接口与边界校验原理 | `switched_to_cpu`、`Frame::from_unused`、`HeapSlot` 线性令牌 |
| 四、论文实测与下集预告 | `14:15 - 17:30` | USENIX ATC '25 策略注入 API 总结与二次校验开销实测 | Table 4/5/6、Table 8（6.7% / 0.6% / 0.7%） |

---

## 分段逐字脚本

### `[00:00 - 01:45]` 开篇痛点钩子：纯 Safe Rust 策略也能炸穿内核？

**【画面/动效提示】**
深色画布，左侧出现一个带有冷青色 `#![deny(unsafe_code)]` 徽标的策略模块 `BadScheduler`，它在调度决策里故意把同一个 `Arc<Task>` 同时派发给 CPU 0 和 CPU 1。镜头拉近，两颗 CPU 图标沿箭头冲向同一块暖红色 `Kernel Execution Frame` 区域，两串寄存器保存帧迎头相撞，触发红色告警与内存碎片爆裂动效。

**【口播】**
假设你在 Asterinas 里写了一个全新的进程调度器，通篇加上 `#![deny(unsafe_code)]`，借用检查器一路绿灯，一行 `unsafe` 都没写。

可如果这个调度器里藏着一个逻辑漏洞，把同一个内核任务同时派发给了 CPU 0 和 CPU 1，会发生什么？两颗核心会同时加载同一套上下文，同时踩在同一块内核执行帧内存上压入局部变量、保存返回地址。几纳秒之内，返回地址被另一颗核心覆盖，整个内核直接跳进非法地址。

再换一个场景。你用纯安全 Rust 写了一个页帧分配器，某次链表计算出错，把正在存放内核页表的物理地址 `0x1000_2000` 再次分配出去交给用户进程。用户态往里面随便写几个字节，就能直接改写内核页表完成提权。

调度器、页帧分配器、堆分配器天天要改算法做调优，Asterinas 想把它们全部请出暖红的 OSTD 特权层，放进冷青的安全服务层。可一旦外层策略出了逻辑漏洞，OSTD 怎么保证自己绝不会被拖下水？

---

### `[01:45 - 04:45]` 朴素方案翻车：信任策略与包揽策略的死胡同

**【画面/动效提示】**
画面左右分屏。左半屏展示“方案 A：把三大策略全塞进暖红 OSTD”，CFS、EEVDF、Buddy、Slab 不断涌入暖红框，原本精简的 1 万行 TCB 像气球一样膨胀把屏幕染红。右半屏展示“方案 B：拆到冷青层但直接信任返回值”，三条虚线从冷青模块刺入暖红 OSTD，分别标注“双核同任务”“重复 Paddr”“伪造 `*mut u8`”，每条都在暖红区炸出 UB 红色警示牌。

**【口播】**
传统操作系统和早期 Rust 内核面对这三个组件，通常会走进两条死胡同。

第一条路，直接把调度器、页帧分配器和堆分配器全部收编进特权核心，承认它们属于 TCB。代价很直接：现代调度器要支持实时任务、公平调度、负载均衡；页帧分配器要兼顾 NUMA 与反碎片；堆分配器要针对业务负载反复调优。把这些高频迭代的算法全塞进暖红区，OSTD 很快会膨胀成几万行难以审计的庞然大物，框内核极小 TCB 的根基立刻瓦解。

第二条路，把策略抽象成 Trait 放到冷青层，让开发者自由实现并注册进来。但如果照搬传统朴素接口，翻车只会更快。

看 Rust 标准库的 `GlobalAlloc`，它之所以必须是 `unsafe trait`，正因为 `alloc` 直接返回裸指针 `*mut u8`。只要外层堆分配器把偏移量算错，把同一块内存交出两次，OSTD 一旦把它转成 `&mut T`，独占可变别名不变量瞬间崩溃。页帧分配器同理，外层返回一个整数物理地址 `Paddr`，OSTD 若不加核验就包装成 `Frame`，一次重分配就能造出两个指向同一物理页的所有权句柄。调度器更是隐蔽，迁移任务时少摘除一次队列，同一个 `Arc<Task>` 就会在两颗核心上并发执行。

因此，OSTD 确立了一条极其冷酷的设计哲学：**连调度器和分配器都绝不信任**。策略选择权交给冷青层，安全底线校验牢牢握在暖红边界。外部策略写得再烂，最多引发卡顿、饿死或主动 panic，绝不可能制造出哪怕一条内存安全漏洞。

```mermaid
flowchart LR
    subgraph SafeLayer["冷青层：Safe Rust 外部策略（不可信）"]
        S1["调度策略<br/>Scheduler&lt;Task&gt;"]
        S2["页帧策略<br/>GlobalFrameAllocator"]
        S3["堆策略<br/>GlobalHeapAllocator"]
    end

    subgraph OstdBoundary["暖红层：OSTD 边界二次校验（TCB）"]
        V1["switched_to_cpu<br/>AtomicBool 状态拦截"]
        V2["Frame::from_unused<br/>MetaSlot 原子状态核验"]
        V3["HeapSlot<br/>私有构造线性令牌"]
    end

    subgraph Hardware["底层硬件与内核核心机制"]
        H1["上下文切换与内核执行帧"]
        H2["物理页帧与页表映射"]
        H3["Rust GlobalAlloc 堆内存"]
    end

    S1 -->|"推荐下一个 Task"| V1 --> H1
    S2 -->|"返回候选 Paddr"| V2 --> H2
    S3 -->|"交出 HeapSlot 所有权"| V3 --> H3
```

---

### `[04:45 - 08:00]` 核心机制一：调度器注入与 `switched_to_cpu` 阻断双核并发执行

**【画面/动效提示】**
双栏原理与时序联动视图。左侧展示极简概念契约卡：
```rust
inject_scheduler(&'static dyn Scheduler<Task>)  // 纯 Safe 策略注册
// OSTD 边界：Acquire 自旋接管 -> context_switch -> after_switch Release 释放
```
右侧同步呈现双核时间轴动画：CPU 0 正在运行 `Task A`（`switched_to_cpu = true`），坏调度器把同一个 `Task A` 派给 CPU 1；CPU 1 撞上 `swap(true, Acquire)` 返回 `true`，被挡在自旋等待屏障外；直到 CPU 0 完成上下文切换、彻底离开 `Task A` 的内核执行帧并在新任务上下文中执行 `store(false, Release)`，CPU 1 才安全接管。

**【口播】**
先看调度器注入机制。OSTD 将调度决策彻底抽象成了纯安全的 `Scheduler` 与 `LocalRunQueue` 接口，并对外提供统一的注册入口 `inject_scheduler`。像 Asterinas 主内核里复杂的实时调度类、公平调度类与空闲调度类，全部作为冷青层策略挂进框架。每到调度时机，OSTD 只向外部策略问一句：“当前核心下一个建议运行哪个 `Arc<Task>`？”

真正守住安全底线的关卡，埋在暖红层的任务切换边界里。OSTD 为每个 `Task` 维护了一个对外完全不可见的原子布尔标志——`switched_to_cpu`。

当坏调度器出现逻辑失误，把正在 CPU 0 上运行的 `Task A` 同时递给了 CPU 1，边界校验立刻介入。这里藏着两个缺一不可的关键细节。

第一个细节是 `Acquire` 与 `Release` 内存序配对。CPU 1 在加载 `Task A` 的上下文之前，必须先对 `Task A` 的 `switched_to_cpu` 执行 `Acquire` 语义的原子交换操作，试图把标志置为 `true`。只要 CPU 0 还没切走，原子交换返回的旧值就是 `true`，CPU 1 只能原地自旋等待，绝不会越界加载 `Task A` 的寄存器或触碰它的执行帧。

第二个细节是释放时机。CPU 0 绝不能在底层汇编上下文切换完成之前就把 `switched_to_cpu` 清零，否则 CPU 1 立刻冲进来，两颗核心照样踩在同一份执行帧上。OSTD 必须等到上下文切换彻底结束、CPU 0 已经稳稳站在新任务 `Task B` 的执行帧上之后，才在切换收尾阶段对退下来的旧任务执行 `Release` 语义的清零存储。

这一对严格的时序与内存序屏障同时达成了两件事：它保证旧核心对寄存器和执行帧的全部写入都对新核心完整可见，也保证最坏情况下坏调度器最多引发自旋挂起，绝无双核踩踏同一执行帧的可能。

---

### `[08:00 - 11:00]` 核心机制二：页帧分配器注入与 `Frame::from_unused` 二次校验

**【画面/动效提示】**
镜头切到物理内存视图。上方是冷青色的安全页帧分配策略（如 Buddy 算法），顶部附极简契约卡：
```rust
trait GlobalFrameAllocator { fn alloc(Layout) -> Option<Paddr>; ... }
Paddr -> Frame::from_unused(paddr, metadata) -> Result<Frame, GetFrameError>
```
下方是暖红色的 OSTD `MetaSlot` 全局线性元数据数组，槽位标出 `UNUSED`（灰）、`IN_USE(ref=1)`（绿）、`RESERVED`（红）。动画模拟坏分配器连续抛出三个非法 `Paddr`：已占用的页表页、越界物理地址、未满足 4KB 页边界要求的地址；它们撞到 `Frame::from_unused` 关卡后全被红叉弹回。

**【口播】**
接着看全局物理页帧分配器的零信任设计。

OSTD 对外暴露的 `GlobalFrameAllocator` 同样是纯安全接口，外部策略通过注解挂入框架。从权限边界来看，外层策略手里既没有裸指针也没有页表权限，它经手的只是整数形式的物理地址 `Paddr`，本质上就是一个不可信的空闲地址记账本。如果这个记账本算错账，把正在使用的物理页重复分出去，或者编造一个 MMIO 区间、越界区间的地址，OSTD 靠什么拦截？

底牌就是第 03 集讲过的全局线性 `MetaSlot` 元数据数组以及 `Frame::from_unused` 校验入口。拿到外层返回的候选 `Paddr` 后，OSTD 绝不轻信，立即在暖红边界执行三道硬核核验。

第一道防线校验地址合法性：检查 `Paddr` 是否满足 4KB 页边界要求，且严格落在启动期登记的合法可用物理内存范围内，MMIO 寄存器区间与内核代码段直接出局。

第二道防线校验独占状态：按线性偏移定位该物理页对应的唯一 `MetaSlot`，对其原子引用计数执行 CAS 操作，确认原值严格等于 `REF_COUNT_UNUSED` 才翻转状态并写入元数据。如果坏分配器把已占用页重复发出来，CAS 立刻失败并抛出 `GetFrameError::InUse` 拦截。

第三道防线守在回收端：外层策略无权主动抢回正在使用的物理页。只有当某个 `Frame` 的全部引用销毁、`MetaSlot` 原子计数归零并完成元数据清理后，OSTD 才会把槽位重置回 `REF_COUNT_UNUSED`，最后回调外层 `dealloc` 通知记账本回收这枚地址。

```mermaid
stateDiagram-v2
    [*] --> UNUSED : "启动登记 / OSTD 确认 ref_count 归零"
    UNUSED --> INITIALIZING : "Frame::from_unused CAS 校验通过"
    INITIALIZING --> IN_USE : "写入 AnyFrameMeta，ref_count = 1"
    IN_USE --> IN_USE : "clone / drop 增减原子引用计数"
    IN_USE --> UNUSED : "ref_count 归零，清理后回调外层 dealloc"
    IN_USE --> IN_USE : "坏策略重复返回同 Paddr -> CAS 失败拦截"
```

---

### `[11:00 - 14:15]` 核心机制三：堆分配器注入与 `HeapSlot` 线性令牌

**【画面/动效提示】**
“线性令牌流水线”概念视图。左侧附极简契约卡：
```rust
trait GlobalHeapAllocator {
    fn alloc(&self, layout: Layout) -> Result<HeapSlot, AllocError>;
    fn dealloc(&self, slot: HeapSlot);
}
```
右侧动效呈现完整生命周期：暖红 OSTD 把整页 `UFrame` 交给 `Slab<const SLOT_SIZE: usize>` 切分成一排发光的 `HeapSlot` 令牌；冷青色外部堆分配器只能把令牌存进空闲链表收发，无法复制也无法伪造；申请 `Box::new` 时外部策略交出 `HeapSlot` 所有权，经暖红 OSTD 校验尺寸与字节边界后转为内存交付调用方。

**【口播】**
三道防线里设计最巧的，是内核堆分配器。

堆分配比页帧分配难管得多。物理页固定 4KB，配一张全局 `MetaSlot` 元数据表开销可控；可堆对象小到 8 字节、16 字节，如果给每个小块都配一张全局元数据表，内存开销会直接爆炸。既不能查全局表，又不能信任裸指针，OSTD 巧妙借用 Rust 的所有权类型系统，造出了一枚不可伪造的**线性令牌**：`HeapSlot`。

纯安全的 `GlobalHeapAllocator` 接口不再返回裸指针：分配时，外层策略必须交出一枚实实在在的 `HeapSlot` 值；释放时，OSTD 再把这枚 `HeapSlot` 原封不动还给分配器。它靠三条编译器与边界协同的铁律，把堆内存漏洞封死在萌芽状态。

第一条铁律：源头受控。`HeapSlot` 的构造函数全部对 OSTD 外部私有。冷青层的堆分配器根本凭空造不出伪造令牌，只能向 OSTD 申请合法的 `UFrame`，再通过框架提供的 `Slab<const SLOT_SIZE: usize>` 将整页切分成一排合法 `HeapSlot`。至于超过单页大小的大对象，外层策略也可以向框架申请连续的 `USegment`，由框架包装成大尺寸 `HeapSlot`。市面上流通的每一枚令牌，源头都经过 OSTD 认证。

第二条铁律：严格线性。`HeapSlot` 既不实现 `Copy` 也不实现 `Clone`。外部分配器在 `alloc` 里把令牌所有权移交出去后，自己手里就彻底失去了这枚令牌。想把同一块堆内存发两次？借用检查器在编译阶段直接报错拦下，从根本上消灭了堆块重复分配与可变别名冲突。

第三条铁律：入口核验。暖红 OSTD 拿到外层交上来的 `HeapSlot` 后，只需做一次极轻量的 `Layout` 检查：确认令牌代表的内存尺寸大于等于请求大小，且起始地址满足字节边界要求。校验通过后才取出底层内存交付给 `Box`、`Vec` 或 `Arc`；如果外层策略偷工减料给小了尺寸，OSTD 当场拦截拒绝，杜绝堆溢出。回收时，框架再把内存重新封装回 `HeapSlot` 交还外层复用或归还整页。

---

### `[14:15 - 17:30]` 顶会论文数据实证与下集预告

**【画面/动效提示】**
深色数据可视化面板弹出 USENIX ATC '25 Table 8 柱状图：`FrameAlloc::alloc` 6.7%、`yield_now` 0.6%、`Box::new` 0.7%，右侧点亮 Table 4/5/6 三大安全策略注入接口总览卡片。最后切回 Asterinas 全景架构图，点亮“策略注入”模块，箭头指向下一站“OSDK 与 100 行内核/Hypervisor”。

**【口播】**
讲完三道零信任防线，系统工程师最关心的问题一定是性能开销：调度切换多做 `switched_to_cpu` 检查，页帧分配查询 `MetaSlot` 做 CAS，堆分配流转校验 `HeapSlot`，会不会把性能拖垮？

我们直接看 Asterinas 发表在 USENIX ATC 2025 论文中的实测数据。论文的 Table 4、Table 5、Table 6 完整总结了这三大安全策略注入接口，而在 Table 8 的微基准开销拆解里，每一道二次校验的额外耗时都非常克制：

- 调度切换路径 `yield_now` 的校验开销，只有 **0.6%**；
- 堆分配路径 `Box::new` 引入 `HeapSlot` 令牌与尺寸核验的开销，只有 **0.7%**；
- 页帧分配路径 `FrameAlloc::alloc` 执行 `Frame::from_unused` 原子校验的开销，是 **6.7%**。

物理页帧分配属于相对低频的操作，而 `Box::new` 和线程切换这类高频热路径的额外开销都被压在了 **1% 以内**。在 Nginx、Redis 和 LMbench 宏基准中，Asterinas 依然保持着与 Linux 宏内核相当的吞吐与延迟，却把调度器、页帧分配器与堆分配器彻底移出暖红 TCB，把全系统 TCB 稳稳压在 **14.0%**。同时，社区贡献新调度算法或定制分配器时，评审者再也不用担心策略逻辑漏洞击穿内核内存安全。

到这里，OSTD 的全部核心安全机制与设计原理已经拼装完毕。下一集我们进入架构验证环节，看看 `cargo-osdk` 怎样接管裸机编译、策略装配与 QEMU 调试流程，并通过 **100 行纯安全 Rust ELF 内核**与 RFC 0003 **100 行纯安全 Rust Hypervisor** 的架构剖析，检验框内核这套设计边界的真实威力。下集见。

---

## 参考机制与论文核验清单

| 核验项 | 参考模块 / 论文出处 | 核验要点 |
|---|---|---|
| 调度器注入接口 | 参考 `ostd/src/task/scheduler/mod.rs` | `inject_scheduler(&'static dyn Scheduler<Task>)`、`Scheduler` 与 `LocalRunQueue` 均为纯 Safe trait |
| 阻断双核并发执行 | 参考 `ostd/src/task/processor.rs` | `Task.switched_to_cpu: AtomicBool`；切入前 `swap(true, Acquire)` 自旋等待，切出离开旧执行帧后 `store(false, Release)` |
| 内核多级调度策略 | 参考 `kernel/core/src/sched/sched_class/mod.rs` | 运行于 `#![deny(unsafe_code)]` 安全服务层 |
| 页帧分配器注入 | 参考 `ostd/src/mm/frame/allocator.rs`、`osdk/deps/frame-allocator/` | 纯 Safe `GlobalFrameAllocator` trait，仅操作整数 `Paddr` |
| 页帧二次校验 | 参考 `ostd/src/mm/frame/{mod.rs, meta.rs}` | `Frame::from_unused(paddr, metadata)` 校验物理范围、4KB 页边界及 `MetaSlot` 原子状态 `REF_COUNT_UNUSED` |
| 堆分配器注入与令牌 | 参考 `ostd/src/mm/heap/{mod.rs, slot.rs, slab.rs}`、`osdk/deps/heap-allocator/` | 纯 Safe `GlobalHeapAllocator`、私有构造且不可复制的线性令牌 `HeapSlot`、`Slab<const SLOT_SIZE: usize>` |
| 论文 API 与性能数据 | USENIX ATC '25 Table 4/5/6 & Table 8 | `FrameAlloc::alloc` 6.7%、`yield_now` 0.6%、`Box::new` 0.7%；总 TCB 占比 14.0% |

## PR Review 关注点

1. **原理讲解定位**：全文聚焦零信任边界校验思想、Acquire/Release 时序屏障与线性令牌类型约束，口播以自然流畅的概念阐述为主。
2. **阻断双核踩踏时序准确性**：确认 `switched_to_cpu` 的 `Release` 清零动作发生在上下文切换完成、CPU 彻底离开旧任务内核执行帧之后，避免提前释放。
3. **线性令牌表述清晰度**：确认 `HeapSlot` 的“私有构造 + 不可 `Clone/Copy` + 入口 `Layout` 尺寸与字节边界校验”三条防线解释清楚，与 `MetaSlot` 逐页元数据表边界分明。
4. **论文数据与术语规范**：核对 USENIX ATC '25 Table 8 三组百分比数据（6.7% / 0.6% / 0.7%）与总 TCB 14.0%；确认全篇遵循暖红/冷青/灰绿三色语义，图解采用 Mermaid，无禁用术语与违禁字符。
