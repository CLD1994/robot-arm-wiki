# 机械臂 LLM Wiki

追踪机械臂在真机或仿真里做过什么、用了哪些技术，以及哪些公开资源足以复现动作或复跑实验。

[概念索引](concepts/index.md) · 查阅案例涉及的模型、方法、基准和工具。

[术语表](glossary.md) · 查阅当前案例里容易混淆的术语和统计口径。

[机械臂操作研究前沿](resources/manipulation-frontiers-2026-12.md) · 2026 年 12 月，按数据、精密接触、恢复、部署与评测问题查代表工作。

[NVIDIA 与 Google 具身智能进展](resources/nvidia-google-embodied-ai-2026-12.md) · 模型、框架、训练方法、演示和公开代码入口。

[使用机器学习的机械臂落地案例](resources/learning-based-manipulation-deployments.md) · 按模型在感知、规划、动作或实验决策中的职责查具名案例与技术方案。

## 案例索引

| 案例                            | 机械臂做了什么            | 技术方案                      | 证据与复刻状态                                     |
| ----------------------------- | ------------------ | ------------------------- | ------------------------------------------- |
| [ScaleVLA](cases/scalevla.md) | 双臂抓取、交接并将手机充电器插入插排 | 冻结大型视觉语言骨干，使用流匹配动作头生成连续动作 | 真机受控实验。官方开放仿真训练与评测代码。原版真机策略权重和示范数据尚未查到公开入口。 |
| [Agentic Data Curation](cases/agentic-data-curation.md) | 把软木盘竖插进架子、将胶带放入抽屉并关上 | 代理迭代教师代码、合成示范和训练配方 | 仿真评测与双臂 YAM 真机零样本迁移。公开代码、示范和已训练策略。 |
| [3D World Simulator](cases/3d-world-simulator.md) | 双臂折布、插接、推 T 等操作 | 预测三维场景状态，并生成多视角图像、深度和触觉 | 六项 ALOHA 预测评测、三项真机策略对照。四项公开权重、数据和训练入口。 |
| [Auriga](cases/auriga.md) | 双臂交换 T 形块、插充电器，以及移动机械臂操作厨房设备 | 通用模型调用几何、轨迹预览与校验工具，按反馈调整动作 | RoboDojo、RoboCasa365 仿真。公开框架、CLI 和评测入口。 |
| [ResWAM](cases/reswam.md) | 单臂开抽屉放橡皮、放黄瓜、叠三块积木，以及双臂仿真操作 | 联合生成动作块和 DINOv3 视觉残差 | 三项仿真公开训练与评测代码及权重。FR3 真机数据和权重尚未核到。 |
| [OneHand](cases/onehand.md) | 徒手遥操作 Piper-X 双臂跟随，抓起和放下橘子 | WiLoR、RGB-D 深度融合、夹爪动作映射与双臂逆运动学 | 作者报告 DDC 真机展示。开放控制、仿真和板端量化脚本，BPU 编译权重需自行生成。 |

## 按动作查找

- **双臂协作、夹爪间交接、精密插接** · [ScaleVLA 的动作与试验条件](cases/scalevla.md#机械臂实际做了什么)
- **看演示、对照成功与失败** · [ScaleVLA 官方视频](cases/scalevla.md#案例视频)
- **找代码、权重和任务包** · [ScaleVLA 可复刻资源](cases/scalevla.md#可复刻资源)

- **仿真示范、失败分析与真机迁移** · [Agentic Data Curation 的证据与成本](cases/agentic-data-curation.md#成本与证据边界)
- **Claude Code 训练闭环与命令行** · [代理如何改进训练](cases/agentic-data-curation.md#代理在训练环节做什么) · [公开运行入口](cases/agentic-data-curation.md#可复刻资源)

- **折布、带触觉插接、推 T** · [3D World Simulator 的真机实验](cases/3d-world-simulator.md#机械臂实际做了什么) · [推理与重训资源](cases/3d-world-simulator.md#可复刻资源)
- **双臂交换、插充电器、失败后重新抓取** · [Auriga 的仿真动作与对照](cases/auriga.md#机械臂实际做了什么) · [执行框架与公开入口](cases/auriga.md#可复刻资源)
- **开抽屉放物、放黄瓜、叠积木** · [ResWAM 真机操作与仿真对照](cases/reswam.md#机械臂实际做了什么) · [公开权重与复跑入口](cases/reswam.md#可复刻资源)
- **徒手遥操、跟随抓放** · [OneHand 的真机展示与仿真规则](cases/onehand.md#机械臂实际做了什么) · [公开代码与板端部署](cases/onehand.md#可复刻资源)

## 仿真资源

- [SimReady Central](resources/simready-central.md) · OpenUSD 资产搜索、版本、下载和运行证据，附双臂与连接器抽查。

## 示范采集与感知工具

- [WiLoR](resources/wilor.md) · 单目人手三维重建、公开运行入口，以及转成机器人示范仍需的坐标和轨迹处理。

## 讨论记录

- [ScaleVLA 的动作头与真机复现](discussions/scalevla.md)
- [Agentic Data Curation 的训练闭环与实际贡献](discussions/agentic-data-curation.md)
- [3D World Simulator 的采用证据与同类比较](discussions/3d-world-simulator.md)
- [Auriga 的执行框架、对照与推理成本](discussions/auriga.md)
- [SimReady Central 的资产复用与接触验证](discussions/simready-central.md)
- [ResWAM 的视觉残差、速度口径与实测边界](discussions/reswam.md)
- [WiLoR 的人手标注与机器人示范](discussions/wilor.md)
- [OneHand 的徒手遥操、端侧量化与示范采集](discussions/onehand.md)
- [机械臂研究前沿与下一轮调研问题](discussions/manipulation-frontiers.md)
- [让闲置的双臂玩起来](discussions/idle-dual-arm.md)

[维护日志](log.md) · [维护约定](AGENTS.md)
