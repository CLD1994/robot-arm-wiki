---
title: Agentic Data Curation
published: 2026-12-03
verified: 2026-12-09
platform: 双臂 i2rt YAM 与多套仿真基准
evidence: 仿真留出场景与受控真机零样本迁移
---

# Agentic Data Curation · 插盘、放胶带与双臂多任务

[返回索引](../index.md) · [ScaleVLA 讨论与调研方向](../discussions/scalevla.md) · [示范与训练术语](../glossary.md#示范与训练)

> **重点总结** · 当真机示范难采时，可以把一部分成本转移到仿真里，反复生成更容易学的示范、重训并评测策略。要判断这条路值不值，关键是把数字孪生、代理和 GPU 迭代开销一起算进去。

[Agentic Data Curation](../concepts/agentic-data-curation-method.md) 是 UC Berkeley 与 NVIDIA 提出的机器人训练方法。编码代理根据策略怎么失败，修改仿真教师程序和示范，再训练与评测策略。这个案例跟踪它如何改善双臂操作，以及仿真里学到的策略如何部署到真机。arXiv v1 于 2026 年 12 月 3 日提交，v2 于 12 月 7 日修订。 [版本历史](https://arxiv.org/abs/2612.06252) · [项目页](https://xinyuezhu.com/agentic-data-curation/)

## 机械臂实际做了什么

- **插盘** · 双臂 i2rt YAM 工位的右臂从盒子上抓取软木圆盘，调整姿态并竖插进沥水架。仿真训练中的左腕相机被停在架旁，给插入阶段提供侧视角。
- **放胶带并关抽屉** · 右臂抓起胶带卷，将其平放进上层抽屉，再推关抽屉。最终教师程序的多数示范用一次连续推动完成关抽屉。真机唯一失败发生在胶带比仿真中滑入夹爪更深时。
- 团队先用 [RoboSimStudio](../concepts/robosimstudio.md) 将真机工位重建成数字孪生，训练时随机化外观、光照、物体位姿和几何。两项真机任务分别执行一个 [ACT](../concepts/act.md) 策略。ACT 通过模仿示范预测连续动作，这两个策略只用仿真数据训练。 [双臂工位与任务包](https://github.com/XinyueZhuXY/agentic-data-curation/tree/main/benchmarks/robosimstudio/twin_tasks) · [论文真机实验](https://arxiv.org/html/2612.06252v2#S4.T4) · [最终训练配置](https://arxiv.org/html/2612.06252v2#A3)
- **[RoboTwin 2.0](../concepts/robotwin-2.md) 仿真** · 这是一个双臂操作仿真基准。团队完整微调了 Physical Intelligence 的 [π₀.₅](../concepts/pi05.md) 视觉语言动作模型，用同一个策略执行按铃、扳开关、把罐放进锅、双臂拾取两瓶和给积木按大小排序。 [论文表 3](https://arxiv.org/html/2612.06252v2#S3.T3)

## 代理在训练环节做什么

> **重点总结** · 训练后的失败，决定下一批示范该怎么采。代理先定位学生在哪一步学偏，再改教师或采集方式，并用同一批开发场景检验改动。

有特权的教师代码可以读到精确物体位姿等仿真状态，再运行程序生成示范。学生策略从自己能收到的相机图像或状态观测学动作。教师可以靠学生看不见的信息判断何时开始下一步，也可以用几种差异很大的抓法完成同一动作。两种情况都可能让示范难以模仿。

人先搭好基准、工具、预算和评测。论文由单独的代理编写初始教师程序。每次改进运行使用一个以 Claude Opus 5.5 为模型的 Claude Code 会话，从初版教师、示范、学生策略和 100 个开发场景的失败分析开始。策略架构、观测、优化器、批大小和数据增强等设置固定。代理可改教师程序、示范的采集与混合、训练步数、随机种子、检查点和每次从动作块执行几步。 [论文方法](https://arxiv.org/html/2612.06252v2#S3) · [附录 B 的改进流程](https://arxiv.org/html/2612.06252v2#A2) · [Coffee 任务提示词](https://github.com/XinyueZhuXY/agentic-data-curation/blob/main/agent/prompt/generated/mimicgen_coffee_act.md)

1. **定位失败。** 代理在开发场景查看执行录像、相机可见性报告和按子任务对齐的轨迹。后者用教师程序的节点作为参考，定位学生在哪个阶段偏离示范，例如抓取、对齐或插入。代理可自行编写分析脚本，并用开源的五份修复卡形成假设。 [失败分析方法](https://arxiv.org/html/2612.06252v2#S3.SS3) · [修复卡](https://github.com/XinyueZhuXY/agentic-data-curation/tree/main/agent/repair_cards)
2. **提交实验。** 代理保存新的教师程序版本，通过 `tools/fx` 检查程序、采集或筛选示范、训练 ACT 等学生策略，再在同一批开发场景上比较检查点。`agent/controller/` 调度 GPU 作业并记账。驱动脚本在作业结束、新检查点评测返回或定时到达时，用 `claude -p --resume` 唤醒同一会话。代理用 `STATE` 文件表示等待（`WAIT`）或结束（`DONE`）。 [命令、预算与调度](https://github.com/XinyueZhuXY/agentic-data-curation/blob/main/agent/README.md) · [实际会话驱动脚本](https://github.com/XinyueZhuXY/agentic-data-curation/blob/main/agent/driver/drive.sh)
3. **提交留出评测。** 单任务最多 3 次，多任务最多 5 次。公开版的 `fx submit` 返回总成功率、按任务计数及按回合编号的成败。留出场景的种子、轨迹和录像留在评测端。 [论文附录 B](https://arxiv.org/html/2612.06252v2#A2) · [公开版 `fx` 的提交接口](https://github.com/XinyueZhuXY/agentic-data-curation/blob/main/agent/tools/fx)

**MimicGen Coffee 的具体改动。** 代理将两套抓取腕角统一成一条连续规则，删掉相机画面中无变化的停顿，改为绕铰链弧线关盖，并用带动作噪声的采集生成纠偏示范。最终使用 992 条示范、50,000 步检查点，每次执行动作块前 2 步（官方默认 20）。同为 ACT，初版教师示范训练的策略在 200 个留出场景中成功率为 42.5%，最终配方为 98.5%。该结果对应整组改动。 [作者代码变更记录](https://github.com/XinyueZhuXY/agentic-data-curation/blob/main/privileged_code/mimicgen_coffee_act/CHANGES.md) · [论文表 2](https://arxiv.org/html/2612.06252v2#S3.T2)

## 结果与口径

| 评测 | 成功率 | 统计条件 |
| --- | --- | --- |
| 9 个有公开基线的仿真单任务 | **39.7% → 98.4%** | 从 v2 表 2 逐行对相同 9 个任务求均值。每任务 200 个留出场景。 |
| 全部 11 个仿真单任务 | **31.3% → 98.0%** | 改进前后教师示范训练的学生策略。教师代码平均 99.1%，每任务评了 500 个留出场景。 |
| RoboTwin 2.0，π₀.₅ | **47.6% → 82.8% → 96.8%** | 官方数据、初版教师数据、改进后数据。5 个双臂任务各 50 场，分别为 119、207 和 242 次成功。 |
| 真机 i2rt YAM，两个 ACT 策略 | **插盘 20/20，胶带入抽屉 19/20** | 仿真训练后零样本迁移，无真机示范或微调。正式真机结果只公布了最终策略。 |

截图的 34.5% 来自 v1，其中两个没有公开基线的数字孪生任务用了初版教师数据的结果。v2 将公开基线限定在有该数据的 9 个任务，仍以 98.0% 报告全部 11 个任务的最终均值。上表另外按相同 9 个任务重算了 98.4%。 [v1 表 2](https://arxiv.org/html/2612.06252v1#S3.T2) · [v2 表 2](https://arxiv.org/html/2612.06252v2#S3.T2) · [真机表 4](https://arxiv.org/html/2612.06252v2#S4.T4)

## 成本与证据边界

> **重点总结** · 它把「找出机器人为什么失败、下一批示范该怎么改」做成了可以自动运行、用重训结果检验的实验。省下多少人工，要和接入仿真、维护工具以及反复训练的成本一起算。

- **相对已有方法的贡献。** MimicGen 已能自动扩充机器人示范，Eureka 已用编码模型和仿真反馈迭代奖励函数，GaP 已能按执行反馈修订机器人程序。本文把学生策略的失败用于修改上游教师程序和示范，再训练学生并检查结果。人仍需提供已接入的仿真环境、可调用的工具、诊断框架和任务成功判据。 [MimicGen](https://proceedings.mlr.press/v229/mandlekar23a.html) · [Eureka](https://eureka-research.github.io/) · [GaP](https://graph-robots.github.io/gap/) · [论文相关工作](https://arxiv.org/html/2612.06252v2#S6)
- **具体的等量示范对照。** 插盘右腕视角被盘子遮住。最终教师工作流新增 `side_view` 节点，让左腕相机在右臂插盘前移到架旁。在一次前后各用 1,000 条示范的改进中，作者报告仿真留出成功率从 89.5% 升到 95.0%（每轮 200 场）。这是固定示范数量的迭代结果。最终配方相对初版还有等待时长、检查点和动作块配置等变化。 [等量对照](https://arxiv.org/html/2612.06252v2#S5.SS2) · [侧视节点源码](https://github.com/XinyueZhuXY/agentic-data-curation/blob/main/privileged_code/robosimstudio_insert_plate_act/final/workflow/scripts/place/side_view.py) · [该任务变更清单](https://github.com/XinyueZhuXY/agentic-data-curation/blob/main/privileged_code/robosimstudio_insert_plate_act/CHANGES.md)
- **代理本身的增量。** 11 个单任务 31.3% 到 98.0% 衡量的是整套改进。论文主对照比较公开基线、初版教师数据和最终方案，缺少同预算下的熟练工程师使用通用 AI、或固定规则自动搜索的对照。因而还无法估计采用这套代理额外带来的成功率、人力或总成本变化。 [实验对照](https://arxiv.org/html/2612.06252v2#S4.SS1) · [结果表 2](https://arxiv.org/html/2612.06252v2#S3.T2)
- RoboTwin π₀.₅ 默认训练 40,000 步，官方数据共 250 条示范，最终配方用了 950 条合成示范。代理针对较弱任务增配数据。实验说明可以改善示范与训练的组合，无法从总增益里单独算出示范质量、数量和自动搜索各自的贡献。 [最终配方](https://arxiv.org/html/2612.06252v2#A3)
- 11 个单任务改进过程记账为 173 次训练、47,358 条累计仿真示范，代理 API 按标价合计 661.75 美元。API 费用涵盖代理调用。作者另称多数运行时间用于等待采集和训练，未在表内估算 GPU 与建模成本。 [资源表 9](https://arxiv.org/html/2612.06252v2#A4)
- 论文采用既定场景分布。留出场景结果反映该分布内新场景的表现，真机证据来自两个同一工位的任务。新物体、新布局和跨工位表现仍待验证。 [论文局限](https://arxiv.org/html/2612.06252v2#S7)

## 可复刻资源

- **Agent 插件和 Skill。** 核对官方仓库主分支文件树及打包配置，未发现 Claude Code 或 Codex 的插件清单、`SKILL.md` 或独立的包级终端命令。项目提供仓库级 `AGENTS.md`，Claude Code 的根目录 `CLAUDE.md` 引用它。运行时的任务提示词、修复卡、诊断工具和会话驱动代码也可直接查看。 [仓库指南](https://github.com/XinyueZhuXY/agentic-data-curation/blob/main/AGENTS.md) · [Claude Code 入口](https://github.com/XinyueZhuXY/agentic-data-curation/blob/main/CLAUDE.md) · [代理框架](https://github.com/XinyueZhuXY/agentic-data-curation/blob/main/agent/README.md)
- **命令行入口。** `bash try.sh` 评估发布的 MimicGen Coffee 策略。`bash examples/mimicgen_coffee/run.sh --dry-run` 打印计划。`--agent stub` 跑一轮固定流程，省去模型调用，但仍会实际采集、训练和评测。去掉这些参数后进入完整闭环，脚本调用 `scripts/improve.py`，正式运行需要 Linux、NVIDIA GPU 和已配置的 Claude Code CLI。其他编码代理可读取仓库指南并调用脚本。公开启动器的自动代理模式是 `claude`，默认模型为 `claude-opus-5-5`。 [Coffee 示例](https://github.com/XinyueZhuXY/agentic-data-curation/tree/main/examples/mimicgen_coffee) · [启动器源码](https://github.com/XinyueZhuXY/agentic-data-curation/blob/main/scripts/improve.py) · [已训练策略试跑脚本](https://github.com/XinyueZhuXY/agentic-data-curation/blob/main/try.sh)
- **环境和任务适配。** 官方代码提供教师程序、仿真适配、训练和评测。新任务接入需要教师程序、基准适配、策略配方、任务提示和诊断配置。RoboTwin π₀.₅ 官方复跑说明为评测单卡至少 48 GB，完整微调 4 张 80 GB 卡。 [环境要求](https://github.com/XinyueZhuXY/agentic-data-curation/blob/main/docs/install.md) · [接入新任务](https://github.com/XinyueZhuXY/agentic-data-curation/blob/main/agent/README.md#adapting-to-a-new-task)
- [策略权重](https://huggingface.co/xinyue-zhu/agentic-data-curation)与[初版和最终示范](https://huggingface.co/datasets/xinyue-zhu/agentic-data-curation-demos)已列出。插盘和抽屉任务上传了状态、动作等轨迹，示范的相机图像需用数字孪生重渲染。 [发布清单](https://github.com/XinyueZhuXY/agentic-data-curation/blob/main/scripts/release/README.md)
- 作者复跑发布的 RoboTwin π₀.₅ 最终权重报 245/250，复跑文档将两项数字孪生的检查点标为尚未用该脚本复评。当前 Wiki 核对了公开资源，训练和真机试验仍采用作者报告。 [作者复跑表](https://github.com/XinyueZhuXY/agentic-data-curation/blob/main/docs/reproduction.md)

## 案例视频

[项目视频播放器](https://xinyuezhu.com/agentic-data-curation/) · [官方概览 MP4](https://xinyuezhu.com/agentic-data-curation/assets/media/video/agentic_data_curation.mp4?v=1208a)。直链于 2026 年 12 月 9 日返回 HTTP 200、video/mp4。
