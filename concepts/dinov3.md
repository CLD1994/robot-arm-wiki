# DINOv3

[概念索引](./index.md)

**DINOv3** 是 Meta 的自监督视觉模型系列，可把图像转成带空间位置的视觉特征。ViT-B/16 版能为图像 patch 提供稠密特征，可用于比较同一画面位置的视觉表征，也能作下游任务的冻结编码器。 [论文](https://arxiv.org/abs/2508.10104) · [Meta 官方仓库](https://github.com/facebookresearch/dinov3)

在 ResWAM 中，冻结版 ViT-B/16 提供用于计算首尾帧差值的视觉特征空间。图像中的机械臂、物体、相机移动和照明都可能改变这些特征。 [DINOv3 模型卡](https://huggingface.co/facebook/dinov3-vitb16-pretrain-lvd1689m) · [ResWAM 论文 §4](https://arxiv.org/html/2611.19559v1#S4)