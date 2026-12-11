# Agentic Data Curation

[概念索引](./index.md)

**Agentic Data Curation** 是 UC Berkeley 与 NVIDIA 提出的一套训练方法。编码代理根据机器人策略失败的方式，修改示范的生成或采集过程，再训练和评测策略，并据此决定下一轮改什么。 [论文](https://arxiv.org/abs/2612.06252) · [作者项目页](https://xinyuezhu.com/agentic-data-curation/)

编码代理在训练环节安排实验。教师程序借助仿真器提供的精确物体位姿等信息完成任务并生成示范。学生策略从示范学习，执行时依据自己能够收到的相机图像或状态观测产生动作。一个能顺利完成任务的教师，也可能留下学生无法从观测中判断的停顿、互相矛盾的动作选择或缺少纠错机会的轨迹。 [教师与学生的差距](https://arxiv.org/html/2612.06252v2#S2)

论文固定各项实验所用的策略架构和训练算法。代理可以调整教师代码、示范量与扰动、训练步数和执行配置。这套方法可以用于多种学生策略，例如 [ACT](act.md) 和 [π₀.₅](pi05.md)。 [论文方法](https://arxiv.org/html/2612.06252v2#S3) · [官方实现](https://github.com/XinyueZhuXY/agentic-data-curation)