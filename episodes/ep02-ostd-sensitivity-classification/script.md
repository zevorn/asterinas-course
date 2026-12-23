# 第 02 集：如何用类型系统管住硬件——OSTD 敏感度分类原则

## 元信息

| 字段 | 内容 |
|---|---|
| **视频标题** | 如何用类型系统管住硬件？拆解 Asterinas OSTD 的敏感度分类原则 |
| **预计时长** | 16 分钟（纯口播约 4,050 字，按 245 字/分钟计算） |
| **核心源码** | `ostd/src/io/io_mem/mod.rs`、`ostd/src/io/io_mem/allocator.rs`、`ostd/src/io/io_port/mod.rs`、`ostd/src/io/io_port/allocator.rs` |
| **核心论文** | USENIX ATC 2025（*Asterinas: A Linux ABI-Compatible, Rust-Based Framekernel OS with a Small and Sound TCB*，重点引用 Figure 2、Table 8、KernMiri 章节） |

## 本集讲解思路与结构总览

承接第 01 集留下的核心悬念——“既然所有驱动都写在纯 Safe Rust 中，OSTD 凭什么敢把硬件寄存器交给它们读写，又如何阻止有缺陷的驱动破坏内核内存安全？”本集完整拆解 **OSTD 面向资源的敏感度分类原则**：

1. **开篇痛点钩子（00:00 - 01:45）**：构造一个反直觉场景——纯 Safe Rust 网卡驱动调用通用安全 MMIO 写入接口，把地址换成 IOMMU 或 APIC 寄存器，就能在零 `unsafe` 下篡改 DMA 映射、破坏内核内存，直接击穿框内核健全性承诺。
2. **朴素方案翻车（01:45 - 04:45）**：厘清 Rust 内核里的三类未定义行为（内存安全 UB、语言不变量 UB、硬件诱发 UB），拆穿三种直觉解法的致命缺陷——全锁进 OSTD（TCB 爆炸）、全放开靠代码审查（健全性失效）、热路径每次查黑名单（高频 I/O 延迟不可接受）。
3. **核心设计与真实源码逐行拆解（04:45 - 13:00）**：
   - 讲解 CPU、内存、I/O 设备三大硬件域的 **Sensitive（暖红）vs Insensitive（冷青）** 二分法（配 Mermaid 资源分拣流水线图）。
   - 深入 `ostd/src/io/io_mem/`：拆解 `pub(crate) enum Sensitive {}`、`pub enum Insensitive {}`、`IoMem<SecuritySensitivity = Insensitive>` 幽灵类型标记，`IoMemAllocatorBuilder::reserve` 与 `IoMem::<Insensitive>::acquire` 的排他分配，以及 `VmIo`/`VmIoOnce` 能力隔离。
   - 深入 `ostd/src/io/io_port/`：拆解 `IoPort<T, A>`、`sensitive_io_port!` / `reserve_io_port_range!` 宏如何将敏感端口写入 ELF 自定义段 `#[unsafe(link_section = ".sensitive_io_ports")]`，并在启动期由 `IO_PORT_ALLOCATOR` 永久剔除。
4. **顶会论文数据/缺陷实证与下集预告（13:00 - 16:00）**：结合 USENIX ATC '25 Figure 2 与 Table 8 数据（`IoMem` 与 `Segment` 边界检查开销仅 0.8%–2.4%），交代敏感度分类依赖 IOMMU 硬件隔离与 Typed/Untyped 内存划分的前置条件，引出第 03 集的物理页帧管理与 `MetaSlot` 状态机。

---

## 分段逐字脚本

### [00:00 - 01:45] 开篇痛点钩子：一行纯 Safe Rust 写寄存器，如何击穿整个内核？

