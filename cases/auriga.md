---
title: Auriga · 通用模型如何执行机器人操作
aliases:
  - Auriga 案例
verified: 2026-12-09
---

# Auriga · 通用模型如何执行机器人操作

[返回 Wiki 首页](../index.md) · [讨论记录](../discussions/auriga.md)

StellarEdge AI 的 [Auriga](../concepts/auriga-harness.md) 是面向机器人执行的通用[代理运行框架](../glossary.md#模型与动作)。[GPT-6 Astra](../concepts/gpt-6-astra.md) 负责理解目标、生成操作步骤和根据反馈修订计划。框架提供三维测量、轨迹规划与执行校验。论文主评测没有训练或调用专用 VLA/WAM，使用通用视觉语言模型及已有感知模块 VGGT-Omega、SAM 3.1。截图里的「System 0」是转述标签，论文将这一路线称为 task-agnostic agent harness。两套论文结果均来自仿真。 [技术报告 v1](https://arxiv.org/html/2611.01112v1) · [项目主页](https://auriga.stelledge.com/)

## 机械臂实际做了什么

- **[RoboDojo](../concepts/robodojo.md)** 在 Isaac Sim 中模拟双臂 ARX X5，输入包括头部和双腕 RGB、机器人自身状态及已标定的相机参数。任务包括按顺序放物、两臂交换 T 形块、折布、插管和插充电器。一次记录中，右臂搬兔子时滑落，再抓时碰到篮沿停下。代理保留已完成的前两件，查看腕部图像，改抓兔子躯干并确认入篮，才继续放后两件。 [论文 §6.1.1、§6.6](https://arxiv.org/html/2611.01112v1#S6)
- **[RoboCasa365](../concepts/robocasa365.md)** 在仿真厨房里用 Omron 移动底盘搭载单臂 Franka Panda。任务包括开抽屉、转炉灶旋钮，以及由两至十五个子任务组成的厨房操作。一次洗菜中，移动底盘导致生菜脱落，代理改为停住底盘、沿台面将菜推滑进水槽，再打开水龙头。 [论文 §6.1.2、图 14](https://arxiv.org/html/2611.01112v1#S6)

## Harness 改了什么

1. **让目标能被测量。** 代理选目标，工具用标定相机把对应像素三角测量到三维空间，并给出重投影误差等信息。RoboDojo 还用头部 RGB 提取物体三维估计和分割。论文的 RoboDojo 主结果没有向代理暴露仿真真值深度或物体姿态。 [论文 §5、§6.1.1](https://arxiv.org/html/2611.01112v1#S5)
2. **让动作能被检查。** 代理指定夹指与物体接触的位置、容差、双臂时序等，也能现场生成多步 Python 程序。先暂停仿真预览轨迹，再审批执行预览；动作网关按阶段检查到位误差和抓持条件。偏离时暂停，返回完成阶段、实际偏差和新观测。夹爪开度是可测的抓持线索，不能单独确认物体还在手中。 [论文 §3–5](https://arxiv.org/html/2611.01112v1#S3)
3. **让失败能在当前场景恢复。** 持续会话维护哪些子目标已获证据支持、哪些假设被推翻，详细收据和历史图像按需读取。单局允许预览、失败后重抓和现场重写程序。13 轮是共享框架的开发迭代，历经轨迹预览、双臂动作、几何、历史检索、容差和感知模块的升级。作者报告第 4 轮到最后一轮在 42 任务上的成功率为 36.2% → 57.7%。 [论文 §2.1、§2.3、图 3](https://arxiv.org/html/2611.01112v1#S2)

## 对照结果与边界

### RoboDojo

| 同一论文表 4 | 五维等权成功率 | Score / 100 | 比较条件 |
| --- | ---: | ---: | --- |
| RoboProbe 参考框架 | 22.48% | 28.97 | GPT-6 Astra，medium |
| PyRUA-Lean | 50.35% | 55.26 | GPT-6 Astra，high |
| GO-3 Nano Preview | 56.42% | 61.90 | Agent + WAM |
| Auriga | 57.74% | 64.00 | GPT-6 Astra，high |

- **57.74% 是五类能力等权平均。** 论文协议是 42 项 × 3 个种子 × 50 局，共 6,300 局；直接合计是 3,476/6,300，约 **55.17%**。Auriga 在论文表 4 所列方法中总成绩最高。2026-12-09 的官方榜单已调整 Agent 分轨和规则，公开页面与榜单快照未核到 Auriga 的当前名次。 [论文 §6.1–6.2](https://arxiv.org/html/2611.01112v1#S6) · [项目分任务结果](https://auriga.stelledge.com/#results) · [RoboDojo 当前榜单](https://robodojo-benchmark.com/leaderboard?bench=sim)
- **22.48% → 57.74% 有 +35.26 个百分点，同时换了推理档位。** RoboProbe 原报告为 2,100 局。同为 high 的 PyRUA-Lean 差距是 +7.39 个百分点。两项消融各用 50 局。移除整套几何工具和相关输入，46/50 降为 30/50。移除预览，42/50 降为 36/50。论文所说「弥合 68.3%」来自单独的 210 局诊断，RoboProbe 22.5%、Auriga 59.2%、允许直接移动物体的特权动作 76.2%。 [论文表 2、4、6、8](https://arxiv.org/html/2611.01112v1) · [RoboProbe 原评测](https://arxiv.org/abs/2609.24170)
- **平均成绩掩盖了接触难题。** Auriga 的记忆维度成功率 92.99%，精密任务 38.50%，而 Agent + WAM 的 GO-3 为 76.00% 精密成功率。Auriga 的插充电器为 **31/150（20.7%）**，插钥匙为 0/150。与 [ScaleVLA](scalevla.md) 的真机插充电器试验没有匹配工况。12 项泛化任务中，Auriga 从标准布局 52.3% 降至随机布局 45.6%。 [论文表 4、图 9](https://arxiv.org/html/2611.01112v1#S6) · [项目分任务结果](https://auriga.stelledge.com/#results)
- **运行成本。** 作者统计的 6,299 局平均 47.5 次模型调用、18.8 分钟墙钟时间、563 万输入 token（85.4% 命中缓存，约 82 万未缓存）和 1.83 万输出 token。PyRUA-Lean 为 25.7 次、12.7 分钟。RoboDojo 在模型思考时暂停物理，墙钟时间需和原生动作步数分别看。 [论文表 11](https://arxiv.org/html/2611.01112v1#S6)

### RoboCasa365 Target50

| 结果 | 场景和试次 | 步数与反馈 |
| --- | --- | --- |
| 论文 **73.2%**（183/250） | 50 项目标厨房任务，每项 5 个种子 | 无原生步数上限。模型可读实时任务谓词和成功标志，模型响应上限 100 |
| 仓库 **71.8%**（1,794/2,500） | 技术报告条件扩大到每项 50 个种子，其中 98 局采用重跑结果 | 同类无步数上限、实时任务真值反馈条件 |
| 仓库开发测量 **62.0%**（按任务平均，原始 220/340） | 340 局目标厨房开发子集 | 官方单任务步数上限，屏蔽实时成功信号。仍用仿真深度生成的世界坐标和 SAM 掩码，并给模型公开任务成功条件 |

论文组合任务中，Auriga 为 62.5%（100/160），RPent 为 43.1%，PyRUA-Lean 为 39.4%。截图的 **+23.1 个百分点** 指相对 PyRUA-Lean 的组合任务差距，两套对照都把接触动作交给 RLDX-1。三组 Auriga 分数的样本、模型路由和观测等配置有差异，无法归因到单个改动。官方完整协议使用预训练厨房中的连续重置评测，仓库提供入口，未报告完整结果。 [论文表 5](https://arxiv.org/html/2611.01112v1#S6) · [仓库评测说明](https://github.com/lose4578/Auriga/blob/85909dd42b131be17ba7ea47ec3427040c1f3f26/docs/development/robocasa.md#result) · [RoboCasa 官方协议](https://robocasa.ai/leaderboard)

## 可复刻资源

核查 MIT 仓库 [main 提交 85909dd](https://github.com/lose4578/Auriga/commit/85909dd42b131be17ba7ea47ec3427040c1f3f26)。以下来自源码和配置核查，本次未启动仿真。

- **单局和批量。** 示例是 `python -m auriga.apps.gateway --benchmark --task general_pickup --seed 0 --layout-id 0`。入口读取配置并启动 Workbench，由会话工厂选择 Codex（默认）、Claude Code 或 OpenCode。RoboDojo 的 `robot_action` 预览得到计划 ID，执行分支把选中的动作交给 `Harness.execute`，再由另一 Python 进程里的 RoboDojo worker 推进 Isaac Sim。队列公开 50 局小面板、630 局开发面板及 RoboCasa 评测清单。 [运行入口](https://github.com/lose4578/Auriga/blob/85909dd42b131be17ba7ea47ec3427040c1f3f26/auriga/apps/gateway/cli.py) · [动作实现](https://github.com/lose4578/Auriga/blob/85909dd42b131be17ba7ea47ec3427040c1f3f26/auriga/runtime/actions/unified_actions.py#L278-L320) · [执行入口](https://github.com/lose4578/Auriga/blob/85909dd42b131be17ba7ea47ec3427040c1f3f26/auriga/runtime/harness.py#L512) · [评测清单](https://github.com/lose4578/Auriga/blob/85909dd42b131be17ba7ea47ec3427040c1f3f26/README.md#3-batch-evaluation)
- **CLI、工具插件、Skill。** 仓库可构建 Python wheel，注册 `auriga`、`auriga-queue`、`auriga-report`、`auriga-audit`。Codex 用 App Server 的动态工具，Claude Code 和 OpenCode 通过本机 MCP 接机器人工具。仓库的工具插件是 Auriga 内部扩展；核查的源码树中没有面向 Codex 或 Claude Code 安装的插件包或 `SKILL.md`。 [CLI 注册](https://github.com/lose4578/Auriga/blob/85909dd42b131be17ba7ea47ec3427040c1f3f26/pyproject.toml#L22-L26) · [代理后端](https://github.com/lose4578/Auriga/blob/85909dd42b131be17ba7ea47ec3427040c1f3f26/docs/development/agent-backends.md) · [工具扩展](https://github.com/lose4578/Auriga/blob/85909dd42b131be17ba7ea47ec3427040c1f3f26/docs/development/tool-plugins.md)
- **依赖和证据缺口。** RoboDojo 需 Linux x86_64、可运行 Isaac Sim 5.1 的 NVIDIA GPU、独立的 RoboDojo/IsaacLab 环境、场景资产、已认证模型服务和对应感知配置。代码默认模型为 GPT-6.1 Sol，报告用 GPT-6 Astra high。RoboCasa 技术报告的冻结 v1 包未发布，现仓库给出模型所见交互的兼容配置和一致性检查。公开的任务清单不是训练示范或所有逐局执行归档。审阅时公开后端是 RoboDojo、RoboCasa 和 RoboColiseum/GenieSim 仿真。未发现 Auriga 的真机结果或开箱即用的硬件后端。真机复现还需实体控制与安全停机接口、相机和接触标定、在物理时间中运行的反馈回路，以及同任务真机对照。 [RoboDojo 安装](https://github.com/lose4578/Auriga/blob/85909dd42b131be17ba7ea47ec3427040c1f3f26/docs/development/robodojo-setup.md) · [RoboCasa 复现](https://github.com/lose4578/Auriga/blob/85909dd42b131be17ba7ea47ec3427040c1f3f26/docs/development/robocasa.md) · [后端注册](https://github.com/lose4578/Auriga/blob/85909dd42b131be17ba7ea47ec3427040c1f3f26/auriga/robot/backends/factory.py)

## 案例视频

- [官方演示库](https://auriga.stelledge.com/demos.html) 可选任务、种子和布局，并可调整播放速度。
- [插充电器成功回放，seed 0 / layout 39](https://auriga.stelledge.com/assets/demos/group2/plug_in_charger/01_seed0_layout39_success.mp4?v=95aaaf21c165d41b)。直链 HEAD 核验为 HTTP 200、video/mp4。它是仿真回放，评测耗时看墙钟统计。
