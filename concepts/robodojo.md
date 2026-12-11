# RoboDojo

[概念索引](./index.md)

**RoboDojo** 是评估通用机器人操作策略的仿真与真机基准，提供任务定义、场景和评测协议。其仿真端基于 Isaac Sim，并可通过 XPolicyLab 接入机器人策略。 [论文](https://arxiv.org/abs/2607.04434) · [官方仓库](https://github.com/RoboDojo-Benchmark/RoboDojo)

其中的 Plug In Charger 是一项将充电器插入插排的仿真任务。看到论文说采用该任务时，应分清它引用的是任务定义、演示数据，还是在官方基准上完成了评测。 [插充电器任务实现](https://github.com/RoboDojo-Benchmark/RoboDojo/blob/main/task/RoboDojo/tasks/plug_in_charger.py)