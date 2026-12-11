# RoboCasa365

[概念索引](./index.md)

**RoboCasa365** 是面向通用机器人家庭操作的仿真框架和评测基准，提供 365 项日常任务、约 2,500 套厨房场景及训练示范。厨房移动操作常用 Omron 底盘搭载 Franka Panda 单臂。 [论文](https://arxiv.org/abs/2603.04356) · [官方文档](https://robocasa.ai/docs/build/html/introduction/overview.html)

**Target50** 是常用的 50 项评测任务，由 18 项原子任务和 32 项组合任务组成，组合任务按其模板是否在预训练示范中出现各分 16 项。评测报道要同时说明是否使用预训练厨房或目标厨房、试次和重置规则、任务步数上限，以及代理能否收到仿真状态或实时成功反馈。 [官方榜单](https://robocasa.ai/leaderboard) · [官方提交仓库](https://github.com/robocasa-benchmark/leaderboard)