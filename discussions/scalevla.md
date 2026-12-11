> **重点总结**
>
> 实际意义在于提出了一笔值得算的账：当真机示范采集很贵时，多花算力能否省下足够多的示范？


# ScaleVLA 的动作头与真机复现

[返回索引](../index.md) · [ScaleVLA 案例](../cases/scalevla.md)

## 当前问题

已经谈过 ScaleVLA 的整体结构、双臂插充电器实验，以及[公开材料能支持的复现范围](../cases/scalevla.md#可复刻资源)。用户本轮希望进一步理解团队在 DeepSeek-V4.1-Flash-1017 上做了哪些工作，尤其关注动作头，同时委托维护后续讨论记录。真机复现是此前讨论的应用背景。

## 2026-12-09 · 从骨干特征到动作指令

### DeepSeek 和 Isaac GR00T 分别提供什么

- **DeepSeek 提供视觉语言特征。** 图像和任务指令经过冻结的视觉编码器和因果编码器。ScaleVLA 在语言解码器前取出每个 token 的 5120 维特征，保留原有顺序和图像标记。公开部署用 vLLM 提前退出补丁，并按动作块运行一次特征提取。训练时把特征提前算好并缓存。 [论文 §3](https://arxiv.org/html/2611.21607v1#S3) · [官方骨干部署说明](https://github.com/GalaxyGeneralRobotics/ScaleVLA#backbone-environment)
- **Isaac GR00T 提供动作头实现。** `build_head()` 用本地 JSON 构建 `Gr00tN1d7ActionHead`，训练从随机初始化开始。ScaleVLA 的 `FeatureMapper` 和动作头一起训练，并一起保存到 `policy.pt`。 [构建代码](https://github.com/GalaxyGeneralRobotics/ScaleVLA/blob/main/scalevla/model/head.py) · [训练与检查点代码](https://github.com/GalaxyGeneralRobotics/ScaleVLA/blob/main/scalevla/model/checkpoint.py)

### 动作头内部怎么工作

| 部分 | 输入与输出 |
| --- | --- |
| 特征映射和融合 | `FeatureMapper` 逐 token 做 LayerNorm 和两层线性投影，将 5120 维映射到 2048 维。后续四层自注意力融合图像与文字特征。掩码标记图像 token，并屏蔽补齐位置。 |
| 状态和动作编码 | 按机器人构型选用相应的编码器。当前机器人状态编码成状态 token，候选动作块里的每一个未来控制步编码成一个动作 token，并带有位置和流时间信息。 |
| 32 层动作 DiT | 自注意力让状态和一整段动作相互影响。交叉注意力读取骨干特征，轮流读取图像和非图像 token。流时间还通过自适应层归一化传入网络。 |
| 动作解码 | 按机器人构型解码整段候选动作在数值空间中的更新方向。推理结束后，策略服务按动作字段拆分结果并反归一化。 |

[论文架构](https://arxiv.org/html/2611.21607v1#S3.SS1) · [特征映射代码](https://github.com/GalaxyGeneralRobotics/ScaleVLA/blob/main/scalevla/model/mapper.py) · [动作头配置](https://github.com/GalaxyGeneralRobotics/ScaleVLA/blob/main/storage/configs/action_head/config.json) · [推理服务代码](https://github.com/GalaxyGeneralRobotics/ScaleVLA/blob/main/scalevla/serving/policy.py)

### 流匹配如何学到一段动作

1. **训练** · 取一段归一化的示范动作 `A` 和同形状的高斯噪声 `ε`，在流时间 `t` 构造 `A_t = (1−t)ε + tA`。让模型结合当时的相机特征、任务指令和机器人状态，预测方向 `A−ε`。损失只计入实际存在的控制步和动作维度。
2. **推理** · 从一段随机数值开始，用同一份图像和指令特征连续算四次更新方向。公开策略服务默认使用四步欧拉积分，每次把当前候选动作加上四分之一的预测方向。四次更新结束后，才将结果反归一化并交给控制客户端。

流时间衡量候选动作从噪声到成形的进度。动作块的时间轴表示机器人未来依次执行的控制步。论文中的 ARX X5 真机试验执行 16 步动作块，四次流更新发生在这段动作生成期间。公开仿真代码的共享头配置默认容纳 40 步和 132 维，并通过训练掩码和推理裁切适配各仿真任务的有效长度和维度。ARX X5 的实际动作字段仍待核实。 [论文训练与推理](https://arxiv.org/html/2611.21607v1#S3.SS2) · [论文真机协议](https://arxiv.org/html/2611.21607v1#A3) · [固定版本的 GR00T 动作头](https://github.com/NVIDIA/Isaac-GR00T/blob/944fe70/gr00t/model/gr00t_n1d7/gr00t_n1d7.py) · [公开数据处理代码](https://github.com/GalaxyGeneralRobotics/ScaleVLA/blob/main/scalevla/data/dataset.py)

### 对真机复现的影响

公开源码可以核查训练目标、张量结构和策略服务。接入自己的 ARX X5 时，动作头生成的每个数值还要依据训练时的定义还原成机器人命令。与原策略配套的检查点、动作字段映射与归一化统计、原始三路遥操作示范、控制时序及标定参数仍是复现缺口。 [案例的可复刻资源](../cases/scalevla.md#可复刻资源) · [检查点格式](https://github.com/GalaxyGeneralRobotics/ScaleVLA/blob/main/scalevla/model/checkpoint.py)

## 待讨论

- ARX X5 的状态与动作到底用了哪些字段，关节目标或末端目标如何定义，夹爪如何编码，16 步按什么周期执行。论文给出了动作块长度，当前公开仓库涵盖的机器人配置面向仿真。 [论文真机协议](https://arxiv.org/html/2611.21607v1#A3) · [公开机器人配置](https://github.com/GalaxyGeneralRobotics/ScaleVLA/blob/main/scalevla/data/embodiments.py)
- 建议的接续点是用一个简化例子追踪「多相机观测 → 当前状态 → 一段动作 → 控制客户端」，用来定位每一步需要的接口信息。仍待用户决定下一轮想优先深入的部分。


## 2026-12-09 · ScaleVLA 的研究贡献

**新问题** · DeepSeek 提供视觉语言骨干，Isaac GR00T 提供动作头实现。ScaleVLA 团队自己的工作是什么？

- **架构继承与策略训练** · 冻结 DeepSeek，复用 GR00T N1.7 动作头的实现，用机器人示范从随机初始化训练特征映射和动作头。动作块、DiT 和流匹配已有先例。 [论文方法与相关工作](https://arxiv.org/html/2611.21607v1#S2) · [动作头源码](https://github.com/GalaxyGeneralRobotics/ScaleVLA/blob/main/scalevla/model/head.py)
- **工程实现** · 团队接入 DeepSeek 编码器内部特征，编写提前退出补丁、逐 token 映射、缓存与策略服务，并提供检查缓存和在线特征一致性的脚本。骨干每个动作块只运行一次，四次流匹配更新复用其特征。 [vLLM 补丁](https://github.com/GalaxyGeneralRobotics/ScaleVLA/blob/main/storage/patches/vllm_early_exit.diff) · [特征检查](https://github.com/GalaxyGeneralRobotics/ScaleVLA/blob/main/scripts/check_features.py)
- **实验贡献** · 在各基准内统一动作 DiT 的架构和初始化、机器人示范和训练预算，重新训练各策略，比较 Qwen3-VL、Cosmos-Reason2 和 DeepSeek 等骨干。真机另行采集 ARX X5 遥操作数据，并加入使用过机器人数据预训练的 π₀.₅ 视觉语言骨干作为对照。 [论文实验设置](https://arxiv.org/html/2611.21607v1#S4.SS1) · [真机实验](https://arxiv.org/html/2611.21607v1#S4.SS5)
- **证据边界** · 结果支持更换整套预训练骨干有时能改善样本效率和任务表现。跨家族对照同时改变了模型架构和预训练，参数量的独立贡献仍待验证。真机仅有一项任务，相对 π₀.₅ 对照在参考和扰动布局中各多成功一次。 [论文少样本结果](https://arxiv.org/html/2611.21607v1#S4.T7) · [论文真机结果](https://arxiv.org/html/2611.21607v1#S4.T8)

本轮判断是，架构上以复用和工程适配为主，研究上主要贡献是把超大冻结 VLM 接入可执行策略，并测量更换骨干带来的实际收益和开销。

## 2026-12-09 · ScaleVLA 与 π₀.₅ 的参数和推理开销

- **参数口径** · DeepSeek 报告 552B 骨干参数，另有 196B Engram 条件记忆，合计约 748B，再加 ScaleVLA 动作侧参数。这个数描述完整来源权重，ScaleVLA 公开的推理路径提前退出，只使用所需编码器输出。NVIDIA 报告其原版 π₀.₅ 部署加载 3.35B 参数，LeRobot 的公开检查点元数据列出 3.617B 个张量元素。用 3.35B 作为分母，552B 和 748B 分别约为 165 倍和 223 倍。ScaleVLA 论文的 π₀.₅ 对照取 PaliGemma 第 10 层特征，并重训同款动作 DiT。公开论文未报告两条截断推理路径的完整参数计数。 [DeepSeek 技术报告](https://arxiv.org/html/2609.19969v1#S2) · [NVIDIA 部署说明](https://github.com/NVIDIA/TensorRT-Edge-LLM/blob/main/docs/source/developer_guide/models/pi05.md) · [LeRobot 检查点元数据](https://huggingface.co/api/models/lerobot/pi05_base?expand=safetensors) · [真机协议](https://arxiv.org/html/2611.21607v1#A3)
- **真机速度** · 同一插充电器任务执行 16 步动作块，客户端往返中位数为 ScaleVLA 384 ms、π₀.₅ + 动作头 262 ms。ScaleVLA 延迟多 122 ms，约高 47%。参考布局成功试验的全程用时中位数为 114.4 s 和 132.0 s，插入阶段为 58.1 s 和 81.2 s。 [ScaleVLA 表 8](https://arxiv.org/html/2611.21607v1#S4.T8)
- **部署成本** · ScaleVLA 官方骨干服务配置为四张每卡至少 141 GB 的 GPU。OpenPI 文档通用推理配置为单卡显存大于 8 GB，示例 RTX 4090。两者是各自部署说明，同一真机对照未提供足以换算钱、功耗或 FLOPs 倍率的测量。DeepSeek 报告预填充每 token 约激活 8B 参数，ScaleVLA 跳过文本解码并让动作块复用编码特征。 [ScaleVLA 硬件要求](https://github.com/GalaxyGeneralRobotics/ScaleVLA#prerequisites) · [OpenPI 硬件要求](https://github.com/Physical-Intelligence/openpi#requirements) · [DeepSeek 技术报告](https://arxiv.org/html/2609.19969v1#S2)

### 硬件配置能解释真机延迟差多少

- **真机表 8** · 384 ms 对 262 ms 比较的是客户端发出观测到收到 16 步动作块的往返延迟。论文明确统一了机器人客户端和安全限制，真机协议未逐组给出推理服务器的 GPU 型号、数量和利用率，也未做同硬件或同一模型的卡数消融。前一轮引用的 OpenPI 单卡部署示例属于原版 π₀.₅，无法据此确定表 8 对照组的硬件。 [论文表 8](https://arxiv.org/html/2611.21607v1#S4.T8) · [附录 C 真机协议](https://arxiv.org/html/2611.21607v1#A3)
- **RoboCasa 表 6** · 明确披露的对照是 ScaleVLA 用 4 张 H200、Cosmos-Reason2-2B 用 1 张 H200。每个 8 步动作块的客户端往返中位数为 215.8 ms 与 114.7 ms，骨干部分为 140.7 ms 与 44.7 ms，动作头部分为 72.1 ms 与 67.1 ms。这个对照同时改变了模型、输入 token 数和 GPU 配置。 [论文表 6](https://arxiv.org/html/2611.21607v1#S4.T6) · [附录 B 计时设置](https://arxiv.org/html/2611.21607v1#A2)
- 四卡为大骨干提供显存和张量、专家并行。稀疏专家激活、提前退出、动作块复用特征以及动作头的共同开销也影响端到端比例。按 GPU 数乘往返中位时间估算专卡串行分配量，RoboCasa 两组约为 0.863 与 0.115 H200·秒每块，约 7.5 倍。该数依赖独占分配和串行假设，用来说明硬件占用与用户等待时间是不同指标。 [论文 §4.3](https://arxiv.org/html/2611.21607v1#S4.SS3)

## 2026-12-09 · ScaleVLA 的实际意义

- **最直接的价值** · 在共享动作侧训练框架下，实验表明大型冻结视觉语言骨干能在部分机器人任务中提高有限示范下的成功率和抵抗扰动的能力。LIBERO-Goal 每任务 10 条示范时，ScaleVLA 为 87.8%，Cosmos-Reason2-32B 为 83.0%，2B 为 55.0%。在 LIBERO-PRO 的三个扰动设置上，ScaleVLA 平均 45.1%，同组最佳较小骨干为 31.3%。少样本训练的预处理仍使用完整数据集的归一化统计。 [论文表 7](https://arxiv.org/html/2611.21607v1#S4.T7) · [论文表 3](https://arxiv.org/html/2611.21607v1#S4.T3) · [附录 A](https://arxiv.org/html/2611.21607v1#A1)
- **部署依据有限** · 双臂真机只试了一项任务，每组策略一个训练种子。相对 π₀.₅ 骨干加同款动作头，参考布局 9/10 对 8/10，扰动布局 8/15 对 7/15。加上硬件开销口径不统一，这些结果不足以估算实际部署的成本收益。 [论文表 8](https://arxiv.org/html/2611.21607v1#S4.T8) · [真机评测协议](https://arxiv.org/html/2611.21607v1#A3)

本轮判断是，ScaleVLA 提供了一项有价值、边界明确的工程实证。它提出了一个值得继续测的取舍，即更强的预训练特征能否用更多算力换取更少的机器人示范。下一步的关键证据是把较小骨干放在相同任务、硬件预算和目标成功率下，比较示范采集成本、推理开销和每次成功的总成本。

## 2026-12-09 · 回顾调研方向与 Agentic Data Curation

讨论从「机械臂实际做了什么」起步，接着拆分 DeepSeek、GR00T 和 ScaleVLA 团队的工作，再追问公开代码、数据、检查点能复现到哪一步。比较 π₀.₅ 时，用户特别关注不同配卡下的延迟能说明什么。最终用户将本页顶部关于「多花算力能否省下足够多的真机示范」的原句标为重点。

由这些追问推断，用户想把机械臂研究读成一个可检验的工程问题。面对同一真实动作和目标成功率，要知道改了什么、收益能否归因、证据来自仿真还是真机，以及要付出多少示范采集、训练、部署和维护成本。公开材料能复跑到哪一步，是判断证据能否复核的一部分。

> **接续问题** · 当目标是在真机上稳定完成某个动作，提高骨干能力和改进示范生成分别能省下多少人工？两条路线达到同一成功率时，每次成功操作的总成本是多少？

[Agentic Data Curation 新案例](../cases/agentic-data-curation.md)把更多工作放在仿真采集和失败驱动的训练迭代，提供了同一问题的另一条技术路线。两篇论文各自定义任务和资源预算，后续要比较投入与产出，需要同任务、同评测分布和完整成本记录。本轮调研尚未运行训练或真机评测。

后续关于 Claude Code 实现和代理相对人工增量的追问，见 [Agentic Data Curation 讨论](agentic-data-curation.md)。