**【画面/动效提示】**
- 00:00 深色画布中央出现一个**冷青色** Virtio 网卡驱动（标注 `#![deny(unsafe_code)]`），正在调用一个看似安全的函数：`mmio_write_u32(addr, val)`。
- 00:25 镜头拉向右侧物理地址总线：驱动里的 `addr` 因整数偏移算错，落进旁边一块**暖红色**区域——`IOMMU Root Table Register`。
- 00:50 写入成功瞬间警报爆闪：IOMMU 映射表被篡改，外设发起恶意 DMA 覆写内核只读数据，系统在零 `unsafe` 下发生内存破坏。
- 01:20 画面定格弹出追问：**允许 Safe Rust 操作硬件时，OSTD 如何在编译期就拦住伸向危险寄存器的手？**

**【口播】**
上一集我们看到，Asterinas 的 Virtio 网卡、块设备和串口驱动全部开启了 `#![deny(unsafe_code)]`。有经验的系统程序员立刻会起疑：驱动程序总要读写硬件寄存器，如果 OSTD 提供一个安全封装，比如 `mmio_write(addr, value)` 或 x86 端口写入 `outl(port, value)`，会发生什么？

设想一个纯 Safe Rust 网卡驱动因为偏移量算错，或者包含恶意逻辑，把写入目标换成了 **IOMMU** 根表寄存器、本地 **APIC** 中断控制寄存器，或者往 x86 的 `0xCF8` PCI 配置端口写入畸形数据。只要 OSTD 放行了这次写入，驱动就能在零 `unsafe` 的前提下关闭 DMA 保护、篡改内存映射，借外设把内核里的 Rust 变量改写得面目全非。

一旦这种事能发生，框内核的健全性承诺就彻底破产了。面对计算机里成百上千种 CPU 指令、物理内存页和外设寄存器，OSTD 究竟凭什么划清界限：哪些硬件可以交给冷青色 Safe Rust 驱动，哪些必须锁死在暖红色 OSTD 内部？这就是本集的主角——**OSTD 敏感度分类原则**。

---

### [01:45 - 04:45] 朴素方案翻车：三类内核 UB 与三种走不通的直觉解法

**【画面/动效提示】**
- 01:45 横向展开三张红色危险卡片，标注 Rust 操作系统的三类未定义行为（UB）：
  1. **内存安全 UB**：UAF、越界访问、数据竞争、`&mut` 别名冲突。
  2. **语言不变量 UB**：非法枚举判别值、未满足内存边界要求的引用、破坏 `Send/Sync`。
  3. **硬件诱发 UB**：外设 DMA 绕过编译器悄悄覆写内存、篡改页表或 `gs_base` 寄存器。
- 02:45 三个试验槽依次演示三种朴素方案翻车：
  - 槽位一（全锁 OSTD）：海量驱动拉入暖红区，TCB 膨胀至 90%，弹出红叉 `TCB 爆炸`。
  - 槽位二（全放开 + 人工审查）：冷青区直连暖红 IOMMU，驱动一出错立即爆红，弹出红叉 `健全性失效`。
  - 槽位三（热路径动态查表）：高频网卡每次 `read/write` 查询全局黑名单，吞吐指针跌入红区，弹出红叉 `热路径延迟过高`。

**【口播】**
动手设计之前，先厘清 Rust 操作系统里触发**未定义行为（UB）**的三条路径。

第一类是传统的**内存安全 UB**，包括释放后使用、越界访问、多线程数据竞争和可变引用别名冲突。第二类是 **Rust 语言不变量 UB**，比如构造非法布尔值或枚举判别值、解引用未满足内存边界要求的指针，或把禁止跨线程移动的守卫送到另一个 CPU 核心。

真正让操作系统和普通应用拉开鸿沟的，是第三类——**硬件诱发的 UB**。Rust 编译器只看得见源码，看不见主板上插着的网卡和磁盘。如果外设在编译器毫不知情时，通过 DMA 往内核正在使用的 Rust 结构体里写进随机字节，或某条特权指令悄悄改掉页表基址 `CR3`，代码写得再严谨也会瞬间跌入未定义行为。

面对硬件诱发 UB，三种常见直觉解法全都会翻车。

