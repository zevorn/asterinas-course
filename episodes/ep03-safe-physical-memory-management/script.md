# 第 03 集：杜绝 UAF 与别名冲突——OSTD 安全物理内存管理揭秘

## 元信息

| 字段 | 内容 |
|---|---|
| 标题 | 杜绝 UAF 与别名冲突——OSTD 安全物理内存管理揭秘 |
| 预计时长 | 18 分钟 |
| 核心源码 | `ostd/src/mm/frame/{meta.rs, mod.rs, untyped.rs, unique.rs, segment.rs}`、`ostd/src/mm/io/mod.rs`、`ostd/src/mm/fault/ex_table.rs` |
| 核心论文 | USENIX ATC '25（Asterinas & KernMiri，Figure 8/9、Table 10）、ACM SOSP '25 Best Paper（CortenMM）、IEEE/ACM ASE '26（KVerus，Table 6） |

## 本集讲解思路与结构总览

本集聚焦 Asterinas 框内核中最核心的内存安全底座——OSTD 物理内存管理子系统，回答一个困扰所有 Rust 操作系统开发者的根本问题：**当物理内存可能同时被内核、用户态进程与外设访问时，如何在不破坏 Rust 别名规则的前提下，让上层全安全代码高效读写物理页帧，同时彻底杜绝释放后使用（UAF）与双重分配？**

全集遵循四段式演进结构：
1. **开篇痛点钩子（00:00 - 01:50）**：从一页物理内存同时充当内核数据结构与外部写入目标的危险场景切入，点出内核物理内存脱离编译器视野后引发的 UAF 与别名未定义行为（Aliasing UB）。
2. **朴素方案翻车（01:50 - 04:50）**：演示两种直觉做法的失败路径——直接发放 `&'static mut [u8]` 切片破坏独占可变前提，以及用全局锁哈希表管理页帧元数据引发多核争用与自举循环依赖。
3. **核心设计与真实源码逐行拆解（04:50 - 14:20）**：分三层展开 OSTD 的解法：
   - Typed（`Frame<M>`）与 Untyped（`UFrame`）物理页帧类型二分法；
   - 64 字节线性数组 `MetaSlot` 与原子引用计数状态机，以及 `Frame::from_unused` 对恶意/错误分配器的防御；
   - `VmReader`/`VmWriter` 字节拷贝抽象与 `.ex_table` 异常表机制。
4. **顶会论文实证与下集预告（14:20 - 18:00）**：串联三篇顶会成果——ATC '25 KernMiri（覆盖 `mm` 100% `unsafe` 块）、SOSP '25 Best Paper CortenMM（取消软件 VMA 树直操 MMU，1.2×–26× 加速与 20 秒 Verus 验证）以及 ASE '26 KVerus（自动生成并向上游合入 21.0% 证明代码），最后引出第 04 集的用户态与内核态边界防护。

---

## 分段逐字脚本

### [00:00 - 01:50] 开篇痛点钩子：当物理内存逃出借用检查器的视野

【画面/动效提示】
深色画布中央出现一块 4KB 物理页帧方块。画面左侧是冷青色标签“Safe Rust 内核服务”，正拿着一个指向该页帧的结构体引用；画面右侧是灰绿色标签“用户态进程”，正通过页表向同一块物理页帧写入随机字节。两个写入箭头在页帧内部相撞，方块瞬间炸裂出红色告警框：`Undefined Behavior: Aliasing Violation & Use-After-Free`。镜头拉远，画面底部浮现暖红色边界线，标注“OSTD 物理内存防线”。

【口播】
大家写普通 Rust 程序时，借用检查器能保证同一时刻绝没有第二个指针同时读写可变引用指向的内存。可一旦走进操作系统内核、直接面对裸露的物理内存，这套护盾瞬间就会出现裂口。

试想一个极其普通的内核场景：系统把一页 4KB 物理内存先给用户态进程当数据缓存，进程退出后内核回收这页内存，转手存放核心页表。如果因为并发漏洞或分配器算错页号，导致用户态旧映射还没撤干净，或者内核里仍有旧指针继续往里写字节，灾难就会立刻爆发。用户态填入的任意数据会直接篡改内核里的布尔值或指针地址，触发释放后使用漏洞，整个内核轻则瞬间崩溃，重则被彻底提权。

