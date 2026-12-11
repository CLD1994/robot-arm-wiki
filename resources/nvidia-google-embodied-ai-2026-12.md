# NVIDIA 与 Google 具身智能进展 · 2026 年 12 月

[Wiki 首页](../index.md) · [机械臂研究前沿](manipulation-frontiers-2026-12.md) · [使用机器学习的落地案例](learning-based-manipulation-deployments.md)

核验于 2026-12-10。重点是 2026 年 10 月至 12 月上旬的操作研究，向前补充理解技术栈所需的发布。台架实验、厂商工作流演示、工厂概念验证分别理解。公开资源核对到文档、源码、模型目录和视频发布页，未运行模型、仿真训练或真机。

> 同样看起来像双臂自主做事，模型可能在学连续动作、协调已有技能，或帮工程师写并调试控制程序。复刻之前先找出视频里真正需要训练的那部分。

## NVIDIA

| 发布 | 做了什么 | 当前可获得什么 |
|---|---|---|
| **GR00T 2 / 2 Turbo，11 月 CoRL，12 月 1 日再次列入发布组合** | [Isaac GR00T](../concepts/isaac-gr00t.md) 系列的世界动作模型。把当前观测、指令与机器人状态用于联合预测后续多视角画面和动作。预训练混合第一视角人类视频、手持/穿戴设备示范和机器人遥操。Turbo 用 2B 联合 Transformer 和更紧凑的视频编码，支持 G1 上的本体执行。 | 白皮书、示例视频、部分人类视频数据已公开。12 月再查 NVIDIA 官方模型 API 与 Isaac-GR00T 主分支，仍未确认可下载的 2 / 2 Turbo 官方权重和完整策略实现。项目页写代码计划 12 月。论文中的 RTX 5090 半小时是 50 项实验中单任务的少样本微调口径。 [项目与论文](https://research.nvidia.com/labs/gear/gr00t-2/) · [12 月公告](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Open-Models-Advance-Frontier-for-Enterprises-and-Industries/) · [官方模型目录](https://huggingface.co/nvidia/models?search=GR00T) |
| **GR00T N1.7-3B，7 月技术平台发布后开放训练和部署工作流** | 视觉语言骨干换为 Cosmos-Reason2-2B，再用流匹配动作头生成动作块。作为较早的开放 VLA，已能从公开检查点出发适配其他机械臂。 | 官方基础、DROID、LIBERO 等检查点，以及 Python 推理接口、训练工具和真机示例。 [模型](https://huggingface.co/nvidia/GR00T-N1.7-3B) · [技术说明](https://developer.nvidia.com/blog/develop-humanoid-robot-policies-end-to-end-with-nvidia-isaac-gr00t/) |
| **Cosmos 3，5 月 31 日发布** | [Cosmos](../concepts/nvidia-cosmos.md) 系列的多模态世界基础模型，可进行物理场景推理、生成多视角世界状态并作为动作模型的底座。GR00T 2 项目称基于 Cosmos，其白皮书具体列出冻结的 Cosmos-Reason1 指令编码器。 | 可下载 Cosmos3-Nano 等检查点。用于真机时，还需要针对机器人和任务的策略，以及适配观测与控制的执行接口。 [技术与权重](https://research.nvidia.com/labs/cosmos-lab/cosmos3/index.html) · [Nano 模型卡](https://huggingface.co/nvidia/Cosmos3-Nano) · [GR00T 2 白皮书](https://research.nvidia.com/labs/gear/gr00t-2/assets/gr00t2_whitepaper.pdf) |
| **Isaac Sim 6.2、Isaac Lab 3.0、Newton、Isaac Lab-Arena，10–11 月** | Isaac Sim 做场景和传感器仿真，Isaac Lab 做大批量策略训练与后训练。3.0 可在 PhysX 和 Newton 间选求解器，Newton 支持布料、线缆等变形对象。Lab-Arena 提供任务、机器人和策略的组合式评测。 | 公开发行页、环境和运行脚本。厂商报告在指定视觉灵巧操作基准上训练吞吐可达 2.5 倍，随软硬件和任务变化。 [Isaac Sim 6.2](https://forums.developer.nvidia.com/t/isaac-sim-6-2-general-availability/386512) · [Isaac Lab 3.0](https://github.com/isaac-sim/IsaacLab/releases/tag/v3.0.0) · [Lab-Arena](https://github.com/isaac-sim/IsaacLab-Arena) · [CoRL 报告](https://blogs.nvidia.com/blog/robotics-simulation-advancements-corl/) |
| **Isaac OS，10 月 21 日** | 基于 Holoscan 的机器人运行时，把传感流、GPU 推理、控制和驱动接进有实时性要求的数据流。发布同时展示 Agile ONE SN 参考人形和 Jetson Thor。 | 有公开运行时仓库、参考应用和硬件接口。开发流程也把 GPT-6 Astra 用于生成或调整仿真场景与训练配置。 [发布](https://nvidianews.nvidia.com/news/nvidia-advances-isaac-platform-for-general-purpose-robotics-with-new-reference-humanoid-frameworks-simulation-pipelines-and-data) · [Isaac OS 仓库](https://github.com/nvidia-isaac/isaac-os) · [GTC 实例](https://www.nvidia.com/en-us/on-demand/session/gtcberlin26-sb61077/) |

### 方法与演示

- **先从人类视频学，再用少量真机数据适配。** GR00T 2 用未在目标机器人上出现过的 50 项任务测迁移，论文报告零样本平均成功率 40%，每项提供五条示范后到 95%。另一个只给人类材料的任务用双灵巧手给漏斗铺滤纸、润湿，成功率 65%。穿戴设备示范还迁移到双手准备香蕉酸奶。后两项涉及本体、视角与接触器具变化下的技能迁移。 [GR00T 2 演示和对照](https://research.nvidia.com/labs/gear/gr00t-2/)
- **让代理分步骤定位，学习策略执行接触操作。** Agentic GR00T 2 由外层推理模型标出抓点、放点和手臂，每步结束重新观察。YAM 从散件开始装玩具飞机、拖拉机和汽车，在该工位各 100 轮分别成功 98、97、97 轮。项目还展示 G1 上 Turbo 与 SONIC 舀取并送爆米花、清理桌面。G1 配置的优化后单次预测中位延迟是 RTX 5090 的 38 ms 和机载 Jetson Thor 的 124 ms，预测约 1.6 秒的全身动作块，再由 SONIC 以 50 Hz 执行。顶层推理独立运行，两项时延只衡量 Turbo 的预测。 [代理控制](https://research.nvidia.com/labs/gear/gr00t-2/#agentic-control) · [全身演示和时延口径](https://research.nvidia.com/labs/gear/gr00t-2/)
- **让真机视频生产训练数据。** SimFoundry 从视频估计物体掩膜、深度、三维网格和位姿，再为物理仿真编译场景，导出 OmniGibson 或 USD。V2D 从人的示范切分与检索片段，三维重建、动作重定向至目标手臂，在仿真里训 PPO 专家，生成示范并训练 GR00T N1.7。GRAIL 研究用三维资产和生成视频提供人形动作先验。 [SimFoundry](https://github.com/NVlabs/SimFoundry) · [V2D 工作流](https://github.com/nvidia-isaac/video_to_data/blob/main/docs/e2e_workflow.md) · [GRAIL](https://research.nvidia.com/labs/dair/grail/)
- **让策略记住更长历史，或让代理反复改进策略。** RoboTTT 在 N1.7 加推理期间更新的快速权重，以 8,192 个时间步的视觉动作上下文做 YAM 双臂真机多步组装。ENPIRE 研究让编码代理在任务可自动复位、自动验收的工位试跑及更新策略，项目报告的 99% 是最多 8 次机会的 pass@8。6 月已有论文，作为研究脉络参照。 [RoboTTT 全程演示](https://research.nvidia.com/labs/gear/robottt/) · [ENPIRE 方法](https://research.nvidia.com/labs/gear/enpire/) · [ENPIRE 框架](https://github.com/NVlabs/ENPIRE)

### 公开代码怎么接起来

- **N1.7 的 SO-100/SO-101 三明治示例。** 在 `83485ee` 提交核对了示例和策略文档。LeRobot 数据经 `convert_v3_to_v2.py` 转换，`so100_config.py` 注册 `NEW_EMBODIMENT` 的观测与动作格式，共用 `examples/finetune.sh` 训练。`open_loop_eval.py` 用已记录观测检查输出，再用 `run_gr00t_server.py` 加 `eval_so100.py` 接真实机械臂。部署要对应相机、串口、支持的身体配置和该任务的微调权重。公共权重可直接作为基座。 [固定提交示例](https://github.com/NVIDIA/Isaac-GR00T/blob/83485ee431d67abd90f3d7032e917df368bef05f/examples/SO100/README.md) · [策略接口](https://github.com/NVIDIA/Isaac-GR00T/blob/83485ee431d67abd90f3d7032e917df368bef05f/getting_started/policy.md)
- **V2D 的抬纸巾盒示例。** `run_e2e.sh` 调度各阶段，重定向数据驱动 Isaac Lab PPO 源专家，采集仿真示范并转 LeRobot，再微调 N1.7。仓库有 `.claude/skills`、`.codex/skills`、脚本与任务配置。Hugging Face 有明确标注仅用于仿真的任务权重，适配 Vega/Sharpa、三路 RGB 和 58 维关节动作。完整训练集可根据公开流程重新生成，模型卡未报告该检查点经真机测试。 [源码与 Agent Skills](https://github.com/nvidia-isaac/video_to_data) · [任务检查点](https://huggingface.co/nvidia/video-to-data-GR00T-N1.7-finetuned-tissue-box-lift)

## Google / Google DeepMind

| 发布 | 做了什么 | 当前可获得什么 |
|---|---|---|
| **Gemini Robotics 2 / ER 2 / On-Device 2，7 月 30 日** | [Gemini Robotics](../concepts/gemini-robotics.md) 有动作、推理和边缘执行三个角色。Robotics 2 是能控全身和双臂的 VLA，ER 2 负责空间理解、任务分解、进度监控和多机器人协调，On-Device 2 是在设备上跑的动作模型，可用新本体的少量示范适配。 | ER 2 有公开 Gemini API 和 AI Studio，Google Cloud 10 月另行公布其产品接入。动作和 On-Device 模型面向早期合作伙伴。团队展示同一 Robotics 2 检查点控制不同手型的 Apollo 2 和夹爪式 Franka Duo。 [官方发布](https://deepmind.google/blog/gemini-robotics-2-brings-whole-body-intelligence-to-robots/) · [ER 2 API](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-robotics-er-2/) |
| **Gemini Robotics 2.5，11 月 10 日** | 继续扩展工具操作、柔性物体和多类本体。团队在约 200 项任务上评估，包括用夹子取点心、打结和移液。现场把 ER 跟踪工序与 2.5 VLA 控手臂分开。 | 发布页是合作伙伴部署，未确认公共下载权重或 200 项任务包。报告有逐任务图表。某些任务提升后仍有失败，例如折裤子从 0% 到 40%。 [正式发布与逐项图](https://deepmind.google/blog/gemini-robotics-2-5-accelerates-real-world-physical-intelligence/) |
| **Gemini 4 Argon、Carbon、Hydrogen 与 Antigravity Robotics，10–11 月** | 通用 Gemini 用相机与坐标做空间推理，调用工具，编写和迭代控制器。Argon 示范从影片重建仿真、动作反馈与数据标注。较快的 Hydrogen 结合 [Robotics 插件](../concepts/google-antigravity-robotics.md)，把硬件接入、MuJoCo、视觉定位与控制接起来。 | 通用模型有云 API。Antigravity 插件和 Skills 开源，公开示例支持 SO-101、YAM、Franka FR3 Duo 等，按硬件选驱动和标定。 [Argon 演示](https://developers.googleblog.com/gemini-4-argon-for-robotics/) · [Hydrogen 和插件](https://developers.googleblog.com/gemini-hydrogen-for-robotics/) · [插件仓库](https://github.com/google-deepmind/robotics-antigravity-plugin) |
| **MuJoCo Playground 1.0，11 月 9 日。MuJoCo 4.1，12 月 1 日** | 开源物理仿真和训练例程。Playground 1.0 用 `reaf-sim` 将机械臂及传感器 I/O 与任务逻辑分开，公开图像强化学习、系统辨识、遥操和 sim-to-real 示例，可配 MuJoCo Warp 加速。 | 公开软件、环境和训练及部署代码。用 `mujoco_playground.rl.rsl_rl.train` 与 `play` 能从 CPU 倒立摆入门。实体机器人需要适配型号与接口。 [Playground 1.0](https://github.com/google-deepmind/mujoco_playground/discussions/383) · [MuJoCo 版本](https://github.com/google-deepmind/mujoco/releases) |
| **Genie 4，10 月 27 日** | 生成可交互场景的世界模型。Google 将其用于探索机器人与代理的训练环境。MuJoCo 提供可显式设置动力学参数、测定接触结果的物理仿真。 | Genie 4 发布时为受邀研究预览，公开材料没有供下载的机器人执行策略。 [Genie 4 说明](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/) |

### 方法与演示

- **汽车产线分拣。** 配备 SharpaWave 手的 Apollo 2 从散料箱取金属支架，按顺序放入工位料架并补空位。Google 报告在奔驰两处实际产线上的概念验证成功率 96%，发布未给样本量、接管率或按班次的持续吞吐。ER 跟踪进度，2.5 动作模型控手臂。 [奔驰工位演示](https://deepmind.google/blog/gemini-robotics-2-5-accelerates-real-world-physical-intelligence/)
- **双臂肥皂店、传送带分零食。** 顾客网页下单后，两台 YAM Pro 摆放包装盒、拣选薄荷或柑橘皂并取一张打印便签。另一项先从草图和真实工位图片搭 MuJoCo，再从移动传送带真机拣零食。Google 的约一小时是传送带演示的开发用时，跨设备移植和长期吞吐未标定。 [两项发布视频](https://developers.googleblog.com/gemini-hydrogen-for-robotics/)
- **Spot 踩踏板扔罐、单臂扶正杯子。** Argon 用 MuJoCo 试踩垃圾桶踏板和平衡，再在 Spot 真机上踩开盖、把易拉罐投进去。另一个台架给模型相机画面、坐标网格和动作原语，经多步反馈把倒着的杯子扶正，再放进纸巾。 [Argon 真机演示与提示词](https://developers.googleblog.com/gemini-4-argon-for-robotics/)
- **看双臂折纸视频，反向标注动作和失败。** Argon 从 ALOHA 2 折狐狸视频输出时间对齐的任务目标、语义子步骤、接触级动作，并在卡住和重试时保持进度分数不变。这是能用于训练数据清洗和评分的方法展示。另一个拼 ARGON 字母的片段由模型逐段观测和引导视频世界模型生成。 [数据标注与生成视频](https://developers.googleblog.com/gemini-4-argon-for-robotics/)

### 公开插件里实际有什么

核对 Google DeepMind 仓库 `771c75e` 提交。插件 manifest 将硬件接入、感知、运动规划、视觉伺服和仿真技能打包。以 YAM 抓块为例，其 Skill 可串接 `i2rt-yam-bringup` 做驱动和通信检查、`workspace-calibration` 标定相机和工作区、`rgb-object-localization` 找目标、`motion-planning` 规划，最后用 `visual-servoing` 的 OpenCV 图像反馈细调。图像推理可由 Gemini API 提供，连续控制由具体驱动和求解器执行。公开内容有安装入口、Agent Skills 和硬件脚本，肥皂店完整应用与机器人配置未在所查仓库确认。 [安装入口](https://github.com/google-deepmind/robotics-antigravity-plugin/blob/771c75e318656c770d4acfc0e4b92935d8bf4620/README.md) · [插件 manifest](https://github.com/google-deepmind/robotics-antigravity-plugin/blob/771c75e318656c770d4acfc0e4b92935d8bf4620/plugins/robotics/plugin.json) · [视觉伺服代码说明](https://github.com/google-deepmind/robotics-antigravity-plugin/blob/771c75e318656c770d4acfc0e4b92935d8bf4620/plugins/robotics/skills/visual-servoing/SKILL.md)
