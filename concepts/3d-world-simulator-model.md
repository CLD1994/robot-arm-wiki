# 3D World Simulator

[概念索引](./index.md)

3D World Simulator 是动作条件的机器人世界模型。它从起始观测和给定动作预测局部操作场景下一步如何变化。策略可以使用它渲染的图像和触觉作为输入，生成下一步动作。 [论文](https://arxiv.org/abs/2611.04492) · [项目页](https://jwang771.github.io/3dworldsimulator/)

模型先用混合粒子–体素自编码器把点云压成三维体素表示，再用动力学网络预测下一步体素。解码时，视觉粒子携带用于渲染的 3D 高斯参数，触觉粒子与场景几何放在同一坐标系。固定相机和腕部相机可从同一预测状态生成各自的 RGB-D 观测。 [架构与训练](https://jwang771.github.io/papers/3dws.pdf#page=3) · [实现](https://github.com/jwang771/3d-world-simulator/blob/main/models/world_model.py)

世界模型学习给定动作的后果，动作可以来自录制数据、人工交互或另一个策略。预测可以用来生成新的观测、比较策略和搜索动作序列，结果受训练数据和工作区覆盖范围约束。 [应用与评测](https://jwang771.github.io/papers/3dws.pdf#page=8)