第一种是**一刀切，把所有硬件访问锁进 OSTD**。只要碰 MMIO 和 I/O 端口就写 `unsafe` 放进特权层。结果现代内核里代码量最大的设备驱动全被塞进 OSTD，暖红色 TCB 膨胀回几百万行，框内核退化成宏内核。

第二种正好相反：**把所有 MMIO 和端口包成 Safe API 放出去，靠人工审查约束驱动**。这违背了 Rust 的健全性底线：一个 `pub fn` 安全函数，必须保证无论调用者传入什么参数都绝不触发 UB。把安全寄托在“希望驱动作者别手抖”，等于放弃编译器防线。

第三种看起来聪明些：**每次读写寄存器前做运行时黑名单检查**，查一下目标地址是否落入 IOMMU 或 APIC 区间。问题在于检查放错了时机：高速网卡每秒处理数百万次门铃寄存器写入，每次读写都查全局表，延迟根本无法接受；而且缺乏排他所有权约束时，两个驱动依然可能并发踩踏同一块外设寄存器。

---

### [04:45 - 08:30] 核心设计：三大硬件域的敏感度二分法

**【画面/动效提示】**
- 04:45 展示基于 USENIX ATC 2025 Figure 2 的**硬件资源分拣流水线**（Mermaid 图）：上游输入 CPU、物理内存、I/O 设备，经过判断节点，暖红色流向 OSTD `pub(crate)` 独占区，冷青色流向 Safe Rust 内核服务区。

```mermaid
flowchart LR
    subgraph HW["底层硬件资源三大域"]
        CPU["CPU 寄存器与指令"]
        MEM["物理内存页帧"]
        IO["I/O 设备 (MMIO / PIO)"]
    end

    JUDGE{"直接操作是否可能\n引发内存安全或\n内核执行期 UB？"}

    CPU --> JUDGE
    MEM --> JUDGE
    IO --> JUDGE

    JUDGE -->|"是: Sensitive (暖红)"| SENS["锁死在 OSTD 内部\n仅 pub(crate) 可见"]:::tcb
    JUDGE -->|"否: Insensitive (冷青)"| INSENS["封装为排他所有权对象\nSafe Rust 服务直接操作"]:::safe

    SENS --- S1["CPU: CR3 / MSR / IDT / cli-sti\n内存: 内核页表 / Typed Frame\nI/O: IOMMU / APIC / PIC / PCI 根配置"]:::tcb_light
    INSENS --- I1["CPU: 清洗后的 UserContext\n内存: Untyped UFrame 字节流\nI/O: Virtio / UART / 受 IOMMU 保护的外设"]:::safe_light

    classDef tcb fill:#c0392b,stroke:#922b21,color:#ffffff
    classDef safe fill:#0e7490,stroke:#155e75,color:#ffffff
    classDef tcb_light fill:#fadbd8,stroke:#c0392b,color:#641e16
    classDef safe_light fill:#cffafe,stroke:#0e7490,color:#164e63
```

- 06:30 镜头沿流水线放大三条分支，依次高亮 CPU、内存、I/O 的暖红与冷青清单。

**【口播】**
三种朴素方案都走不通，OSTD 提出了一套清晰的方法论——**面向资源的敏感度分类原则**。

判定标准只有一句话：**直接操作这项硬件资源，有没有可能绕过 Rust 编译器，破坏内核的内存安全或执行不变量？** 回答“是”的划为**敏感资源（Sensitive）**，涂暖红，永久锁死在 OSTD 内部；回答“否”的划为**非敏感资源（Insensitive）**，涂冷青，通过排他所有权直接交给 Safe Rust 服务自由读写。

我们顺着流水线看三大硬件域。

