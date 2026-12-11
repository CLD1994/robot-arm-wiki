# WiLoR

[概念索引](./index.md)

**WiLoR** 是 CVPR 2025 发表的单目 RGB 多人手检测与三维重建方法。快速检测器在整张图中找手框、判断左右手。重建器根据每只手的裁剪图预测 [MANO](mano.md) 姿态与形状，并将粗网格投回多尺度图像特征，细化外观与指节。结果包括三维关节点、网格和用于投影的相机量。 [论文](https://arxiv.org/html/2409.12259) · [项目页](https://rolpotamias.github.io/WiLoR/)

WiLoR 对视频逐帧推理。左右手类别只表示手性，跨帧身份与遮挡补全由下游处理。相机平移由手框、预测尺度和焦距先验恢复，精确的度量深度、工位坐标、物体位姿和机器人动作需要额外的观测及处理。 [固定版本的示例](https://github.com/rolpotamias/WiLoR/blob/fcb911312a38fa8badd30d9656a167485d61b8f9/demo.py)