更棘手的是，就算没有越界和释放后使用，只要一页物理内存同时暴露给多核用户态或外设硬件，你在 Rust 里哪怕只构造了一个普通的字节切片引用 `&[u8]`，只要硬件在后台改了一个字节，就立刻违反了不可变引用底层内存不得突变的铁律，触发未定义行为，编译器优化随时可能把你的判断分支整个删掉。

在 Asterinas 框内核里，所有内核服务和驱动都强制开启 `#![deny(unsafe_code)]`，连一行 `unsafe` 都不许写。那么，最底层的 OSTD 究竟怎样把危险的物理页帧封装成既无全局锁开销、又能在编译期和运行期彻底封死释放后使用与别名冲突的安全抽象？今天我们直接拆开 OSTD 的物理内存管理源码，把这套机制讲透。

---

### [01:50 - 04:50] 朴素方案翻车：为什么裸切片与全局哈希表都行不通

【画面/动效提示】
画面左右分屏。左屏展示“朴素方案一”：一段高亮代码把物理地址强转成 `&'static mut [u8]`，右侧的灰绿色用户态线程与左侧的冷青色内核代码同时向切片写入，切片边缘泛起暖红色锯齿波纹，弹出 LLVM 优化器误删边界检查的警示动画。随后切换至右屏“朴素方案二”：一个标着 `SpinLock<HashMap<Paddr, Meta>>` 的红色大锁卡在 8 个 CPU 核心面前，8 条并发请求排起长队，同时哈希表扩容箭头指回物理页帧分配器，形成首尾相咬的死循环。

【口播】
在看 OSTD 的真实设计之前，我们先试试用最直觉的两种办法来管理物理页帧，看看它们到底会怎么翻车。

第一种朴素方案很常见：把物理地址加上内核直接映射偏移量，转成裸指针再包装成 `&'static mut [u8]` 或 `&[u8]` 切片，交给上层文件系统和内存管理器读写。

这个想法一跑进多核环境就会翻车。第一，Rust 引用语义极其严格：`&mut T` 要求全局独占，`&T` 要求存活期间底层内存纹丝不动。物理页帧一旦映射给用户态，另一颗核心上的用户代码随时可以改写这页；网卡和磁盘的 DMA 引擎也会绕过 CPU 直接写入。在这种环境下发放 Rust 裸引用，本质上就在持续制造未定义行为。第二，如果一个字节切片既能当用户数据随意涂改，又能强转成内核结构体，内核类型系统的安全不变量就会形同虚设，安全层代码可以通过改写字节伪造非法内核对象。

第二种朴素方案是给每页物理内存建档案：维护一个全局 `HashMap`，键是物理地址，值是元数据与引用计数，外面套一把自旋锁。

这个方案放进生产级多核内核立刻瘫痪。首先，页帧分配和释放处在系统最烫手的热路径上，缺页、文件读写、网络收包每秒吞吐几十万次页帧操作，所有核心挤在一把全局锁外排队，多核扩展性直接归零。其次是循环依赖：哈希表动态扩容需要向内核堆申请内存，堆空间不足又得找页帧分配器要新页帧，新页帧登记元数据又得插进正在扩容的哈希表里，内存吃紧时直接死锁。

这两个坑逼出了 OSTD 物理内存管理的三大支柱：用类型系统把物理页帧严格分成两类，隔离内核对象与原始字节；用启动期铺平的线性元数据数组配合原子状态机，实现无锁、常数时间的生命周期管理；放弃对共享物理页发放裸引用，改用专用读写器配合硬件异常表安全搬运字节。

---

### [04:50 - 07:30] 核心拆解一：Typed 与 Untyped 物理页帧的类型二分法

