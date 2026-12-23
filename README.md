# Asterinas（星绽）操作系统 10 集深度教学视频脚本仓

本仓库用于管理 **Asterinas（星绽）Rust 框内核操作系统** 10 集系列教学视频的完整逐字脚本、分镜与视觉标注、源码实现核验记录及顶会论文参考资料。

每集视频控制在 **15–20 分钟**（约 3,600–4,500 字中文口播稿，按正常技术讲解语速 220–240 字/分钟计算），通过「真实痛点 → 朴素方案缺陷 → 核心机制与源码逐行拆解 → 论文实测与缺陷验证」四段式结构讲透关键设计与底层原理。

## 仓库结构

```text
.
├── README.md
├── docs/
│   ├── research_report.md        # 官方电子书知识图谱、10 集大纲与 B 站/YouTube 风格调研
│   ├── codebase_and_papers.md    # 7 篇官方顶会论文全集 + 10 集源码实现与符号逐一映射
│   └── refs/                     # 视觉风格参考图与官方架构图
└── episodes/
    ├── ep01-framekernel-architecture/
    │   └── script.md
    ├── ep02-ostd-sensitivity-classification/
    │   └── script.md
    ...
    └── ep10-tdx-firecracker-coco/
        └── script.md
```

## 10 集脚本与评审进度

每一集均在独立分支撰写并提交单独 PR，便于逐集评审内容深度、讲解节奏、源码准确度与视觉分镜设计：

| 集数 | 目录 | 主题 | 目标时长 | 对应核心论文 |
|---|---|---|---|---|
| 01 | `episodes/ep01-framekernel-architecture` | 宏内核 vs 微内核的百年困局：Asterinas 框内核破局之道 | 16–18 min | USENIX ATC '25 Framekernel / `;login:` '25 |
| 02 | `episodes/ep02-ostd-sensitivity-classification` | 如何用类型系统管住硬件：OSTD 敏感度分类原则 | 15–17 min | USENIX ATC '25 Framekernel |
| 03 | `episodes/ep03-safe-physical-memory-management` | 杜绝 UAF 与别名冲突：OSTD 安全物理内存管理与 CortenMM | 18–20 min | USENIX ATC '25 (KernMiri) / SOSP '25 Best Paper (CortenMM) / ASE '26 (KVerus) |
| 04 | `episodes/ep04-user-kernel-boundary` | 跨越 Ring 0 与 Ring 3 的雷区：用户态与内核态安全交互 | 16–18 min | USENIX ATC '25 Framekernel / ATC '25 Converos |
| 05 | `episodes/ep05-safe-drivers-dma-iommu` | 纯安全 Rust 写设备驱动：DMA、IOMMU 与外设隔离 | 16–18 min | USENIX ATC '25 Framekernel |
| 06 | `episodes/ep06-atomic-mode-and-concurrency` | 绝不让自旋锁持有人休眠：原子模式与并发原语 | 17–19 min | USENIX ATC '25 Converos |
| 07 | `episodes/ep07-safe-policy-injection` | 连调度器和分配器都不信任：OSTD 安全策略注入 | 16–18 min | USENIX ATC '25 Framekernel |
| 08 | `episodes/ep08-osdk-kernel-and-hypervisor` | 实战上手：用 OSDK 与 100 行纯安全 Rust 写内核与 Hypervisor | 16–18 min | USENIX ATC '25 Framekernel / RFC 0003 |
| 09 | `episodes/ep09-linux-abi-scml-nixos` | 无缝兼容 Linux 生态：240+ 系统调用、SCML、RusyFuzz 与 NixOS 自举 | 16–18 min | USENIX ATC '25 / IEEE/ACM ICSE '26 RusyFuzz |
| 10 | `episodes/ep10-tdx-firecracker-coco` | 云原生与机密计算战场：Intel TDX、MlsDisk、Firecracker 与安全容器 | 17–19 min | USENIX FAST '26 MlsDisk / ASPLOS '20 / ACSAC '18 |

## 统一色彩语义（配合动画与分镜）

- **暖红 / 琥珀色**：标记 `unsafe Rust` 与特权可信计算基（OSTD / TCB）
- **冷青 / 科技蓝**：标记纯 Safe Rust 的内核服务与驱动层（`#![deny(unsafe_code)]`）
- **灰绿色**：标记用户态进程、Guest VM 与不可信外部输入
