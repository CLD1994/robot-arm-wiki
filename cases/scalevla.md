---
title: ScaleVLA
published: 2026-11-16
verified: 2026-12-09
platform: 双臂 ARX X5
evidence: 真机受控实验与仿真基准
---

# ScaleVLA · 双臂插充电器

[返回索引](../index.md) · [维护日志](../log.md) · [动作头与复现讨论](../discussions/scalevla.md) · [模型与动作术语](../glossary.md#模型与动作)

[ScaleVLA](../concepts/scalevla-model.md) 是清华大学、北京大学、上海交通大学和银河通用合作的视觉语言动作模型。它把相机画面、任务指令和机器人状态变成一段机械臂控制指令。这个案例用双臂插充电器检验，更强的视觉语言骨干能否提升精密操作表现。第一版论文于 2026 年 11 月 16 日提交。 [论文 v1](https://arxiv.org/abs/2611.21607) · [作者项目页](https://galaxygeneralrobotics.github.io/scalevla/)

## 机械臂实际做了什么

1. 右臂用夹爪从桌上抓起手机充电器。
2. 右臂把充电器交给左臂，左夹爪接住。
3. 左臂将插脚对准插排、插入，再松开夹爪。成功判据是插入并松夹。

任务取自机器人评测基准 [RoboDojo](../concepts/robodojo.md)。论文用双臂 ARX X5 自行搭建真机工位，从顶部和左右腕部相机获取观测。团队用遥操作采集示范，评测时由训练出的策略执行，操作员判定成败。参考布局接近主要训练位置，分布外布局会平移或旋转充电器，或移动插排。 [论文 §4.5 和附录 C.4](https://arxiv.org/html/2611.21607v1) · [真机实验区](https://galaxygeneralrobotics.github.io/scalevla/#real)

## 技术方案

- **视觉语言骨干** · 冻结 [DeepSeek-V4.1-Flash-1017](../concepts/deepseek-v4-1-flash-1017.md)。这个模型接收图像和文字，ScaleVLA 每个动作块运行一次骨干，直接读取其中的图像和指令特征。 [论文 §3](https://arxiv.org/html/2611.21607v1#S3) · [架构图](https://galaxygeneralrobotics.github.io/scalevla/#method)
- **动作头** · 复用 NVIDIA 机器人模型 [Isaac GR00T N1.7](../concepts/isaac-gr00t.md) 的动作头实现，用机器人示范从随机初始化开始训练。动作头结合视觉语言特征与机器人状态，生成连续控制量。真机对照中的三种策略均执行 16 步动作块。 [论文 §3 和附录 C.4](https://arxiv.org/html/2611.21607v1) · [动作头构建源码](https://github.com/GalaxyGeneralRobotics/ScaleVLA/blob/main/scalevla/model/head.py)
- **真机数据与对照** · 论文记录了 171 段完整遥操作示范、132 段插入片段，共 303 段，并报告留出 26 段用于验证。三组使用同一动作头设计、真机数据和训练预算。[π₀.₅](../concepts/pi05.md) 是 Physical Intelligence 的机器人策略，在这个对照中只提取它的视觉语言骨干特征来训练动作头。 [论文 §4.5 和附录 C.4](https://arxiv.org/html/2611.21607v1)

## 结果与边界

| 指标 | Cosmos-Reason2-2B + 动作头 | π₀.₅ + 动作头 | ScaleVLA |
| --- | ---: | ---: | ---: |
| 真机参考布局成功 | 4/10 | 8/10 | 9/10 |
| 真机分布外布局成功 | 5/15 | 7/15 | 8/15 |
| 成功试验中插入阶段耗时中位数 | 85.9 秒 | 81.2 秒 | 58.1 秒 |
| 成功试验中全流程耗时中位数 | 147.1 秒 | 132.0 秒 | 114.4 秒 |
| 真机客户端动作块往返延迟中位数 | 311 毫秒 | 262 毫秒 | 384 毫秒 |

耗时统计来自参考布局中成功的试验。论文报告的主要优势集中在对准和插入。每个策略对参考布局只试了 10 次，对分布外布局试了 15 次。 [论文表 8](https://arxiv.org/html/2611.21607v1#S4.T8)

- **仿真样本效率** · [LIBERO](../concepts/libero.md) 是桌面机器人操作仿真基准。在其 Goal 子集，每项任务给 ScaleVLA 10 条示范时得到 87.8%，2B 骨干用 50 条得到 85.6%。两者都用 10 条时，2B 为 55.0%。 [论文表 7](https://arxiv.org/html/2611.21607v1#S4.T7)
- **仿真泛化** · 完整示范集训练后，LIBERO 四个套件平均为 96.1%，带环境和物体扰动的 LIBERO-PRO 平均为 45.1%，较小骨干最高 31.3%。 [论文表 2–3](https://arxiv.org/html/2611.21607v1#S4.T2)
- **仿真推理延迟** · RoboCasa 测得每动作块约 216 毫秒，硬件为四张 H200。真机客户端测得的是整段往返，见上表。 [论文表 6](https://arxiv.org/html/2611.21607v1#S4.T6)

## 可复刻资源

| 资源 | 能用来做什么 |
| --- | --- |
| [ScaleVLA 官方 GitHub](https://github.com/GalaxyGeneralRobotics/ScaleVLA) | Apache-2.0 代码，涵盖数据转换、骨干特征提取与缓存、动作头训练、服务和 LIBERO、RoboCasa、DexJoCo 闭环评测。 |
| [DeepSeek-V4.1-Flash-1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017) | 下载视觉语言骨干。官方 ScaleVLA README 记录的骨干服务配置为四卡，每卡至少 141 GB 显存，并使用带提前退出补丁的 vLLM。 |
| [ScaleVLA 的 LIBERO-Goal 数据与训练说明](https://github.com/GalaxyGeneralRobotics/ScaleVLA#1-prepare-data) · [公开 LeRobot 数据](https://huggingface.co/datasets/IPEC-COMMUNITY/libero_goal_no_noops_1.0.0_lerobot) | 从公开数据开始，沿仓库流程提取特征、训练动作头、启动策略服务并在仿真中做闭环评测。 |
| [RoboDojo 基准](https://github.com/RoboDojo-Benchmark/RoboDojo) · [官方基准数据集](https://huggingface.co/datasets/RoboDojo-Benchmark/RoboDojo) | 查看任务、场景与接口来源，并核对 RoboDojo 的机器人配置。ScaleVLA 论文另行采集了同类插接任务的真机遥操作数据。 |

**复刻状态** · 仿真路线有官方代码、公开骨干和仿真数据。核对项目页、仓库 README 和 GitHub Releases 后，尚未找到论文所用的已训练真机动作头、原始真机遥操作数据或完整 ARX X5 部署配置。动作流程可以依据公开材料重建。复现论文的真机数字仍取决于这些材料或重新采集、训练和标定。本页核验了公开材料和链接，尚未运行训练或真机试验。 [官方代码](https://github.com/GalaxyGeneralRobotics/ScaleVLA) · [GitHub Releases](https://github.com/GalaxyGeneralRobotics/ScaleVLA/releases) · [论文真机实验](https://arxiv.org/html/2611.21607v1#S4.SS5)

## 案例视频

| 可观看地址 | 看什么 |
| --- | --- |
| [项目介绍 MP4](https://galaxygeneralrobotics.github.io/scalevla/media/promo.mp4) | 作者的带解说概览。 |
| [ScaleVLA 成功插入 MP4](https://galaxygeneralrobotics.github.io/scalevla/media/real/p13_scalevla.mp4) | 同一参考布局的三视角镜头。可观察右臂交接到左臂插入，网站标注 4 倍速。 |
| [2B 对照 MP4](https://galaxygeneralrobotics.github.io/scalevla/media/real/p13_cosmos.mp4) · [π₀.₅ 对照 MP4](https://galaxygeneralrobotics.github.io/scalevla/media/real/p13_pi05.mp4) | 同一布局的两段对照，均未完成插入，网站标注 4 倍速。 |
| [真机试验播放器](https://galaxygeneralrobotics.github.io/scalevla/#real) | 可切换模型、参考或分布外布局，以及成功或失败片段。 |

## 待跟进

- 真机动作头、原始示范数据和部署配置是否公开。
- 是否出现独立复现，或同一策略在不同插头、插排和臂型上的对照结果。