【画面/动效提示】
画面切换为“左码右图”双栏布局。左侧深色代码窗高亮 `ostd/src/mm/frame/meta.rs` 与 `untyped.rs` 的精简源码；右侧展示两条分拣轨道：上方冷青色轨道标着 `Typed Frame<M>`，里面装着“页表节点”“内核元数据”等带锁图标的结构体，通往用户态与字节读写器的岔路口亮起红色禁止通行标志；下方灰绿色与冷青色交界轨道标着 `Untyped UFrame`，里面装着纯字节块，顺畅接入 `HasVmReaderWriter` 读写器接口。

【口播】
我们先看第一大支柱：Typed 与 Untyped 物理页帧的严格二分。打开 `ostd/src/mm/frame/meta.rs` 和 `untyped.rs`，你会看到 OSTD 定义了两个极其精炼的 trait：

```rust
// ostd/src/mm/frame/meta.rs
pub unsafe trait AnyFrameMeta: Any + Send + Sync + 'static {
    fn on_drop(&mut self, _reader: &mut VmReader<Infallible>) {}

    /// Typed frames return false by default.
    fn is_untyped(&self) -> bool {
        false
    }
}

// ostd/src/mm/frame/untyped.rs
pub trait AnyUFrameMeta: AnyFrameMeta {}

pub type UFrame = Frame<dyn AnyUFrameMeta>;
```

注意看这里的设计巧思。所有物理页帧句柄在 OSTD 里都统一表示为 `Frame<M>`，其中泛型参数 `M` 必须实现 `AnyFrameMeta`，用来描述这页物理内存的身份元数据。默认情况下，`AnyFrameMeta::is_untyped()` 返回 `false`，也就是说，每一页物理内存天生被当作 **Typed（有类型）页帧**来保护。

什么是 Typed 页帧？比如用来存放多级页表项的页表页、内核自己内部维护的结构化对象页。这些页帧里的每一个比特都承载着内核的严格不变量，绝不允许任何代码把它们当成普通字节数组随意改写，更不允许把它们映射进用户态地址空间或者交给外设做 DMA。因此，在 OSTD 里，普通的 Typed `Frame<M>` 根本没有实现字节读写接口，上层安全代码连读取它内部原始字节的方法都调不到。

那用户态进程的内存、文件系统的页缓存、网络收发的缓冲区怎么办？它们确实需要按字节读写，也需要暴露给用户态和外设。为此，OSTD 在 `untyped.rs` 里单独开辟了一个子 trait `AnyUFrameMeta`，并给动态分发形态起了一个简洁的类型别名：`UFrame = Frame<dyn AnyUFrameMeta>`。

凡是标记为 Untyped 的 `UFrame`，在语义上承诺里面只存放无结构的原始字节，不包含任何需要编译器守护的 Rust 类型不变量。正因为这份承诺，OSTD 只为 `UFrame` 以及连续多页的 `USegment` 实现了 `HasVmReaderWriter` trait，允许上层安全代码通过受控的读写器按字节访问，也只允许把 `UFrame` 映射给用户态进程或绑定到 DMA 缓冲区。

除此之外，OSTD 在 `unique.rs` 和 `segment.rs` 里还配套提供了 `UniqueFrame<M>` 和 `Segment<M>`。当你刚申请到一页内存、需要独占初始化它的元数据时，拿到的是代表唯一所有权的 `UniqueFrame<M>`，你可以安全地拿到元数据的可变引用；初始化完毕后，零开销转换成支持共享引用计数的 `Frame<M>`，或者把多页连续物理内存打包成 `Segment<M>`。一套类型体系下来，内核对象和外部字节从出生那一刻起就彻底分道扬镳，再也不会互相污染。

---

### [07:30 - 11:00] 核心拆解二：`MetaSlot` 线性数组与原子状态机

【画面/动效提示】
画面展开一条横贯屏幕的线性内存长条，标着“全局 `MetaSlot` 数组（每项 64 字节）”，上方物理地址 `paddr` 经过 `paddr / 4096` 直接映射到对应槽位。镜头拉近其中一个 `MetaSlot` 槽位，内部展示 `storage`（元数据存储区）、`vtable_ptr` 与 `ref_count` 原子计数。随后屏幕中央弹出 Mermaid 状态机流转动画，配合暖红色 CAS 原子箭头逐一演示 `UNUSED -> BUSY -> UNIQUE / SHARED -> BUSY -> UNUSED` 的全过程。

