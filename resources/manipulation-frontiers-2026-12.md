# 机械臂操作研究前沿 · 2026 年 12 月

[Wiki 首页](../index.md) · [讨论记录](../discussions/manipulation-frontiers.md)

核验日期 2026-12-09。范围包括固定单臂、双臂和人形平台的上肢操作。以 CoRL 2026 主会与工作坊、近期论文、项目报告、公开仓库和客户发布为样本，按正在解决的问题选取代表项目。本文没有做全量论文统计或真机复跑。 [CoRL 2026](https://www.corl.org/) · [OpenReview 会场](https://openreview.net/group?id=robot-learning.org%2FCoRL%2F2026) · [双臂灵巧工具工作坊](https://bimanual-tool.github.io/)

## 1. 扩展任务覆盖与工具使用

**Gemini Robotics 2.5** 在 2026 年 11 月的报告中覆盖 200 个任务，包括夹取食物、打蝴蝶结和移液。研究要解决的是怎么样让同一策略兼顾刚性器具、柔性物体、精细力度和多种机器本体。作者公布了按任务类型的相对提幅和速度，主要面向合作伙伴部署。未在该发布页找到一套可直接下载复跑的 2.5 策略与 200 项任务包。 [DeepMind 报告](https://deepmind.google/blog/gemini-robotics-2-5-accelerates-real-world-physical-intelligence/)

**智元 GE-Act 2.0** 同配方比较 300、1,200、5,000 和 30,000 小时的联合训练数据。100 项任务、每项每本体每档 10 次，G1-OP 平均成功率由 17.1% 升到 44.1%，数据占比较低的 G2-90D 从 13.4% 升到 31.1%。这是世界动作模型跨任务、跨本体扩大训练数据的受控参照。主结果还显示不少任务仍未稳定解决。 [作者论文项目页](https://ge-act-v2.github.io/)

## 2. 从人、手持设备和其他机器人借数据

**NVIDIA GR00T 2** 把多视角未来视频和动作联合去噪，混用约 40 万小时第一视角人类视频、1 万小时手持 UMI 夹爪和 2.35 万小时机器人遥操。72 项 Dexter 真机任务的人类视频比例对照里，平均任务进度由 50% 升到 70%。另有 50 项任务的目标机器人适配试验，先前只在人类或其他机器人数据中见过这些任务，目标机器人平均成功率由零样本 40% 升到每任务五条示范后 95%，每项 LoRA 微调约需一张 RTX 5090 上 30 分钟。两个数字来自不同试验，任务进度与成功率分别理解。 [NVIDIA 项目报告](https://research.nvidia.com/labs/gear/gr00t-2/)

**Being-H0.5** 将人手与不同机器人动作映射到共享动作空间，有公开的预训练、后训练权重和部分数据，官网仓库也链接了 SO101 教程。**Being-H0.8** 技术展示则扩展到触觉与未来状态的联合建模，体现在视频遮住接触点时还能用什么感知信号。H0.5 的发布物与 H0.8 的研究结果分别核对。 [Being-H 仓库](https://github.com/BeingBeyond/Being-H) · [H0.5 权重](https://huggingface.co/collections/BeingBeyond/being-h05) · [H0.8 研究页](https://beingbeyond.com/research/being-h08/)

这条路线延续了 [WiLoR 与人手标注](../resources/wilor.md) 和 [OneHand 徒手示教](../cases/onehand.md) 的问题。人类视频主要提供场景、对象和动作意图。手持采集更容易给出可映射的轨迹，带力或触觉的真机轨迹仍有独特用途。比较时具体问，在完成率相同的条件下，目标机器人的新增示范能减少多少。

## 3. 做好接触阶段的感知与微动作

**FACT（CoRL 2026）** 把两类失败拆开验证：模型是否会发出足够小的纠偏动作，以及它是否会根据接触力调整。增加低噪声阶段的训练采样，并引入力状态及历史。五项接触任务共近 2,500 次真机试验，覆盖不同方法和消融设置。π₀.₅ 骨干的 FACT 平均 66.0%，同骨干最强对照 ForceVLA 40.5%。每种设置每项 40 次，初始与目标位姿来自训练时同一分布。 [论文方法与结果](https://arxiv.org/html/2608.01402#S7) · [作者项目](https://stanford-iprl-lab.github.io/fact/)

**InsertAnything** 只用仿真预训练一个带三维指尖力的局部插入策略，换目标件后在真机插 USB-A、插头、直流插接件、汽车电池连接器以及齿轮啮合，八种任务各做 20 次，合计 152/160。换件时校准对应目标位姿，策略观察目标与力，证据聚焦于插入控制阶段。论文另外报告最低 0.02 mm 名义装配间隙，属于独立的标准孔实验。 [论文 §3.4 和附录 S4](https://arxiv.org/html/2609.24511)

- 代码抽查提交 `c076fee`。官方仿真入口是 `scripts/rl_games/play.py`，发布 L 孔及六角孔两份权重，均为 26 维策略观测。部署入口 `run_multi_episode_closed_loop.py` 要求将双侧指尖测力转到 `panda_hand`、相加并去基线和平滑，再作为 `force_K_debug` 送入策略。实机还要兼容 Franka 控制栈和标定目标。核对了源码与权重文件清单，未上板运行。 [仿真检查点](https://github.com/mzhsoul/InsertAnything/blob/c076feed4ed9b09433d110c8fb62445f1e6dc395/source/InsertAnything/InsertAnything/tasks/direct/insertanything/checkpoints/README.md) · [发布权重](https://huggingface.co/tOMRmA/InsertAnything-checkpoints/tree/main) · [真机接口](https://github.com/mzhsoul/InsertAnything/blob/c076feed4ed9b09433d110c8fb62445f1e6dc395/source/InsertAnything/InsertAnything/tasks/direct/insertanything/sim2real/README.md)

**MIDAS Hand** 代表末端硬件本身也在变化。13 个主动自由度、283 个三轴触觉测点，发布设计、控制和触觉接口、仿真模型与遥操工具。关心的变量包括机械顺应性、可维护性、触觉覆盖和数据采集能否复用。 [论文](https://arxiv.org/abs/2607.14487) · [硬件项目](https://midas-hand.com/)

## 4. 用真机练习补上最容易失败的一步

**Physical Intelligence RLT** 从冻结的 VLA 提取较小的“RL token”，用小型 actor/critic 专练容易失败的接触子阶段。网线插接案例用了约 2 小时训练历时，其中约 15 分钟是实际机器人数据，余下包含复位等开销。团队按每 10 分钟完成的成功次数衡量吞吐。示范和初始策略仍用于把机器人带到可练习的区域。 [RLT 实验报告](https://www.pi.website/research/rlt)

## 5. 多步任务要能监视与恢复

**Agentic GR00T 2** 把分步计划、完成判定和掉件恢复交给代理，把难以写成轨迹脚本的接触操作交给学到的控制策略。YAM 从倒在桌面的散件开始，装玩具飞机、拖拉机、汽车分别成功 98、97、97 次，各 100 次。把强化学习后训练的执行策略换成仅监督后训练时，整轮五根网线从 19/20 降到 12/20，整轮五个充电器从 20/20 降到 2/20。计数单位是完成一整轮，两项均在团队设定的工位内。与 [Auriga](../cases/auriga.md) 研究的代理直连控制和 [ScaleVLA](../cases/scalevla.md) 的充电器范例可以对照其系统分工，任务、平台与成功率不可直接合并。GR00T 2 项目页标注代码计划 12 月，截至核验日未在 NVIDIA 官方模型目录核到此代或 Turbo 权重。 [系统与逐任务结果](https://research.nvidia.com/labs/gear/gr00t-2/#agentic-control) · [官方模型目录](https://huggingface.co/nvidia/models?search=GR00T)

**π₀.₆-MEM** 补足分钟级的状态记忆，比方说已经做过哪一步、什么物体曾被移动。动作局部控制、状态持续估计和失败后恢复是不同层面的研究问题。 [MEM 项目报告](https://www.pi.website/research/memory)

## 6. 把精度与真实反馈频率一起优化

**RTPolicy** 聚合头部和双腕三路图像并压缩视觉 token，用四步流匹配输出动作块，部署端异步预测和拼接执行轨迹。RDK S600 INT16 单次推理 30.35 ms、RDK S100 149.72 ms。真机成功率表在 RTX 4090 测，三项双臂任务均分 72%，对照 π₀.₅ 为 52%，各任务每方法 50 次、相同 200 条示范。最难的工件装配是 30% 对 12%。两类数字分开引用。 [论文 §V–VI](https://arxiv.org/html/2610.41625#S5)

- 代码抽查提交 `2a090e5`。`scripts/eval/run_robotwin2.py` 按配置调用 RoboTwin 原评测接口，适配 PyTorch、ONNX 和 TensorRT，另有异步推理配置及 Agent 可阅读的安装文档。公开资源明确列出 RoboTwin 预训练和 `lift_pot` 的多个推理格式。仅据这份发行清单不能复跑上面列出的三项真机结果。 [仓库资源](https://github.com/D-Robotics-AI-Lab/RTPolicy/blob/2a090e509555f227ea07bac69da2339b11fc1ccc/README.md) · [流式接口](https://github.com/D-Robotics-AI-Lab/RTPolicy/blob/2a090e509555f227ea07bac69da2339b11fc1ccc/rtpolicy/deployment/robotwin_streaming.py)

## 7. 评测从固定任务表扩展到真机上的新任务

**RoboChallenge Zero** 通过每月更新题集，公开指令和评分、不给任务专属示范。初始报告 11 个多模态系统、6 项任务、每项每模型 5 个独立试验，共 330 次真机评测。**XDOF Ember-0** 在六个 YAM 双臂工位上用绳结、展开 T 恤、工具取物等任务评估使用控制工具的模型，并记录进度。两者都提示评估时要注明可用工具、超时、分母、难例和实际干预。 [RoboChallenge Zero 技术报告](https://robochallenge.ai/docs/robochallenge_techreport_ZERO.pdf) · [Ember-0 报告](https://www.xdof.ai/blog/evaluating-llms)

与 [RoboDojo](../concepts/robodojo.md) 等固定基准并行，真实工位的数字孪生也用于策略筛选。NVIDIA 的数字孪生对照中，14 个 GR00T 2 策略在同一 25 项 YAM 任务集上的真机与仿真成功率相关性 Pearson 0.92、Spearman 0.89。适用范围是其配对任务与检查点。 [NVIDIA 数字孪生对照](https://research.nvidia.com/labs/gear/gr00t-2/#simulation-evaluation)

## 8. 实际应用按工序、节拍和人工干预衡量

**BMW / Figure 02** 是客户披露的狭义工序试点。BMW 在 2026 年发布的回顾称，2025 年 Spartanburg 试点在约 1,250 运行小时内处理超过 9 万个钣金件，为焊接定位。记录的是既有车型产线上的特定工序。**Amazon Vulcan** 在仓库用力感知进入拥挤货格取放，Amazon 报告已从 Spokane 扩展到 Hamburg 的更复杂拣取；这是固定工位上感知与末端机构结合的例子。现场应把成功件/小时、接管频率、稳定运行与换线成本结合起来解释。 [BMW 客户报告](https://www.press.bmwgroup.com/global/article/attachment/T0455864EN/644966#page=4) · [Amazon 现场披露](https://www.aboutamazon.com/news/operations/amazon-proteus-robot-europe-investment-employee-support)
