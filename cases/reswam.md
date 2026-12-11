---
title: ResWAM · 视觉残差监督与桌面操作
verified: 2026-12-09
---

# ResWAM · 视觉残差监督与桌面操作

[Wiki 首页](../index.md) · [讨论记录](../discussions/reswam.md)

[ResWAM](../concepts/reswam-model.md)（Residual World-Action Model）由密歇根州立大学、Cisco、密歇根大学和 IBM Research 合作提出。它让动作分支与未来的视觉特征变化分支在同一个 DiT 中交换信息。每个基准分别训练一个多任务模型。论文的「无机器人预训练」特指未先用目标基准之外的机器人动作轨迹预训练该策略。它使用预训练视觉模型和具身 VLM，并从下游动作示范学习。 [论文 v1](https://arxiv.org/html/2611.19559v1) · [项目页](https://chongyu-fan.netlify.app/posts/reswam/)

## 它到底预测什么

从同一条训练示范取当前帧与动作块末端的未来帧 `t+H`。冻结的 [DINOv3](../concepts/dinov3.md) 提取 patch 特征，先池化到 8×8、每视角 64 个 token，再按 token 做 LayerNorm，用未来特征减去当前特征来监督视觉分支。约 0.5B 参数的双分支 DiT 同时学习动作序列和这一差值。可训练的 [RynnBrain 1.1](../concepts/rynnbrain-1-1.md) 提供当前图像和指令上下文，同时使用机器人自身状态。公开实现保留 RynnBrain 的 24 个视觉层和前 16 个文本层。以 LIBERO 侧车记录为例，骨干约 1.755B、DINOv3 约 0.086B、双分支约 0.494B，总计约 2.335B。 [论文 §4–5](https://arxiv.org/html/2611.19559v1#S5) · [残差实现](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/reswam/models/objective.py#L76-L82) · [骨干实现](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/reswam/models/rynnbrain_encoder.py#L65-L90) · [发布配置](https://huggingface.co/OPTML-Group/ResWAM-LIBERO/blob/e1ad69e9725f2a8dc89e96b433703d771aa4019f/resolved_config.json)

0.960 是 LIBERO 上前后 DINOv3 特征的余弦相似度，RoboTwin 2.0 的对应值是 0.823。把预测残差加回当前特征后，对真实未来特征的相似度分别提高到 0.982 和 0.899。LIBERO 的有效秩从完整未来特征的 15.22 到残差的 22.06，表示变化能量分布在更多特征方向。相似度和秩都不能换算成静止像素比例或物理预测精度。 [论文图 2、6](https://arxiv.org/html/2611.19559v1#S6)

推理从动作与残差的独立噪声开始，**每个动作块做 10 次同步 Euler 更新**，两个分支每轮交互。只把动作交给控制器，视觉残差不解码成视频。RoboTwin 的 VLM 看头部与双腕相机，残差分支只看头部视角。Fast-WAM 的原论文另有训练保留视频监督、执行时跳过未来生成的做法。ResWAM 的区别是用视觉特征差值做监督，并保留轻量视觉分支参与推理。 [论文 §5](https://arxiv.org/html/2611.19559v1#S5) · [同步采样](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/reswam/models/objective.py#L146) · [RoboTwin 配置](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/configs/robotwin2.yaml) · [Fast-WAM 论文](https://arxiv.org/abs/2603.16666)

## 机械臂实际做了什么

| 评测 | 条件和动作 | ResWAM 结果 | 论文表中对照 |
| --- | --- | --- | --- |
| [LIBERO-Plus](../concepts/libero-plus.md) | 普通 LIBERO 四套任务示范训练，在 10,030 局扰动上直接评测。预测 8 步，执行 8 步 | 81.1%，模型 92.2 ms | VLA-JEPA 79.5%，LaWAM 76.6% |
| [RoboTwin 2.0](../concepts/robotwin-2.md) | 仿真双臂 50 项操作，每项 clean、random 各 100 局，共 10,000 局。两种域的示范均用于训练。预测 32 步、B 样条平滑、执行 16 步 | **93.8%**（93.6% / 94.0%），模型 **99.4 ms** | LingBot-VA 92.2%，Fast-WAM 91.8%，π₀.₅ 79.8% |
| [RoboDojo](../concepts/robodojo.md) | 仿真双臂 ARX X5。35 项训练，42 项评测，54 个任务配置、2,100 局。预测 32 步，执行 10 步 | 9.40% / 13.41 Score，模型 99.7 ms | π₀.₅ 6.91% / 11.41 |
| Franka Research 3 真机 | 单臂 FR3 + Franka Hand，DROID 风格架设。每项评测 30 次，经过本地任务示范训练 | **72/90（80.0%）**，模型 **92.7 ms** | π₀.₅ 63/90（70.0%） |

真机动作是开上层抽屉、放入红橡皮并关好 **27/30**，将黄瓜放到盘里 **29/30**，将三块积木叠成塔 **16/30**。三项目用同一个真机多任务策略，训练 30k 更新、动作预测长度 32。+10 个百分点是这 90 次试验中的 9 次成功差。未见对原始动作示范量的逐项披露。 [论文表 1–4、附录 C](https://arxiv.org/html/2611.19559v1#S6)

**榜单边界。** 截图的第一是论文对照表范围内。RoboTwin 官方榜的标准训练口径固定为 50 条 clean 示范 × 50 项任务（2,500 条）。ResWAM 用 Fast-WAM 的 clean + random 数据，仓库配置记载 27,500 条源轨迹，清洗后 26,617 条。评测器还用专家规划器成功来筛选可接纳种子。RoboDojo 官方仿真榜于 2026-12-02 收录 ResWAM。2026-12-09 快照按 Average Score 排列为 **第 29，12.67 Score / 8.87% SR**，论文的 13.41/9.40% 保留为作者测量。榜上条目有各自提交条件。 [RoboTwin 官方榜协议](https://robotwin-platform.github.io/leaderboard) · [公开训练数据](https://huggingface.co/datasets/yuanty/robotwin2.0-fastwam/tree/aac262c35d02cc71b2f6ef670bd65fd9f2bb2547) · [RoboTwin 评测器](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/scripts/eval/eval_robotwin2.py#L1-L19) · [RoboDojo 官方榜](https://robodojo-benchmark.com/leaderboard?bench=sim)

## 哪部分增益有直接对照

RoboTwin 图 7 同一设计系列做了目标和分支的消融。仅动作 **89.9%**，加分支预测完整未来 DINOv3 特征 **90.9%**，用 VLM 视觉塔的特征做残差 **91.6%**，用冻结的 DINOv3 残差 **93.8%**。其中 **90.9% → 93.8%** 最直接回答了「完整未来和特征差值，哪个训练目标更适合这个策略」。无分支比较同时改变了架构和开销。差分对稳定背景有利，移动视角或变化的照明也会进入残差。论文未报告真机的同目标消融。 [论文 §6.3、图 7](https://arxiv.org/html/2611.19559v1#S6)

**延迟和计算口径。** 表中都在单张 NVIDIA RTX A6000（48 GB 型号）、batch 1、模型默认精度下，由预处理已上 GPU 开始，到生成 GPU 上的动作块结束，20 次预热、通常 1,000 次测量。真机设置下的 π₀.₅ 为 120.4 ms，比 ResWAM 多 27.7 ms（ResWAM 降约 23%）。该口径排除 CPU 图像预处理、网络传输和机器人执行。训练 2.7–4.0 TFLOPs 是单样本一次前后向，推理 1.0–1.4 TFLOPs 是单动作块（全 10 次更新），都不能直接换算训练 GPU 卡时或闭环控制频率。 [论文附录 D](https://arxiv.org/html/2611.19559v1#A4) · [RTX A6000 规格](https://www.nvidia.com/en-us/products/workstations/rtx-a6000/)

## 可复刻资源

核查代码提交 `c8564aa33ca1a039cbe7b1ec2ac27d203adb136f`，以及三个公开 HF checkpoint 的清单和随附 JSON。用隔离的 Windows CPU 环境跑原仓库的 `tests/test_smoke.py`，**7 项全部通过**，覆盖配置、归一化、清洗、桩编码器下的训练和采样。未加载完整策略权重或运行正式 GPU 仿真和真机。 [原仓库测试](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/tests/test_smoke.py)

- **RoboTwin 运行链。** `scripts/eval/eval_robotwin2.py` 提供 `run`、`worker`、`aggregate` 与 WebSocket `server`。按 14 维关节和夹爪的归一化统计编码状态，`sample_actions` 计算当前 DINO 特征和 VLM 上下文，`synchronous_sample` 联合生成残差及动作，再反归一化并平滑 32 步动作，仅执行其中 16 步。可在单 GPU 先缩小到单任务和少量试次。RoboDojo 则启动独立 Isaac Sim 客户端。 [RoboTwin 入口](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/scripts/eval/eval_robotwin2.py) · [系统实现](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/reswam/models/system.py#L222) · [RoboDojo 入口](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/scripts/eval/eval_robodojo.py)
- **数据与训练。** 配置固定 LIBERO、RoboTwin/Fast-WAM 与 RoboDojo 的数据集版本。数据准备产出窗口索引、清洗规则和归一化，DINO 可在线计算或预抽缓存，`train_*.sh` 通过 torchrun/FSDP 训练。RoboTwin 默认 4 GPU、全局 batch 256、100k 更新。HF 对应修订只发布分卷 tar 包，`--download` 只是下载，准备脚本实际读取展开的 `meta/info.json` 和 Parquet 文件，需先按数据卡解包。LIBERO 的 YAML 和随 checkpoint 的配置记录残差 loss 权重 **0.5**、6 维连续末端动作按**均值/标准差**编码，论文附录 C 写的是 **0.1** 和 **1/99 分位缩放**。评估发布权重时带上同一修订的 codec。 [LIBERO YAML](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/configs/libero_plus.yaml) · [LIBERO 发布配置](https://huggingface.co/OPTML-Group/ResWAM-LIBERO/blob/e1ad69e9725f2a8dc89e96b433703d771aa4019f/resolved_config.json) · [RoboTwin 数据](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/scripts/data_prep/prepare_robotwin2.py) · [RoboTwin 训练入口](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/scripts/train/train_robotwin2.sh) · [论文附录 C](https://arxiv.org/html/2611.19559v1#A3)
- **权重与依赖。** [LIBERO](https://huggingface.co/OPTML-Group/ResWAM-LIBERO/blob/e1ad69e9725f2a8dc89e96b433703d771aa4019f/resolved_config.json)、[RoboTwin](https://huggingface.co/OPTML-Group/ResWAM-RoboTwin2/blob/1b5f499e0cab45beafba2ac1c43b5fba08451497/resolved_config.json)、[RoboDojo](https://huggingface.co/OPTML-Group/ResWAM-RoboDojo/blob/b334326cedd24a43dfeb0765210b77df41640eec/resolved_config.json) 各发布约 9.34 GB 的 `model.pt`、`codec_statistics.json` 和 `resolved_config.json`。仓库提供 Python 3.10、PyTorch 2.6/CUDA 12.4 和各基准的锁定环境。官方安装路径另外取 RynnBrain、DINOv3 的配置和权重，固定 DINOv3 仓库的配置直链匿名访问返回 `401 GatedRepo`，按原样安装需要获准访问。包注册 `reswam-train` 和 `reswam-extract-dino`，核查源码树未找到安装型 Agent 插件或 Skill。 [安装脚本](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/scripts/env/setup_reswam.sh) · [CLI 注册](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/pyproject.toml#L49) · [DINOv3 模型卡](https://huggingface.co/facebook/dinov3-vitb16-pretrain-lvd1689m)
- **真机缺口。** 公共模型集合没有 FR3 权重及归一化，公开树仅有三套仿真评测和训练入口。未找到这三项真机示范、完整的工位与相机标定、控制部署配置、原始延迟记录或独立复验。现状可复跑仿真基准和试用动作服务，真机原成绩仍依赖上述材料。 [模型集合](https://huggingface.co/collections/OPTML-Group/reswam-6af8906dc9b6f21539b30934) · [仓库树](https://github.com/OPTML-Group/ResWAM/tree/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f)

## 推理部署显存

公开脚本的默认加载路径中，RynnBrain 按 BF16 加载，DINOv3 按 FP32 加载，双分支 DiT 的参数默认驻留 FP32，采样计算使用 BF16 autocast。用发布配置中的参数数量分别乘以每参数字节数，三部分合计约 **5.83 GB（5.43 GiB）** 权重驻留。若三部分权重全以 BF16 存储，纯权重算术下限是 **4.67 GB（4.35 GiB）**。HF 的约 9.34 GB 文件大小属于磁盘存储口径。 [参数清单](https://huggingface.co/OPTML-Group/ResWAM/blob/e1ad69e9725f2a8dc89e96b433703d771aa4019f/resolved_config.json) · [系统构造](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/reswam/models/system.py#L98-L151) · [DINOv3 加载精度](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/reswam/models/dinov3_encoder.py#L85-L97) · [迁移到 GPU](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/scripts/eval/eval_robotwin2.py#L163-L169)

单路、batch 1、仿真器分开的策略服务，**12 GB 显卡**可作为规划起点，**16 GB**余量更大，**8 GB**要按实际空闲显存与实测峰值判断。这个预算还需容纳 CUDA、临时激活、精度转换和分配器的开销。作者使用 48 GB RTX A6000 报告动作块延迟，未公布显存实测峰值或最小卡型。当前机器的 RTX 5080 共有约 16 GB，核验时约 13.8 GiB 可用，未在它上面跑完整模型。若与 RoboDojo 的 Isaac Sim 同卡运行，需另计渲染和物理进程显存。 [论文附录 D](https://arxiv.org/html/2611.19559v1#A4) · [Isaac Sim 5.1 系统需求](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/installation/requirements.html#system-requirements)

## 案例视频

[项目页](https://chongyu-fan.netlify.app/posts/reswam/) · [开场残差可视化短片](https://chongyu-fan.netlify.app/posts/reswam/assets/opening/opening_fullscreen_gt_projected.mp4)。该 MP4 直链已核对为 HTTP 200、video/mp4。项目页用它解释特征变化，可用来观察动作和热图。