【口播】
把页帧分成了 Typed 和 Untyped 之后，紧接着要解决第二个难题：每一页物理内存的元数据和引用计数究竟存在哪儿，怎么做到多核并发下既不需要全局锁，又能防住外部页帧分配器犯错？

打开 `ostd/src/mm/frame/meta.rs`，OSTD 给出的答案非常硬核：彻底抛弃动态哈希表，在系统启动早期，直接根据探测到的物理内存总容量，在内核虚拟地址空间里开辟一块全局连续的线性数组，数组里的每一个元素叫做 `MetaSlot`，大小严格控制在 64 字节，恰好放进现代 CPU 的单个缓存行里。

这样做的好处立竿见影。给定任意一个物理地址 `paddr`，只需要把它除以 4096 页大小，就能在 $O(1)$ 时间内直接算出它对应的 `MetaSlot` 槽位地址。没有指针追逐，没有动态扩容，更没有哈希表锁竞争。每个 `MetaSlot` 内部紧凑地存放着三样核心信息：一小块就地存放泛型元数据 `M` 的存储区、指向元数据虚表的指针，以及一个原子整数 `ref_count`。

真正让这套设计固若金汤的，是 `ref_count` 驱动的原子状态机。我们来看它的状态流转：

```mermaid
stateDiagram-v2
    [*] --> REF_COUNT_UNUSED : 系统初始化空闲页
    REF_COUNT_UNUSED --> REF_COUNT_BUSY : "Frame::from_unused CAS 抢占"
    REF_COUNT_BUSY --> REF_COUNT_UNIQUE : "写入元数据完成 (UniqueFrame)"
    REF_COUNT_BUSY --> SHARED_1 : "写入元数据完成 (Frame, count=1)"
    REF_COUNT_UNIQUE --> SHARED_1 : "降级为共享引用 (into Frame)"
    SHARED_1 --> SHARED_N : "clone() 原子递增"
    SHARED_N --> SHARED_1 : "drop() 原子递减"
    SHARED_1 --> REF_COUNT_BUSY : "最后一份引用 drop 归零"
    REF_COUNT_UNIQUE --> REF_COUNT_BUSY : "UniqueFrame drop"
    REF_COUNT_BUSY --> REF_COUNT_UNUSED : "执行 on_drop 与元数据析构"
```

注意看图里那个极其关键的中间态：`REF_COUNT_BUSY`。当一页物理内存处于空闲状态时，它的 `ref_count` 是 `REF_COUNT_UNUSED`，也就是 0。现在假设上层内核服务要通过 `Frame::from_unused(paddr, metadata)` 把这页物理内存封装成安全句柄。

重点来了：在 Asterinas 框内核里，连物理页帧分配算法本身都可以作为外部策略插进内核，用纯安全 Rust 编写。OSTD 根本不信任外部页帧分配器！万一外部写了一个有漏洞的分配器，把同一页已经分配出去的物理地址重复返回了两次，或者胡乱拼了一个根本不存在的物理地址传进来，会发生什么？

我们来看 `Frame::from_unused` 在 `ostd/src/mm/frame/mod.rs` 里的真实防线：它首先检查 `paddr` 是否落在合法物理内存范围内，接着直接定位到对应的 `MetaSlot`，执行一次原子比较交换 `compare_exchange`，要求原值必须是 `REF_COUNT_UNUSED`，才能把它置成 `REF_COUNT_BUSY`。

只要这页内存还在被别人使用，不管是共享态还是独占态，甚至正在被另一个核心析构，它的 `ref_count` 都绝对不是 `REF_COUNT_UNUSED`。这一次原子 CAS 会当场失败，`from_unused` 直接返回 `Err(GetFrameError::InUse)`，把双重分配和释放后使用扼杀在摇篮里。

