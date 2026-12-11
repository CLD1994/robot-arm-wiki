# RynnBrain 1.1

[概念索引](./index.md)

**RynnBrain 1.1** 是阿里达摩院发布的具身视觉语言模型系列。1.1 支持交互接触点定位，2B 和 9B 版本还可从视觉与语言输入做三维定位。另有面向低层机器人动作输出的 RynnBrain-VLA 变体。 [原论文](https://arxiv.org/abs/2607.17977) · [模型卡](https://huggingface.co/Alibaba-DAMO-Academy/RynnBrain1.1-2B)

ResWAM 使用 2B VLM 的视觉层与前 16 个文本层，编码相机画面和指令，再由各自训练的双分支 DiT 产生控制动作和视觉残差。 [公开骨干实现](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/reswam/models/rynnbrain_encoder.py)