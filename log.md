# 维护日志

## 2026-12-09

- 建立[机械臂 LLM Wiki](index.md)，录入 [ScaleVLA](cases/scalevla.md)。依据 v1 预印本记录真机双臂插接、仿真样本效率和延迟测量口径。
- 核对官方代码仓库、DeepSeek 骨干权重和 RoboDojo 任务来源。核验项目介绍和三段同布局的真机对照视频直链返回 `200` 与 `video/mp4`。
- 待跟进原版真机动作头权重、遥操作数据、真机部署配置和独立复现。
- 建立 [ScaleVLA 讨论记录](discussions/scalevla.md)。核对动作头对 Isaac GR00T 的复用、流匹配训练与推理、策略归一化和动作块长度，记录 ARX X5 尚待核实的接口信息。

- 新增 [Agentic Data Curation 案例](cases/agentic-data-curation.md)，核对 v1 与 v2 的基线差异、两项双臂 YAM 真机结果、公开权重和训练示范。核验官方概览 MP4 直链返回 200 与 video/mp4，并在 [ScaleVLA 讨论](discussions/scalevla.md)补录本轮调研方向。
- 建立[机械臂 Wiki 术语表](glossary.md)，统一示范与训练、模型与动作、评测与部署的用语和统计口径。恢复首页的 ScaleVLA 案例行。
- 调整术语表的链接方向，由案例引用术语。首页负责案例目录，术语的使用位置可通过反向链接查看。
- 精简[术语表](glossary.md)，保留当前案例与讨论中确有歧义或需要统一口径的 12 个条目，并更新收录标准。
- 建立[概念索引](concepts/index.md)和 10 个独立概念页，覆盖两个案例中的关键模型、方法、基准与工具，并在案例正文的使用位置补上简释与引用。
- 深入核对 [Agentic Data Curation 的代理工具与复跑入口](cases/agentic-data-curation.md#代理在训练环节做什么)，补记 Claude Code 会话调度、`tools/fx` 的能力、Coffee 的具体改动、公开版留出评测接口和 Claude Code / Codex 的运行边界。
- 在[维护约定](AGENTS.md#代码仓库调研)中加入代码仓库调研要求，记录实现链路、公开入口、复现边界和验证方式。
- 在 [Agentic Data Curation 的证据与成本](cases/agentic-data-curation.md#成本与证据边界)记录相对已有方法的贡献，核对插盘的等量示范对照与侧视节点源码，并标明缺少同预算的人在环和规则搜索对照。
- 新增 [3D World Simulator 案例](cases/3d-world-simulator.md)及 [模型概念](concepts/3d-world-simulator-model.md)、[Deform360](concepts/deform360.md)。核对 RTX 5090 帧率、论文 Cosmos 基线引用和真机结果，并对照源码及发布清单，记录四项任务的运行、重训和完整复现边界。
- 在 [3D World Simulator 的同类对照](cases/3d-world-simulator.md#与其他世界模型的定位)补记采用状态、视频与 3D 点流模型的差异、视觉与触觉路线、Cosmos 双臂版的速度口径，以及外部 Deform360 重训报告的适用范围。
- 补记 [Agentic Data Curation](discussions/agentic-data-curation.md) 和 [3D World Simulator](discussions/3d-world-simulator.md) 的讨论过程。保留用户的追问、证据如何改变判断和后续检验点，并从首页与相关讨论提供导航。
- 新增 [Auriga 案例](cases/auriga.md)与[讨论](discussions/auriga.md)，核对 RoboDojo 的五维等权成绩、推理档位、插充电器结果，以及 RoboCasa365 三组不同条件的测量。沿固定仓库提交核对 CLI、会话、动作网关和评测入口，验证四条插充电器回放直链。补充独立概念页和易混淆术语。
- 新增 [SimReady Central](resources/simready-central.md)、[SimReady 概念](concepts/simready.md)和[讨论记录](discussions/simready-central.md)。记录固定提交的目录规模，试查公开搜索 API，对照 FR3 Duo、UR17g-1300 和 M12 连接器的包与运行报告，并用 OpenUSD 加载 M12 四层、核对 BOM 哈希。
- 新增 [ResWAM 案例](cases/reswam.md)与[讨论](discussions/reswam.md)。核对视觉残差消融、RoboTwin 混域训练与榜单口径、RoboDojo 官方成绩和 RTX A6000 计时。核查三个公开权重的随附配置、数据解包与真机资源缺口，验证官方 MP4 直链和 7 项 CPU 冒烟测试。
- 补充 [ResWAM 推理部署显存](cases/reswam.md#推理部署显存)及[追问记录](discussions/reswam.md#追问-23-亿参数至少需要多少显存)。按各模块默认精度估算权重驻留，区分单路策略预算、论文测试显卡与同卡仿真开销。
- 新增 [WiLoR 调研](resources/wilor.md)、[讨论记录](discussions/wilor.md)及 WiLoR、MANO 概念页。沿固定提交核对检测、裁剪、重建、输出和 WHIM 下载逻辑。试跑官方在线单图重建并核验 MP4 直链，记录 DexImit 的轨迹生成与 WinDEX 的对照证据。
- 收录 [OneHand 双臂遥操](cases/onehand.md)、[讨论记录](discussions/onehand.md)与 MotrixSim、RDK S600 概念。核对固定提交的深度融合、夹爪映射、关节输出、仿真规则和 WiLoR 混合精度量化，分别记录 99 ms 延迟与 30 个结果每秒的口径。抽跑 42 项感知与驱动用例、假模型流水自检及仿真跟随测试。
- 新增 [机械臂研究前沿扫描](resources/manipulation-frontiers-2026-12.md)及[讨论](discussions/manipulation-frontiers.md)。按数据迁移、精密接触、真机练习、任务恢复、端侧、评测和现场部署记录近期证据，抽查 InsertAnything、RTPolicy 的固定源码入口和公开权重清单。
- 按用户澄清更新[前沿调研讨论](discussions/manipulation-frontiers.md)，新建[让闲置的双臂玩起来](discussions/idle-dual-arm.md)，记录已有设备、展示目标和待选玩法。

## 2026-12-10

- 新增[机械臂的真实落地场景](resources/manipulation-deployments-2026-12.md)，核对仓储、制造、食品、洗衣、温室、科研与人控操作的工序、成熟度和指标，并在[闲置双臂讨论](discussions/idle-dual-arm.md)记下用户先了解实际用途的选择。
- 扩展[机械臂落地场景](resources/manipulation-deployments-2026-12.md#更多应用场景)，补充焊接、民航打磨、三维全检、耐久测试、建筑构件打印、铁路和风机维修、混合废料分拣、辅助生活及在轨操作。
- 补齐[落地场景技术方案逐例拆解](resources/manipulation-deployment-technical-analysis.md)，覆盖 24 个案例，记录模型在感知、动作决策和实验选择中的作用、传统控制与遥操作，以及公开资料未披露环节的工程推测。修正 MIT 光学台使用的定位标记为 ArUco。

- 按用户要求设立[机器学习落地案例入口](resources/learning-based-manipulation-deployments.md)，按模型在感知、决策和动作中的职责筛选。补证 Chef 配餐工位的学习型视觉、ROMAIN 的缺陷检测训练和 GrayMatter 的公开研发模块，并记录现场部署证据的边界。

- 新增[NVIDIA 与 Google 具身智能进展](resources/nvidia-google-embodied-ai-2026-12.md)。核对 GR00T 2 公开状态、N1.7 与 Video to Data 入口，以及 Gemini Robotics 和 Antigravity 插件的角色与演示，记录对应仓库提交、访问条件与真机证据。补充 Cosmos、Gemini Robotics 和 Antigravity Robotics 概念页。