如果 CAS 成功，当前线程就把槽位锁进了 `REF_COUNT_BUSY` 独占初始化状态。此时即便有其他核心凑巧探测这个槽位，看到 `BUSY` 哨兵也会礼貌避让，绝不会读到写了一半的元数据。等元数据安全写入槽位后，线程再把 `ref_count` 原子切换成 `1` 或者 `REF_COUNT_UNIQUE`。后续的共享拷贝只需要一次普通的原子加一；当最后一份 `Frame<M>` 被销毁、计数归零时，析构路径同样先把状态切回 `REF_COUNT_BUSY`，安全调用元数据的析构逻辑和 `on_drop` 回调，最后把槽位归位成 `REF_COUNT_UNUSED`，整页内存才真正回到空闲池。

整个生命周期里，没有任何一把全局大锁，全部靠单个 64 字节槽位上的原子状态机完成闭环。

---

### [11:00 - 14:20] 核心拆解三：`VmReader`/`VmWriter` 与异常表

【画面/动效提示】
画面切回左码右图。左侧显示 `ostd/src/mm/io/mod.rs` 中的 `VmReader<'a, Fallible>`、`VmWriter<'a, Infallible>` 与 `read_fallible` 调用；右侧展示两块内存区域——上方是冷青色内核 `UFrame`，下方是灰绿色用户态虚拟内存。中间一条带盾牌标记的拷贝通道连接两侧。当用户态地址突然指向一个未映射的红色缺页区域时，CPU 触发 `#PF` 异常，暖红色缺页处理程序瞬间查阅右侧的 `.ex_table` 二元组表，把指令指针 `RIP` 平滑重定向到恢复标签，向上层安全代码返回 `Err((PageFault, copied))`。

【口播】
现在我们手里有了绝对安全的 `UFrame`，既不怕释放后使用，也不怕混进内核对象。那最后一个问题来了：既然前面说过，不能给 `UFrame` 或者用户态地址发 `&[u8]` 切片引用，上层安全代码到底怎么读写里面的字节呢？

答案就在 `ostd/src/mm/io/mod.rs` 里的 `VmReader` 和 `VmWriter`。它们的类型签名带有两个非常传神的类型参数：

```rust
// ostd/src/mm/io/mod.rs
pub struct VmReader<'a, Fallibility = Fallible> { /* ... */ }
pub struct VmWriter<'a, Fallibility = Fallible> { /* ... */ }
```

先看它们为什么不违反 Rust 别名规则。`VmReader` 和 `VmWriter` 内部持有的只是受生命周期 `'a` 约束的原始游标，它们从不对外暴露指向底层内存的 Rust 引用，所有读写操作都通过显式的字节拷贝方法完成。在底层，OSTD 把这些拷贝封装在专门的受控路径里，即便另一颗 CPU 核心或者用户态线程正在并发修改同一页 `UFrame`，拷贝出来的最多是新旧混合的字节值，绝不会破坏 Rust 编译器的别名假设。

再看第二个类型参数：`Infallible` 和 `Fallible`。
当你在内核态 `UFrame` 与本地数组之间搬运数据时，内核物理映射永远有效，拿到的是 `VmReader<'_, Infallible>` 和 `VmWriter<'_, Infallible>`，调用 `read` 或 `write` 直接完成高速拷贝。

当你在系统调用里跨越用户态缓冲区搬运数据时，用户态地址随时可能是空指针、越界地址或未调入物理内存的页面，直接解引用会触发缺页异常甚至内核恐慌。因此用户态读写器带有 `Fallible` 标记，强制调用 `read_fallible` 或 `write_fallible`，返回 `Result<usize, (Error, usize)>`。

它的底层藏在 `ostd/src/mm/fault/ex_table.rs` 的**异常表（Exception Table）**机制里。OSTD 用汇编编写容错拷贝例程，并通过链接器把每条可能触碰用户态地址的访存指令地址与对应的恢复地址，成对登记进只读的 `.ex_table` 链接段。正常路径全速奔跑，零额外判断开销；一旦碰到未映射的坏地址触发缺页异常，暖红色异常处理程序查表确认出错指令在 `.ex_table` 中，直接把返回指令指针重定向到恢复地址，精确汇报已拷贝字节数并把 `Error::PageFault` 交还上层安全服务，由上层决定按需补映射还是返回 `EFAULT`。

