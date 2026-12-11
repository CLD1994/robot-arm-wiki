# ACT

[概念索引](./index.md)

**ACT** 全称 Action Chunking with Transformers，是最初在低成本双臂系统 ALOHA 上提出的模仿学习算法。它根据相机图像和机器人状态，一次预测接下来一段控制指令，让策略通过示范学连续动作。 [原始论文](https://arxiv.org/abs/2304.13705) · [ALOHA 项目页](https://tonyzhaozh.github.io/aloha/)

ACT 指训练和执行策略的方法。具体策略用什么示范训练、在什么机器人上执行，以及每次执行动作块中的多少步，由实验设置确定。 [开源实现](https://github.com/tonyzhaozh/act)