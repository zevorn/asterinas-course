# Asterinas（星绽）10 集教学系列：源码实现映射与论文全集

> 对应课程大纲与视觉风格调研见 [research_report.md](file:///Users/zevorn/video/projects/asterinas-course/research_report.md)。本文档基于 `github.com/asterinas/asterinas`（`main` 分支）与官方已发表顶会论文逐一核验整理。

---

## 一、Asterinas 官方已发表论文全集（7 篇自有论文 + 3 篇关键引用）

### 自有核心论文（7 篇）

| # | 论文与会议 | 核心创新 | 关键实测数据 | 官方链接 |
|---|---|---|---|---|
| 1 | **Framekernel 架构**<br>*Asterinas: A Linux ABI-Compatible, Rust-Based Framekernel OS with a Small and Sound TCB*<br>USENIX ATC 2025 | 提出 Framekernel 框内核架构、面向资源的 OSTD 构造蓝图、安全策略注入与 **KernMiri** UB 检测器 | 总代码 75,285 LoC，TCB 仅 **10,571 LoC（14.0%）**（对比 RedLeaf 66.1%、Theseus 62.4%、Tock 43.8%）；LMbench 相对 Linux **1.08×**、Nginx **1.17×**、Redis **1.31×**；安全检查开销普遍 **<3%**；KernMiri 覆盖 `mm` **100% `unsafe` 块** | [USENIX PDF](https://www.usenix.org/system/files/atc25-peng-yuke.pdf) / [arXiv](https://arxiv.org/abs/2506.03876) |
| 2 | **Converos 并发验证**<br>*Converos: Practical Model Checking for Verifying Rust OS Kernel Concurrency*<br>USENIX ATC 2025 | PlusCal/TLA+ 多层次多粒度规约 + 支持缺失事件的增量一致性校验 | 覆盖 **12 个核心并发模块**，4 人月揪出 **20 个真实深层并发缺陷**（死锁、`RwLock` 26 秒活锁、`Mutex::try_lock` 提前释放、`rflags.DF` 未清零、缺失 FPU 状态保存等）；规约/代码比 **0.3–2.3** | [USENIX PDF](https://www.usenix.org/system/files/atc25-tang.pdf) |
| 3 | **USENIX `;login:` 综述**<br>*Asterinas: A Rust-Based Framekernel to Reimagine Linux in the 2020s*<br>USENIX `;login:` 2025 | 对比 Rust for Linux 与 Clean-slate 框内核两条路线，结合 CrowdStrike 事故阐述内核内存安全架构演进 | 14.0% TCB、210+→240+ Linux 系统调用、与 Linux 持平性能 | [USENIX 全文](https://www.usenix.org/publications/loginonline/asterinas-rust-based-framekernel-reimagine-linux-2020s) |
| 4 | **CortenMM 内存管理**<br>*CortenMM: Efficient Memory Management with Strong Correctness Guarantees*<br>ACM SOSP 2025 (**Best Paper**) | 彻底消除传统“软件 VMA 树 + 硬件页表”双层同步，直操 MMU 页表 + 事务性 `RCursor` + RCU 细粒度页表锁，用 **Verus** 端到端形式化验证 | 真实应用相对 Linux 加速 **1.2×–26×**；实现 1,769 LoC、规约 4,868 LoC、证明 4,279 LoC，全量 Verus 校验 **<20 秒** | [ACM DOI](https://dl.acm.org/doi/10.1145/3731569.3764836) / [Artifact](https://github.com/TELOS-syslab/CortenMM-Artifact) |
| 5 | **MlsDisk 机密块存储**<br>*MlsDisk: Trusted Block Storage for TEEs Based on Layered Secure Logging*<br>USENIX FAST 2026 | 面向 TEE 的四层异地安全日志块存储（L0 块日志 / L1 `TxLogStore` / L2 `TxKV` / L3 `BIO`）+ `sync ID` 防回滚崩溃恢复 | 全 Rust 17.9 kLoC，Asterinas 适配层仅 **0.4 kLoC**（Linux 5.2 kLoC）；FIO 写超 SGX-PFS **7.3×–21.1×**，BoltDB/PostgreSQL 超 dm-crypt **1.3×–5.5×** | [USENIX PDF](https://www.usenix.org/system/files/fast26-xu.pdf) / [GitHub](https://github.com/asterinas/mlsdisk) |
| 6 | **RusyFuzz 模糊测试**<br>*RusyFuzz: Unhandled Exception Guided Fuzzing for Rust OS Kernel*<br>IEEE/ACM ICSE 2026 | 针对 Rust 内核运行时检查易引发 Panic DoS，从 Rust MIR 提取断言反向切片至 syscall 参数并做轻量日志覆盖率引导 | 在 Asterinas / Redox / RuxOS 共发现 **70 个确认真实缺陷**，漏洞数超 Trinity **2×**，行覆盖率 **+14.4%** | [ICSE 页面](https://conf.researchr.org/details/icse-2026/icse-2026-research-track/96/RusyFuzz-Unhandled-Exception-Guided-Fuzzing-for-Rust-OS-Kernel) / [DOI](https://doi.org/10.1145/3744916.3773138) |
| 7 | **KVerus 自动证明生成**<br>*KVerus: Scalable and Resilient Formal Verification Proof Generation for Rust Code*<br>IEEE/ACM ASE 2026 | 面向演进式大型 Rust 仓库的动态三元知识库 + 依赖感知检索 + Verus 报错自修正循环 | 在 CortenMM 上游合入 **23 个函数**、**1,387 行证明**（占总证明 **21.0%**）；359 个跨文件任务成功率 **51.0%**（基线 4.5%）；单文件基准 **80.2%**（AutoVerus 56.9%） | [arXiv](https://arxiv.org/abs/2605.03822) / [GitHub](https://github.com/asterinas/KVerus) |

### 电子书引用的 3 篇背景文献
- **ASPLOS 2020**（*High-density Multi-tenant Bare-metal Cloud*，[DOI](https://dl.acm.org/doi/10.1145/3373376.3378507)）：说明云裸金属虚拟机化与 VirtIO 优先策略。
- **ACSAC 2018**（*A Measurement Study on Linux Container Security*，[DOI](https://dl.acm.org/doi/10.1145/3274694.3274720)）：佐证传统共享内核容器提权风险与 Kata/CoCo 安全容器价值。
- **OC3 '24 Talk**（[YouTube](https://www.youtube.com/watch?v=3AQ5lpXujGo)）：阐释 Intel TDX 机密虚拟机将不可信宿主机驱动逐出 TCB 的收益。

---

## 二、10 集逐集源码实现与论文引用对照表

### 第 01 集：宏内核 vs 微内核的百年困局——Asterinas 框内核破局之道
- **源码路径**：`Cargo.toml`、`ostd/src/lib.rs`、`kernel/src/lib.rs`、`kernel/core/src/lib.rs`、`kernel/core/comps/virtio/src/lib.rs`、`osdk/deps/{frame-allocator,heap-allocator}/src/lib.rs`
- **Safe / Unsafe 边界**：仅 `ostd/` 与 `ostd/libs/*` 允许 `unsafe`；`kernel/`、`kernel/core/`、全部驱动组件与 OSDK 默认分配器均强制声明 `#![deny(unsafe_code)]`，`kernel/src/lib.rs` 仅装配 `extern crate aster_* as _;` 并在 `#[ostd::main]` 中调用 `aster_core::boot()`。
- **论文引用**：ATC '25 Table 1（现有 Rust OS `unsafe` 泛滥）、Figure 1（三架构对比）、Table 9（14.0% TCB）、Figure 5 & Table 7（LMbench 1.08× / Nginx 1.17× / Redis 1.31×）；`;login:` 2025 路线对比。

### 第 02 集：如何用类型系统管住硬件——OSTD 敏感度分类原则
- **源码路径**：`ostd/src/io/io_mem/{mod.rs, allocator.rs}`、`ostd/src/io/io_port/{mod.rs, allocator.rs}`
- **核心符号**：
  - MMIO：`pub(crate) enum Sensitive {}`、`pub enum Insensitive {}`、`IoMem<SecuritySensitivity = Insensitive>`、`IoMemAllocatorBuilder::reserve`（`pub(crate)` 划出 IOMMU/APIC）与 `IoMem::<Insensitive>::acquire`（纯 Safe，实现 `VmIo`/`VmIoOnce`）。
  - PIO：`IoPort<T, A>`、`IoPort::acquire`（纯 Safe）、`sensitive_io_port!` / `reserve_io_port_range!` 宏写入 `#[unsafe(link_section = ".sensitive_io_ports")]`，启动时从 `IO_PORT_ALLOCATOR` 永久剔除。
- **论文引用**：ATC '25 Figure 2（面向资源的构造蓝图）、Table 8（`IoMem` 与 `Segment` 边界检查开销仅 0.8%–2.4%）。

### 第 03 集：杜绝 UAF 与别名冲突——OSTD 安全物理内存管理揭秘
- **源码路径**：`ostd/src/mm/frame/{meta.rs, mod.rs, untyped.rs, unique.rs, segment.rs}`、`ostd/src/mm/io/mod.rs`、`ostd/src/mm/fault/ex_table.rs`
- **核心符号**：
  - `MetaSlot`（全局线性元数据数组，原子引用计数状态机）与 `pub unsafe trait AnyFrameMeta`（`is_untyped()` 默认 `false`）。
  - `pub trait AnyUFrameMeta: AnyFrameMeta` + `UFrame = Frame<dyn AnyUFrameMeta>`；仅 `UFrame` 实现 `HasVmReaderWriter`，Typed `Frame<M>` 禁止按字节读写。
  - `Frame::from_unused(paddr, metadata)`（纯 Safe，原子检查 `REF_COUNT_UNUSED`）。
  - `VmReader<'a, Fallible/Infallible>`、`VmWriter<'a, Fallible/Infallible>`（`read_fallible`/`write_fallible` 配合异常表捕获用户态缺页）。
- **论文引用**：ATC '25 Figure 8 & Table 10 & Figure 9（KernMiri 100% 覆盖 `mm` `unsafe` 块并捕获真实 UB）；SOSP '25 CortenMM（去 VMA 树直操 MMU，1.2×–26× 加速，Verus 20s 验证）；ASE '26 KVerus Table 6（自动补齐 23 个函数、21.0% 证明代码）。

### 第 04 集：跨越 Ring 0 与 Ring 3 的雷区——安全的用户态与内核态交互
- **源码路径**：`ostd/src/user.rs`、`ostd/src/arch/x86/trap/{syscall.rs, syscall.S, trap.S}`、`ostd/src/mm/vm_space.rs`、`ostd/src/mm/tlb.rs`、`ostd/src/sync/rcu/mod.rs`
- **核心符号**：
  - `UserMode::loop_with_until`、`UserModeHooks`、`ReturnReason`（纯 Safe）；底层 `run_user_mode` 跳 `enter_user_mode`（`swapgs` + 快速 `sysretq` / 回退 `iretq`）。
  - `VmSpace::{activate, reader, writer, cursor, cursor_mut}`；`CursorMut::map(frame: UFrame, prop)`（编译期阻断 Typed 内核页映射给用户态）与 `map_iomem(io_mem: IoMem<Insensitive>)`。
  - `TlbFlusher::{issue_tlb_flush_with, dispatch_tlb_flush, sync_tlb_flush}` + `RcuDrop<T>`（等待跨核 IPI 与 RCU 宽限期后再释放页帧）。
- **论文引用**：ATC '25 Figure 3（用户态交互 API 范例）；Converos Table 1（`rflags.DF` 未清零与 FPU 状态缺失真实缺陷）。

### 第 05 集：纯安全 Rust 写设备驱动——DMA、IOMMU 与外设隔离
- **源码路径**：`ostd/src/mm/dma/{dma_coherent.rs, dma_stream.rs, util.rs}`、`ostd/src/arch/x86/iommu/{mod.rs, dma_remapping/, interrupt_remapping/}`、`kernel/core/comps/virtio/src/{lib.rs, queue.rs, dma_buf.rs, device/, transport/}`
- **核心符号**：
  - `DmaCoherent::alloc` 与带方向类型标记的 `DmaStream<ToDevice / FromDevice / FromAndToDevice>`（纯 Safe，底层绑定 Untyped `USegment`）。
  - `iommu::init` 保留 `IoMem<Sensitive>`；`dma_remapping::map/unmap` 与 `interrupt_remapping::alloc_irt_entry` 强制硬件级 DMA 与中断隔离。
  - `kernel/core/comps/virtio/src/lib.rs`（`#![deny(unsafe_code)]`）实现全套零 `unsafe` Virtio 驱动。
- **论文引用**：ATC '25 Figure 6（IOMMU 池化优化使 Nginx/Redis 额外开销压至 ≤2.3%）、Figure 10（安全驱动 API 完整示例）。

### 第 06 集：绝不让自旋锁持有人休眠——原子模式与并发原语
- **源码路径**：`ostd/src/task/atomic_mode.rs`、`ostd/src/task/preempt/guard.rs`、`ostd/src/irq/guard.rs`、`ostd/src/sync/{spin.rs, rwlock.rs, rcu/mod.rs, wait.rs}`、`ostd/src/cpu/local/{static_cpu_local.rs, cell.rs}`
- **核心符号**：
  - `unsafe trait InAtomicMode`、`AsAtomicModeGuard`、`might_sleep()`、`DisabledPreemptGuard`、`DisabledLocalIrqGuard`。
  - `SpinLock<T, PreemptDisabled/LocalIrqDisabled>`、`RwLock`（含 `upread`）、`Rcu<P>`、`WaitQueue`/`Waiter`/`Waker`。
  - `cpu_local!`（`.cpu_local` 链接段）与 `cpu_local_cell!`（x86 `gs:` 单指令无锁访问）。
- **论文引用**：Converos Figure 6 & Table 1–2（12 模块、20 个并发 Bug、4 人月）、Figure 14–15（`Mutex::try_lock` `then_some` 误用与 `RwLock` 26 秒活锁）。

### 第 07 集：连调度器和分配器都不信任——OSTD 安全策略注入
- **源码路径**：`ostd/src/task/scheduler/mod.rs`、`ostd/src/task/processor.rs`、`kernel/core/src/sched/sched_class/mod.rs`、`ostd/src/mm/frame/allocator.rs`、`ostd/src/mm/heap/{mod.rs, slot.rs, slab.rs}`、`osdk/deps/{frame-allocator,heap-allocator}/src/lib.rs`
- **核心符号**：
  - 调度器：`inject_scheduler(&'static dyn Scheduler<Task>)` + `Task.switched_to_cpu: AtomicBool`（`processor.rs` 自旋等待旧 CPU 释放栈，防止坏调度器双核并发跑同一任务）。
  - 页帧分配器：纯 Safe `GlobalFrameAllocator` + `Frame::from_unused` 原子校验 `MetaSlot` 拦截重复/非法 `Paddr`。
  - 堆分配器：纯 Safe `GlobalHeapAllocator` + 私有构造的线性令牌 `HeapSlot` + `Slab<const SLOT_SIZE: usize>`。
- **论文引用**：ATC '25 Table 4/5/6（三大策略注入 API）、Table 8（`FrameAlloc::alloc` 二次校验仅 6.7%、`yield_now` 0.6%、`Box::new` 0.7%）。

### 第 08 集：实战上手——用 OSDK 与 100 行纯安全 Rust 写内核与 Hypervisor
- **源码路径**：`osdk/src/{main.rs, cli.rs, commands/, base_crate/main.rs.template}`、`ostd/src/vm/{mod.rs, gpm_space.rs, guest_mode.rs}`、`book/src/rfcs/0003-hypervisor-support.md`
- **核心符号**：
  - `cargo osdk new/build/run/test/debug/profile`；`base_crate/main.rs.template` 通过弱符号自动装配默认安全分配器。
  - Hypervisor 三大纯 Safe 原语：`GuestPhysMemSpace`（EPT/NPT 映射 `UFrame`）、`GuestMode::execute<H: GuestModeHooks>`、`GuestReturnReason::{VmExit, KernelEvent}`。
- **论文引用**：ATC '25 Figure 4（Asterinas/OSTD/OSDK 全景栈）、Figure 7（Safe Rust 代码高速增长而 TCB 几乎不膨胀的曲线）。

### 第 09 集：无缝兼容 Linux 生态——240+ 系统调用、SCML 与 NixOS 自举
- **源码路径**：`kernel/core/src/syscall/{mod.rs, arch/}`、`book/src/kernel/linux-compatibility/syscall-flag-coverage/`（10 类 `.scml`）、`tools/sctrace/src/{scml_parser.rs, scml_matcher.rs}`、`flake.nix`、`distro/etc_nixos/`、`test/nixos/`
- **核心符号**：`handle_syscall` → `arch::syscall_dispatch`（全量 `#![deny(unsafe_code)]`）；`Patterns::from_scml_files` 与 `validate_scmls.yml` CI 校验；Asterinas NixOS 支持 systemd、Podman、桌面与自举编译。
- **论文引用**：ATC '25 Table 7 & Figure 5（Linux ABI 兼容与基准）；ICSE '26 RusyFuzz（系统调用 MIR 断言引导模糊测试，发现 70 个 Panic/漏洞，覆盖率 +14.4%）。

### 第 10 集：云原生与机密计算战场——Intel TDX、Firecracker 与安全容器
- **源码路径**：`ostd/src/arch/x86/tdx_guest.rs`、`ostd/src/arch/x86/trap/mod.rs`、`ostd/src/arch/x86/cpu/context/tdx.rs`、`ostd/src/mm/frame/unaccepted.rs`、`ostd/src/mm/dma/util.rs`、`ostd/src/arch/x86/boot/pvh/{note.S, mod.rs}`、`tools/firecracker_args.sh`
- **核心符号**：
  - TDX：`unprotect_gpa_tdvm_call` / `protect_gpa_tdvm_call`、`if_tdx_enabled!`（让上层 Virtio 驱动零感知透明共享 DMA 页）、`VirtualizationExceptionHandler`（`#VE` 处理）、`accept_memory_on_bsp`/`ap`（并行接受大内存）。
  - Firecracker PVH：`.note.Xen` 段 `__pvh_boot`、`HvmStartInfoV0/V1`、`make kernel BOOT_PROTOCOL=pvh`。
  - Kata / CoCo：`kata-qemu-coco-dev-asterinas` 与 `kata-qemu-tdx-asterinas`。
- **论文引用**：FAST '26 MlsDisk（Table 1 适配层 0.4 kLoC vs Linux 5.2 kLoC；Figure 10–13 读写吞吐提升 7.3×–21.1×）；ACSAC '18 + ASPLOS '20 + OC3 '24 Talk。