你看，没有裸引用，没有内核恐慌，也没有昂贵的每次访存软件查表，安全与性能就这样严丝合缝地咬合在了一起。

---

### [14:20 - 18:00] 顶会论文实证：KernMiri、CortenMM 与 KVerus

【画面/动效提示】
画面切换为学术数据可视化看板。第一栏弹出 USENIX ATC '25 徽标与 `KernMiri` 柱状图，高亮“覆盖 `mm` 子系统 100% `unsafe` 块”；第二栏切入 ACM SOSP '25 Best Paper 徽标，左侧传统“VMA 树 + 硬件页表”双层结构形变为右侧 CortenMM 单层“直操 MMU + 事务性 `RCursor` + RCU 细粒度锁”结构，右侧弹出柱状图：`1.2×–26×` 加速、Verus 全量验证 `<20 秒`；第三栏切入 IEEE/ACM ASE '26 `KVerus` 闭环图，标注“上游合入 23 个函数 / 1,387 行证明（21.0%），跨文件成功率 51.0% vs 基线 4.5%”。最后镜头拉回框内核全景图，点亮第 03 集“物理内存管理”模块，并将高亮光束移向第 04 集“用户态与内核态边界”。

【口播】
讲到这里，爱较真的朋友一定会追问一个很尖锐的问题：上层 Safe Rust 是靠 OSTD 兜底的，可 OSTD 的 `mm` 模块自己里面还是写了 `unsafe` 代码，比如 `MetaSlot` 的指针运算和状态转换。你们怎么证明 OSTD 这部分 `unsafe` 代码自己没有藏着未定义行为呢？

Asterinas 团队在过去两年里，用三篇顶会论文交出了一份极其硬核的答卷。

第一篇是 **USENIX ATC 2025** 的框内核架构主论文。针对内核 `unsafe` 代码难以用常规手段做动态检测的痛点，团队打造了面向内核的 Miri 解释器 **KernMiri**。通过将硬件物理内存抽象成宿主机上可追踪来源的模拟内存，KernMiri 实现了对 OSTD `mm` 子系统 **100% `unsafe` 代码块**的完整覆盖，而且真的在早期版本里揪出了几处隐蔽的指针来源与内存布局未定义行为，把隐患在合入前就彻底清零。

第二篇更是重量级——**ACM SOSP 2025 最佳论文（Best Paper）CortenMM**。在 OSTD 安全的物理页帧底座之上，研究团队向操作系统里最复杂的虚拟内存子系统发起了重构。传统宏内核像 Linux，必须同时维护两套状态：一套是软件层的 VMA 红黑树或 Maple Tree，另一套是硬件 MMU 的多级页表。每次映射、解映射和缺页，内核都得在两套结构之间加粗粒度锁并小心同步，多核并发下开销惊人。

CortenMM 做了一个极其大胆的设计：彻底砍掉软件 VMA 树，直接操作硬件 MMU 页表，把原本需要 VMA 维护的语义折叠进页表结构里，再配合事务性的 `RCursor` 游标和 RCU 细粒度页表锁。结果在真实应用负载下，CortenMM 相比 Linux 取得了 **1.2 倍到 26 倍**的性能加速！更令人震撼的是，它还用 **Verus** 工具完成了端到端的形式化验证：整套核心实现只有 **1,769 行**代码，搭配 **4,868 行**规约和 **4,279 行**证明，全量 Verus 机器校验跑完只需要不到 **20 秒**。

看到四千多行手工证明，你可能会感叹，形式化验证虽然强，但人工写证明也太费功夫了。这就引出了第三篇论文——**IEEE/ACM ASE 2026 的 KVerus**。为了解决大型演进式 Rust 仓库的证明维护难题，团队构建了带有动态三元知识库、依赖感知检索和 Verus 报错自修正循环的自动化证明生成框架。它直接向 CortenMM 上游仓库成功合入了 **23 个函数、1,387 行**机器验证通过的证明代码，占了总证明量的 **21.0%**；在 359 个跨文件复杂验证任务上，成功率达到了 **51.0%**，而传统基线只有 **4.5%**；在单文件基准测试里也以 **80.2%** 的成功率大幅领先 AutoVerus 的 **56.9%**。

