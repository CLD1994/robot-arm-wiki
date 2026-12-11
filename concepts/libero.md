# LIBERO 与 LIBERO-PRO

[概念索引](./index.md)

**LIBERO** 是研究机器人如何在多个任务之间迁移知识的仿真操作基准。常见子集包括 Spatial、Object、Goal 和 Long。Goal 用不同任务目标组织操作，Long 在代码里也叫 LIBERO-10，包含长流程任务。引用结果时需标明子集与示范数量。 [原始论文](https://arxiv.org/abs/2306.03310) · [子集与评测说明](https://huggingface.co/docs/lerobot/libero)

**LIBERO-PRO** 在 LIBERO 任务上加入物体、初始状态、任务指令和环境扰动，用来检验策略在条件变化下的稳健性。引用时注明所用扰动和训练条件。 [LIBERO-PRO 论文](https://arxiv.org/abs/2510.03827) · [官方代码](https://github.com/Zxy-MLlab/LIBERO-PRO)