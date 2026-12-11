---
title: 3D World Simulator
published: 2026-11-03
verified: 2026-12-09
platform: 双臂 ALOHA 与 FlexiTac，另含 Deform360 单臂规划
evidence: 开环仿真预测、同工位真机策略评测与四件未见物体规划演示
---

# 3D World Simulator · 折布、插接与推物

[返回索引](../index.md) · [评测与部署术语](../glossary.md#评测与部署)

> **重点总结** · 同一个预测出来的 3D 状态能给策略提供固定相机、腕部相机和触觉三种观测。它能省多少真机试错，要看仿真能否筛出真机上会失败的策略，以及把世界模型训练出来需要多少真机数据。

[3D World Simulator](../concepts/3d-world-simulator-model.md) 是 Jimmy Wang 等在预印本 *Hybrid Particle-Voxel Dynamics for Multimodal 3D World Simulation* 中提出的动作条件世界模型。作者来自哥伦比亚大学、UC Berkeley、密歇根大学、NVIDIA 和 Analog Devices。给定起始观测和机器人动作，模型预测经过裁剪的操作区域下一步如何变化，再从同一状态渲染不同视角和接触信号。 [论文](https://arxiv.org/abs/2611.04492) · [项目页](https://jwang771.github.io/3dworldsimulator/)

## 机械臂实际做了什么

- **采集和开环预测。** 研究者遥操作配有 FlexiTac 指尖触觉的双臂 ALOHA，采集折布、插头插入插座、推 T 形块、装盒、穿绳和插记号笔六项任务。论文概述每项约 200 段、2 小时。开环实验给初始观测和录制的动作，预测状态逐步反馈给模型。 [论文 §4.1–4.2](https://jwang771.github.io/papers/3dws.pdf#page=7) · [项目开环演示](https://jwang771.github.io/3dworldsimulator/)
- **策略上真机。** 插接用腕部图像和触觉，折布用前视与腕视，推 T 形块用世界模型训练时未见的相机视点。作者每项分别在真机和模型内收集 100 条示范，附录给出每套示范 90 训练、10 留出。用模型生成的示范训练 [ACT](../concepts/act.md)、Diffusion Policy、[π₀.₅](../concepts/pi05.md) 和 Cosmos Policy，并在真机运行。图 6 按四种策略取均值。带触觉的插接策略明显优于仅视觉版本，折布结果接近真机数据训练，推 T 的合成数据组较低。世界模型本身仍从真机遥操数据学习。 [图 6](https://jwang771.github.io/papers/3dws.pdf#page=8) · [§4.3](https://jwang771.github.io/papers/3dws.pdf#page=9) · [附录 D](https://jwang771.github.io/papers/3dws.pdf#page=24)
- **用仿真评估策略。** 在上述三项任务上，不同策略及训练检查点的仿真和真机成功率相关系数分别为插接 0.958、折布 0.965、推 T 0.859。每个图点是一个检查点，仿真和真机各评 20 次，范围为原工位和所选任务。 [图 7 与 §4.4](https://jwang771.github.io/papers/3dws.pdf#page=9)
- **未见物体规划。** 用 [Deform360](../concepts/deform360.md) 训练的物体模型，作者另在训练未见的单臂 ALOHA 上演示四件未见物体的模型预测控制。此配置只建模物体的粒子。 [图 8 与 §4.5](https://jwang771.github.io/papers/3dws.pdf#page=9)

## 实现与速度口径

1. **点云 → 体素。** 用标定相机融合的点云作为输入，将位置、颜色和可用的触觉放进共同坐标系。稀疏 3D 卷积将点云压成紧凑体素表示。
2. **体素 → 下一步体素。** 3D U-Net 接收历史体素和当前动作，逐步预测下一状态。运行时反复使用自己的预测，误差仍可能累积。
3. **体素 → 多视角观测。** 解码器细化体素并生成粒子，视觉粒子携带 3D 高斯参数来渲染颜色和深度，触觉粒子在同一场景坐标下承载信号。可将工作区与外部静态背景、运动学机械臂资产合成。换场景或换臂的画面说明了渲染可编辑性。新机械臂的动力学证据需看单独的实验。 [论文 §3](https://jwang771.github.io/papers/3dws.pdf#page=3) · [项目的场景合成演示](https://jwang771.github.io/3dworldsimulator/)

- **吞吐。** 项目页称 RTX 5090 上 50+ FPS。公开 `demo/server_fast.py` 在一张卡上、持续按键时记录折布 46、装盒 42、推 T 58、装配 57 FPS，仓库指南给出的常用范围为 35–50 FPS。源码显示快速版用 BF16、局部细解码和 `torch.compile`，浏览器由服务端推送 JPEG。计数取最近 20 次动作推进的时间间隔，不能作为多相机并发吞吐、遥操往返延迟或真机控制频率。作者网站还使用未随仓库发布的 TensorRT 引擎。 [项目页](https://jwang771.github.io/3dworldsimulator/) · [快速入口及测量](https://github.com/jwang771/3d-world-simulator/blob/e17a08a20ce91561cfac6052410301c48a7a5456/demo/server_fast.py) · [计数实现](https://github.com/jwang771/3d-world-simulator/blob/e17a08a20ce91561cfac6052410301c48a7a5456/demo/session.py) · [仓库指南](https://github.com/jwang771/3d-world-simulator/blob/main/docs/guide.md#step-8-roll-out-and-render)
- **训练。** 论文报告自编码器和 3D 动力学模型各约 16 小时，均在 RTX 5090 上。训练分两段，时长约 32 GPU 小时，另需相机标定、数据采集、预处理、导出潜变量和下游策略训练。 [论文 §3.3](https://jwang771.github.io/papers/3dws.pdf#page=5) · [训练流程](https://github.com/jwang771/3d-world-simulator#dynamics-training)

## 对照结果与边界

论文表 1 平均六项 ALOHA 任务与 200 步开环预测。`Cosmos` 指表中经过多视角与深度适配的视频基线，正文引用 2025 年的 Cosmos 平台，附录没有给出型号或检查点。论文另在相关工作引用 Cosmos 3。截图的「全面超越 Cosmos 3」无法由该表支持。下游策略实验的 Cosmos Policy 则从 `Cosmos-Policy-ALOHA-Predict2-2B` 初始化。 [论文表 1](https://jwang771.github.io/papers/3dws.pdf#page=8) · [基线适配](https://jwang771.github.io/papers/3dws.pdf#page=23) · [策略配置](https://jwang771.github.io/papers/3dws.pdf#page=24)

| 指标 | 3D World Simulator | 表中 Cosmos | 其他基线最佳 |
| --- | ---: | ---: | ---: |
| PSNR ↑ | 23.24 | 18.51 | 20.59（Robot4DGen） |
| LPIPS ↓ | 0.240 | 0.441 | 0.340（Robot4DGen） |
| 深度绝对相对误差 ↓ | 0.097 | 0.147 | 0.163（IWS） |
| 深度准确率 δ < 1.25 ↑ | 0.913 | 0.833 | 0.791（IWS） |
| 场景 Chamfer 距离 ↓ | 7.72 | 12.43 | 10.43（Robot4DGen） |
| 物体 Chamfer 距离 ↓ | 11.52 | 16.64 | 15.97（Robot4DGen） |
| 触觉 L1 ↓ | 0.081 | 0.135 | 0.128（Robot4DGen） |

「其他基线」排除已单列的 Cosmos。表 1 没有为 Chamfer 列标注单位。Deform360 的 150 步留出物体结果里，几何距离优于 ParticleFormer（12.1 比 13.4 mm），但 PSNR 为 14.8，比 ParticleFormer 的 15.6 低。位置一致、观感好和物理准确是不同指标。 [论文表 1](https://jwang771.github.io/papers/3dws.pdf#page=8) · [Deform360 表 2](https://jwang771.github.io/papers/3dws.pdf#page=16)

## 与其他世界模型的定位

> **重点总结** · 3D World Simulator 最适合验证固定工位上的一个问题：同一次接触能否给固定相机、腕部相机和触觉提供一致的观测，让策略在仿真中的表现能预测它在真机上的表现。

可训练或评估策略的世界模型已有多条路线，公开的独立基准也分别衡量画面、动作执行、触觉和下游策略表现。3D World Simulator 于 2026 年 11 月发表预印本。现有证据以作者实验、公开实现和外部小规模试跑为主。本次未查到完整的独立真机复现或广泛部署，暂按研究原型看待。WorldOracle 论文的首轮模型包括 DreamDojo、Ctrl-World 和 Cosmos 3。它在本项目发布前已公开，参评名单只反映当时的评测范围。 [机器人世界模型综述](https://onlinelibrary.wiley.com/doi/full/10.1002/smb2.70053) · [WorldOracle](https://worldoracle-benchmark.github.io/) · [WorldArena 2.0](https://world-arena.ai/) · [预印本](https://arxiv.org/abs/2611.04492)

| 对照路线 | 代表系统提供什么 | 3D World Simulator 的差异 |
| --- | --- | --- |
| 大规模预训练视频模型 | DreamDojo 以约 4.4 万小时人类视频预训练后适配机器人。Cosmos3-Nano-Sim-Bimanual 接收起始图像、机器人动作和相机运动，按块输出视频，公开单卡推理与交互会话。 | 把环境的演化放在三维体素中，可单独读取几何、从新视角渲染和输出触觉。这里缺少统一任务的真机结果可直接排名。 [DreamDojo 代码](https://github.com/NVIDIA/DreamDojo) · [Cosmos 双臂模型](https://huggingface.co/nvidia/Cosmos3-Nano-Sim-Bimanual) · [Cosmos 会话入口](https://nvidia.github.io/cosmos-framework/inference_bimanual/) |
| 多视角视频与几何增强 | Ctrl-World 联合生成固定和腕部相机视角。Robot4DGen 预测多视角 RGB 与点图，用跨视角注意力加约束。 | 相机读取同一个预测 3D 状态。原论文六项 ALOHA 的 200 步均值中，模型对比 Robot4DGen 的场景 Chamfer 为 7.72 对 10.43，PSNR 23.24 对 20.59。该表衡量预测质量。 [Ctrl-World](https://ctrl-world.github.io/) · [Robot4DGen](https://robot4dgen.github.io/) · [表 1](https://jwang771.github.io/papers/3dws.pdf#page=8) |
| 3D 点流与动作规划 | PointWorld 学习点的位移，预训练用约 200 万段点流轨迹。作者展示从一张未见场景的 RGB-D 图像直接用模型预测控制驱动 Franka。 | 动力学在体素中预测，解码时生成新的粒子，避免使用跨帧点跟踪作为训练监督，能提供可渲染的传感器观测。对跨场景泛化，PointWorld 的单一预训练模型提供了另一类实验证据。 [PointWorld 项目](https://point-world.github.io/) · [PointWorld 训练和评估](https://github.com/NVlabs/PointWorld) · [3D World Simulator 基线配置](https://jwang771.github.io/papers/3dws.pdf#page=23) |
| 视觉与触觉世界模型 | ViTacWorld 用视角感知扩散模型同步预测前视、腕视和触觉，并将筛选后的合成示范加入真机示范以改善策略。 | 触觉粒子与可渲染几何共用场景坐标，可检查接触位置是否和各视角里的物体表面相符。两项工作使用不同任务与真机评测，触觉效果需同场验证。 [ViTacWorld 项目与真机对照](https://vitacworld.github.io/) · [统一表示](https://jwang771.github.io/papers/3dws.pdf#page=4) |

- **同量级帧率的硬件口径。** NVIDIA 报告 Cosmos3-Nano-Sim-Bimanual 在单张 GB300 上输出 480p 视频，48.1 FPS、延迟 166 ms。3D World Simulator 公开快速版在单卡上实测四项 42–58 FPS，项目页的硬件是 RTX 5090。一个是视频分块吞吐，一个是交互推进，输入、分辨率、输出与延迟口径均不同。 [Cosmos 性能页](https://research.nvidia.com/labs/cosmos-lab/cosmos-simulation/) · [3D World Simulator 快速版](https://github.com/jwang771/3d-world-simulator/blob/e17a08a20ce91561cfac6052410301c48a7a5456/demo/server_fast.py)
- **外部重训的边界。** 有人在 GitHub 报告用 Deform360 单条绳对象的 8 条训练轨迹重训，留出轨迹的开环点云出现断裂，并询问论文表 2 的物体划分与检查点选择。已核对一个配置差异，当前公开 `deform360/train.py` 的历史噪声上限是 0.04，论文表 4 的 Deform360 列为 0.4。这是外部小样本诊断，无法直接和作者 150 步、多物体结果比较。 [外部报告](https://github.com/jwang771/3d-world-simulator/issues/6) · [训练源码](https://github.com/jwang771/3d-world-simulator/blob/e17a08a20ce91561cfac6052410301c48a7a5456/deform360/train.py#L23) · [论文表 4](https://jwang771.github.io/papers/3dws.pdf#page=19)

## 可复刻资源

- **在线体验或本地推理。** 在线演示由服务端 GPU 驱动。Hugging Face 发布了 `cloth`、`box`、`pusht`、`assembly` 四种任务的 `vae.pth`、`dynamics.pth`、任务配置、起始潜变量轨迹和背景/手臂资产。用 `python -m demo.server_fast --release hub/checkpoints` 启动本地交互，或用 `scripts/rollout.py` 做离线预测。源码从 `demo/server_fast.py` 进入 `demo/server.py`，再由 `models/world_model.py` 加载任务、根据动作推进状态、解码和渲染。有命令行入口和 Python API。此仓库文件树未见独立 CLI 软件包或 Agent 插件、Skill 清单。 [在线交互](https://jwang771.github.io/3dworldsimulator/#demo) · [权重文件](https://huggingface.co/datasets/jwang771/3d-world-simulator/tree/main/checkpoints) · [运行入口](https://github.com/jwang771/3d-world-simulator#interactive-demo) · [模型实现](https://github.com/jwang771/3d-world-simulator/blob/main/models/world_model.py)
- **按公开数据重训。** 上述四项均有原始和处理后的数据，按任务公开约 112–210 段及训练/验证划分。仓库给出 `train_vae.py` → `export_latents.py` → `train_dynamics.py`。处理好的数据已含训练标签。若从原始录像重做全部标注，仓库说明用于生成标签的原版拟合机械臂高斯资产未随发布提供。环境文件用 Python 3.10、CUDA 12.8，维护说明给出 Blackwell 上从源码编译 `spconv` 的路线。 [数据清单](https://github.com/jwang771/3d-world-simulator/blob/main/docs/data.md) · [训练与预处理指南](https://github.com/jwang771/3d-world-simulator/blob/main/docs/guide.md)
- **完整论文复现。** 核对代码快照 `e17a08a` 和 HF 文件清单快照 `86c6dde`。项目发布中未见穿绳和插记号笔权重与数据，也未见 Deform360 的本项目训练权重、真机下游策略检查点、完整表 1 基线评测入口或在线 TensorRT 引擎。有 Deform360 训练代码和独立的公开数据。核验限于论文、源码和资产清单，本次未执行本地 GPU 推理或复训。 [固定代码快照](https://github.com/jwang771/3d-world-simulator/tree/e17a08a20ce91561cfac6052410301c48a7a5456) · [发布文件快照](https://huggingface.co/datasets/jwang771/3d-world-simulator/tree/86c6dde19734f77f9f538538f195d4327144cfe0) · [Deform360 数据](https://huggingface.co/datasets/brownu/deform360)

## 案例视频

[项目视频与交互](https://jwang771.github.io/3dworldsimulator/) · [真机插接 MP4](https://jwang771.github.io/3dworldsimulator/media/training_plug.mp4)。项目页将该组真机视频标为 20× 加速。插接直链于 2026 年 12 月 9 日返回 HTTP 200、`video/mp4`。