从类型系统的编译期隔离，到 `MetaSlot` 原子状态机的运行期兜底，再到 KernMiri、CortenMM 和 KVerus 的动态检测与形式化证明，Asterinas 把物理内存这块最硬的骨头，啃出了一套工程与学术双赢的范本。

不过，守住了物理内存，只是万里长征的第一步。当用户态进程真正跑起来，通过系统调用和中断在 Ring 0 与 Ring 3 之间高频穿梭时，几条汇编指令的关中断窗口、跨核 TLB 缓存的旧条目、甚至一个不起眼的 `rflags` 标志位，都可能瞬间击穿内核防线。下一集，我们就走进 Ring 0 与 Ring 3 的生死雷区，拆解 OSTD 如何安全掌控用户态与内核态的每一次跨越。

---

## 参考源码与论文核验清单

- **源码路径与符号核验**（对照 `github.com/asterinas/asterinas` `main` 分支）：
  - `ostd/src/mm/frame/meta.rs`：`MetaSlot`、`AnyFrameMeta`（`is_untyped()` 默认返回 `false`）、原子引用计数状态机常量（`REF_COUNT_UNUSED` / `REF_COUNT_BUSY` / `REF_COUNT_UNIQUE`）。
  - `ostd/src/mm/frame/mod.rs`：`Frame<M>`、`Frame::from_unused(paddr, metadata)`。
  - `ostd/src/mm/frame/untyped.rs`：`AnyUFrameMeta`、`UFrame = Frame<dyn AnyUFrameMeta>`、`HasVmReaderWriter`。
  - `ostd/src/mm/frame/unique.rs`：`UniqueFrame<M>`。
  - `ostd/src/mm/frame/segment.rs`：`Segment<M>`、`USegment`。
  - `ostd/src/mm/io/mod.rs`：`VmReader<'a, Fallible/Infallible>`、`VmWriter<'a, Fallible/Infallible>`、`read_fallible`/`write_fallible`。
  - `ostd/src/mm/fault/ex_table.rs`：`.ex_table` 异常表注册与缺页恢复重定向。
- **论文数据核验**：
  - USENIX ATC 2025（*Asterinas: A Linux ABI-Compatible, Rust-Based Framekernel OS with a Small and Sound TCB*，Figure 8 & 9、Table 10）：KernMiri 覆盖 `mm` 100% `unsafe` 块并捕获真实 UB。
  - ACM SOSP 2025 Best Paper（*CortenMM: Efficient Memory Management with Strong Correctness Guarantees*）：去 VMA 树直操 MMU + `RCursor` + RCU 细粒度锁；相对 Linux 加速 1.2×–26×；1,769 LoC 实现 / 4,868 LoC 规约 / 4,279 LoC 证明；全量 Verus 校验 <20 秒。
  - IEEE/ACM ASE 2026（*KVerus: Scalable and Resilient Formal Verification Proof Generation for Rust Code*，Table 6）：向 CortenMM 上游合入 23 个函数、1,387 行证明（占总证明 21.0%）；359 个跨文件任务成功率 51.0%（基线 4.5%）；单文件基准 80.2%（AutoVerus 56.9%）。

## PR Review 关注点

1. **技术准确性**：核对 `MetaSlot` 状态机中 `REF_COUNT_BUSY` 在初始化与析构两端的原子转换路径，以及 `VmReader`/`VmWriter` 在 `Fallible` 模式下通过 `.ex_table` 返回 `(Error, copied_bytes)` 的行为描述是否与当前 `main` 分支一致。
2. **色彩与视觉一致性**：检查各段 `【画面/动效提示】` 是否严格遵守全系列色彩规范（暖红 = OSTD/`unsafe` TCB，冷青 = Safe Rust 内核服务，灰绿 = 用户态/外部输入）。
3. **口播节奏与字数**：确认纯口播内容处于 3,600–4,500 字区间，四段式结构比例符合 15–20 分钟深度讲解节奏，且全文无禁用表达与违禁字。
