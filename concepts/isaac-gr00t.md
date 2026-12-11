# Isaac GR00T

[概念索引](./index.md)

**Isaac GR00T** 是 NVIDIA 的机器人基础模型项目。其代码库发布视觉语言动作模型，以及支持推理、微调、数据处理和评测的工具。引用时应标明使用的模型版本，以及具体用到了模型权重、动作头实现还是训练工具。 [NVIDIA 官方仓库](https://github.com/NVIDIA/Isaac-GR00T)

**GR00T N1.7** 将视觉语言骨干和用流匹配生成连续动作的动作头结合起来。该动作头根据视觉语言特征与机器人状态生成一段控制指令，源码中的类名为 Gr00tN1d7ActionHead。这个实现可以独立构建，再配合其他骨干与该任务的机器人示范训练。 [N1.7 架构说明](https://nvidia.github.io/TensorRT-Edge-LLM/developer_guide/models/gr00t_n1d7.html) · [ScaleVLA 所用版本的动作头源码](https://github.com/NVIDIA/Isaac-GR00T/blob/944fe70/gr00t/model/gr00t_n1d7/gr00t_n1d7.py)

**GR00T 2 / 2 Turbo** 是联合预测未来视频和机器人动作的世界动作模型，训练混合人类视频、示范设备数据和机器人遥操作。Turbo 缩小联合 Transformer 并提高视频压缩比例，以支持端侧机器人全身执行。项目与 [NVIDIA Cosmos](nvidia-cosmos.md) 世界基础模型有关联，复刻时应核对具体策略权重版本。 [GR00T 2 项目与白皮书](https://research.nvidia.com/labs/gear/gr00t-2/)