第一个域是 **CPU**。控制寄存器 `CR0/CR3/CR4`、系统调用和每核基址相关的 MSR、中断描述符表 `IDT` 以及开关中断指令，改错任意一项都会摧毁内核，全部属于敏感资源。CPU 里也有非敏感部分：运行在 Ring 3 用户态进程的通用寄存器快照。用户态原本就能任意修改自己的 `RAX`、`RBX`，OSTD 只要把标志寄存器里的特权位清洗干净，就能把整个 `UserContext` 安全交给上层读写。

第二个域是**物理内存**。存放内核页表、内核执行帧和强类型 Rust 结构体的物理页帧叫 **Typed 内存**，属于敏感资源，禁止外设或用户态按原始字节任意改写。只承载原始字节流的用户数据页和 DMA 缓冲区叫 **Untyped 内存**，填入任何比特组合都不会破坏 Rust 类型不变量，属于非敏感资源。这套状态机我们第 03 集专门拆解。

第三个域就是今天源码拆解的主角——**I/O 设备的 MMIO 与端口 I/O**。主板外设再多，真正威胁内核全局安全的控制器屈指可数：**IOMMU**、**Local APIC / IOAPIC**、**PIC / PIT**、电源重启端口和底层 PCI 根配置空间。把这一小撮核心基础设施锁进暖红敏感区后，剩下的海量外设——Virtio 网卡、块设备、控制台、串口——在 IOMMU 硬件隔离兜底下，操作它们自身的寄存器已经无法越界污染内核内存，全部归入冷青非敏感区，彻底释放给纯 Safe Rust 驱动！

---

### [08:30 - 13:00] 真实源码逐行拆解：`IoMem` 幽灵类型与 `.sensitive_io_ports` 链接段

**【画面/动效提示】**
- 08:30 切换“左码右图”。左侧打开 `ostd/src/io/io_mem/mod.rs`，高亮 `pub(crate) enum Sensitive {}`，右侧铁门挡住冷青驱动访问，弹出 `error[E0603]: enum Sensitive is private`。
- 10:15 动画演示 MMIO 区间切分：启动期 `IoMemAllocatorBuilder::reserve` 先挖走暖红 `IOMMU` 和 `APIC` 区间；驱动调用 `IoMem::<Insensitive>::acquire` 碰到红区即拦截，申请合法外设区间获得独占对象。
- 11:30 左侧切换至 `ostd/src/io/io_port/allocator.rs`，高亮 `#[unsafe(link_section = ".sensitive_io_ports")]`。右侧 ELF 结构图演示各处敏感端口自动汇入专属段，启动时 `IO_PORT_ALLOCATOR` 一键扫描剔除。

**【口播】**
这套原则怎么用 Rust 类型系统和链接机制落实到源码里，做到编译期拦截越权、启动期划清地盘、热路径几乎零开销？

打开 `ostd/src/io/io_mem/mod.rs`，看 Asterinas 对 MMIO 的封装：

```rust
// ostd/src/io/io_mem/mod.rs (simplified)
pub(crate) enum Sensitive {}
pub enum Insensitive {}

pub struct IoMem<SecuritySensitivity = Insensitive> {
    kvirt_area: KVirtArea,
    pa: Paddr,
    limit: usize,
    _phantom: PhantomData<SecuritySensitivity>,
}
```

这是零成本类型编程的典范。`Sensitive` 和 `Insensitive` 都是空枚举，通过 `PhantomData` 附着在 `IoMem` 上，运行时占 **0 字节**。关键在于可见性：`Insensitive` 是公开的 `pub enum` 且为默认泛型参数；而 `Sensitive` 是 `pub(crate) enum`。**在 OSTD crate 之外，任何 Safe Rust 服务甚至连 `Sensitive` 这个类型名字都写不出来！**

再看分配流程。在 `ostd/src/io/io_mem/allocator.rs` 中，系统启动阶段，OSTD 内部的 IOMMU 和 APIC 模块调用 `pub(crate)` 的 `IoMemAllocatorBuilder::reserve`，把自己的物理区间领走为 `IoMem<Sensitive>`，并从全局分配器中永久抹除。等上层 Safe Rust 驱动启动后，只能调用公开且纯安全的 `IoMem::<Insensitive>::acquire`：

