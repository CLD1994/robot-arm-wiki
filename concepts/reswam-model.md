# ResWAM

[概念索引](./index.md)

**ResWAM**（Residual World-Action Model）是学习视觉特征变化的[世界动作模型](../glossary.md#模型与动作)。它在冻结的 [DINOv3](dinov3.md) 特征空间中，把动作块结束时的观测特征减去当前观测特征，作为视觉残差的训练目标。[RynnBrain 1.1](rynnbrain-1-1.md) 编码当前图像与指令，双分支 DiT 通过条件流匹配联合生成动作和视觉残差。动作交给控制器，残差作为内部预测。 [论文 §4–5](https://arxiv.org/html/2611.19559v1#S5)

视觉残差对应一个时间窗的首尾特征差。它随相机、照明、机器人和物体的观测变化而变。引用此方法时需交代特征编码器、预测视角、时间窗口、动作执行步数和两路是否共同推理。 [官方代码](https://github.com/OPTML-Group/ResWAM)