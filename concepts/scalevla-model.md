# ScaleVLA

[概念索引](./index.md)

**ScaleVLA** 是清华、北大、上海交大与银河通用提出的视觉语言动作模型。它接收相机画面、语言指令与机器人的当前状态，生成一段可连续执行的控制指令。 [论文](https://arxiv.org/abs/2611.21607) · [作者项目页](https://galaxygeneralrobotics.github.io/scalevla/)

它冻结 [DeepSeek-V4.1-Flash-1017](deepseek-v4-1-flash-1017.md)，从编码器读出相机画面和文字指令的内部特征。动作侧复用 [Isaac GR00T N1.7](isaac-gr00t.md) 的动作头实现，从随机初始化开始用机器人示范训练，学习如何将这些特征和机器人状态变成一段动作。 [论文方法](https://arxiv.org/html/2611.21607v1#S3) · [动作头源码](https://github.com/GalaxyGeneralRobotics/ScaleVLA/blob/main/scalevla/model/head.py)

研究的主要问题是，动作训练条件相近时，更强的视觉语言骨干能否用更少的示范学会任务，并提升面对布局变化和精密操作时的表现。论文中的不同任务和机器人依赖对应训练出的策略。 [实验设置](https://arxiv.org/html/2611.21607v1#S4.SS1)