```rust
// Safe Rust driver requesting peripheral MMIO
let virtio_mmio: IoMem<Insensitive> = IoMem::acquire(bar_range)?;
let status: u32 = virtio_mmio.read_once(REG_STATUS)?;
```

这里有两重硬防线。第一重在**获取期**：有缺陷的驱动若试图申请 IOMMU 地址，因为区间早已被 `reserve` 挖走，分配器直接拒绝；两个驱动抢同一块网卡寄存器，排他分配器也会拦截第二次申请。第二重在**编译期能力隔离**：只有 `IoMem<Insensitive>` 实现了安全的 `VmIo` 和 `VmIoOnce` trait，甚至允许通过 `CursorMut::map_iomem` 映射给用户态；而 `IoMem<Sensitive>` 的读写接口全是 `pub(crate)` 私有。哪怕 OSTD 内部手滑把 `IoMem<Sensitive>` 传给用户态映射，编译器会当场报错拦下。

再看 x86 的 **I/O 端口（PIO）**。`ostd/src/io/io_port/` 定义了带数据类型和读写权限泛型的 `IoPort<T, A>`，并提供纯安全的 `IoPort::acquire(port)`。但 x86 的敏感端口散落在 PIC、PIT、PCI 根配置等几十个模块里，靠人工维护集中式黑名单极易遗漏。

Asterinas 用宏配合 ELF 自定义链接段优雅解决了这个问题：

```rust
// Declared right next to the OSTD hardware driver code
reserve_io_port_range!(0x00CF8..0x00D00); // PCI configuration space

// Macro expands to place the range descriptor into a dedicated ELF section:
#[unsafe(link_section = ".sensitive_io_ports")]
static RESERVED_RANGE: Range<u16> = 0x00CF8..0x00D00;
```

每个 OSTD 底层模块只需在代码旁写一行 `sensitive_io_port!` 或 `reserve_io_port_range!`，编译器就会把这些区间打包进镜像的 `.sensitive_io_ports` 链接段。启动时，`IO_PORT_ALLOCATOR` 顺着链接脚本导出的起止符号扫一遍，一次性永久剔除全部敏感端口。

上层驱动调用 `IoPort::acquire` 碰到敏感端口直接失败；成功拿到合法 `IoPort<u32, ReadWrite>` 后，热路径上调用 `read()` 和 `write()` 直接执行一条干净的 `in` / `out` 指令，**完全零黑名单查询**！

---

### [13:00 - 16:00] 顶会论文数据实证、安全前提与下集预告

**【画面/动效提示】**
- 13:00 展示 USENIX ATC 2025 Table 8 数据卡片：`IoMem` 与 `Segment` 边界检查开销仅 **0.8%–2.4%**。
- 14:00 三块互锁拼图浮现：拼图 1（点亮）**敏感度分类（本集）**、拼图 2（闪烁）**Typed / Untyped 物理内存（第 03 集）**、拼图 3（待点亮）**IOMMU 硬件隔离（第 05 集）**。
- 15:15 展示 `KernMiri` 审计图标，强调对 `mm` 与 `IoMem` 内部 `unsafe` 代码块的全覆盖检测。
- 15:35 切至第 03 集预告：物理页帧在 `UNUSED`、`Typed`、`Untyped` 之间高速原子流转。

**【口播】**
把权限校验前移到“编译期类型检查 + 启动期区间剔除 + 获取期排他分配”后，真实性能代价有多大？看 **USENIX ATC 2025** 论文 Table 8 的微基准数据：OSTD 在 `IoMem` 和内存 `Segment` 上保留的边界检查，额外开销仅仅 **0.8% 到 2.4%**；对于固定端口句柄 `IoPort`，获取后的单次读写几乎零开销。热路径上享受裸金属速度，同时拥有编译期加启动期双保险。

不过，讲技术必须交代清楚前提条件。我们敢把 Virtio 网卡的 MMIO 划进冷青非敏感区，依赖一个关键前提：**网卡发起的 DMA 传输绝不能越界覆写内核敏感内存**。如果主板没开 IOMMU，或 DMA 缓冲没限制在无类型字节页里，即便锁死了 IOMMU 寄存器，有缺陷的驱动依然可以往“非敏感”网卡寄存器填入内核页表物理地址，借网卡把内核内存写穿。

因此，敏感度分类必须与两道防线紧紧咬合：一道是第 05 集要深挖的 **IOMMU DMA 与中断重映射**，从硬件层面关住外设触角；另一道则是内存域自身的敏感度划分——把物理内存切分为 **Typed** 与 **Untyped** 两类页帧。对于 OSTD 内部实现 `IoMem` 和内存映射的那一小撮 `unsafe` 代码，团队也用 **KernMiri** 做了全覆盖未定义行为检测，保证地基不漏水。

这就自然引出下一集的重头戏：在多核并发、又同时和用户进程、外设 DMA 共享物理内存的场景下，OSTD 如何在零 `unsafe` 的上层代码面前，彻底杜绝释放后使用和 Rust 可变引用别名冲突？下一集我们拆解 **64 字节 `MetaSlot` 原子状态机、`VmReader`/`VmWriter` 安全读写，以及拿下 SOSP 2025 最佳论文的 CortenMM**。下集见！

---

## 参考源码与论文核验清单

### 源码路径与符号核验
- [x] `ostd/src/io/io_mem/mod.rs`：`pub(crate) enum Sensitive {}`、`pub enum Insensitive {}`、`IoMem<SecuritySensitivity = Insensitive>`、`VmIo` / `VmIoOnce` 实现差异。
- [x] `ostd/src/io/io_mem/allocator.rs`：`IoMemAllocatorBuilder::reserve`（`pub(crate)`，启动期保留 IOMMU/APIC 等敏感区间）与 `IoMem::<Insensitive>::acquire`（纯 Safe 排他分配）。
- [x] `ostd/src/io/io_port/mod.rs`、`ostd/src/io/io_port/allocator.rs`：`IoPort<T, A>`、`IoPort::acquire`（纯 Safe）、`sensitive_io_port!` / `reserve_io_port_range!` 宏与 `#[unsafe(link_section = ".sensitive_io_ports")]` 启动期剔除机制。
- [x] `ostd/src/mm/vm_space.rs`（跨集引用核验）：`CursorMut::map_iomem(io_mem: IoMem<Insensitive>)` 仅接受非敏感 `IoMem`。

### 论文数据核验
- [x] **USENIX ATC 2025（Framekernel）**：Figure 2（面向资源的 OSTD 构造蓝图与敏感度分类）、Table 8（`IoMem` 与 `Segment` 边界检查开销 0.8%–2.4%）、KernMiri 对 `mm` 模块 `unsafe` 块 100% 覆盖检测。

---

## PR Review 关注点

1. **可见性与类型标记准确性**：核对 `pub(crate) enum Sensitive {}`、`pub enum Insensitive {}` 及 `IoMem<SecuritySensitivity = Insensitive>` 的泛型默认值和可见性描述是否与当前 `ostd/src/io/io_mem/mod.rs` 源码一致。
2. **链接段宏展开细节**：脚本中为便于讲解，将 `reserve_io_port_range!` 与 `#[unsafe(link_section = ".sensitive_io_ports")]` 做了精简示意；评审时确认宏名称、段名 `.sensitive_io_ports` 以及启动期 `IO_PORT_ALLOCATOR` 剔除流程无事实偏差。
3. **安全前提闭环**：脚本在第四幕明确指出了“外设 MMIO 非敏感的前提是 IOMMU 与 Untyped 内存共同兜底”，自然衔接第 03 集与第 05 集。
4. **语言与字数约束**：全篇无违禁对比套话与黑话，无禁用字符，纯口播字数控制在 3,600–4,500 字区间。
