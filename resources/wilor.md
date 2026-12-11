# WiLoR 人手三维重建

[Wiki 首页](../index.md) · [WiLoR 概念](../concepts/wilor-model.md) · [讨论记录](../discussions/wilor.md)

核验日期 2026-12-09。代码核对官方仓库提交 `fcb9113`。实验数字来自 CVPR 2025 论文。实际运行覆盖作者在线 Demo 的单张公开样图。 [论文](https://openaccess.thecvf.com/content/CVPR2025/papers/Potamias_WiLoR_End-to-end_3D_Hand_Localization_and_Reconstruction_in-the-wild_CVPR_2025_paper.pdf) · [固定源码](https://github.com/rolpotamias/WiLoR/tree/fcb911312a38fa8badd30d9656a167485d61b8f9)

## 输入、输出和贡献

输入是单张普通 RGB 图像。它先检测整图中的手，判断左右手，再为每只手估计 21 个三维关键点、778 顶点的人手网格及其投影相机量。视频是逐帧应用，可处理同一画面内的多只手。模型不维持跨帧身份，也没有运动补全。 [论文 §4–5](https://arxiv.org/html/2409.12259#S4) · [MANO 封装](https://github.com/rolpotamias/WiLoR/blob/fcb911312a38fa8badd30d9656a167485d61b8f9/wilor/models/mano_wrapper.py) · [公开演示](https://rolpotamias.github.io/WiLoR/)

- **检测贡献。** WHIM 从 1,400 多段 YouTube 视频构建超过 200 万张图像的自动标注，覆盖手很小、模糊、遮挡、与物体交互及第一、第三视角。采用姿态模型与多种检测器融合，再优化手部标注。在论文 RTX 4090 测试中，M / S 检测器分别为 138 / 175 FPS。M 在 COCO-WholeBody 的手框 mAP 为 25.97，ContactHands 为 16.67。mAP 对多个 IoU 阈值综合统计。以上速度测检测，不包含三维重建、渲染或相机采集。 [论文表 1–2](https://arxiv.org/html/2409.12259#S5.SS1)
- **重建贡献。** ViT 将图像和姿态、形状、相机 token 一起编码，先拟合 [MANO](../concepts/mano.md)。RefineNet 将粗网格投影到多尺度特征图，在预测的顶点位置取特征，再修正手指、手形和相机参数。FreiHAND 对齐后平均关节误差为 5.5 mm，HaMeR 为 6.0 mm，去掉细化模块为 6.1 mm。HO3Dv2 对应为 7.5 mm 和 7.7 mm。这些误差经过 Procrustes 对齐，吸收整体平移、旋转及尺度偏差，主要反映手形与关节结构。 [论文表 3–5](https://arxiv.org/html/2409.12259#S5.SS2) · [RefineNet 源码](https://github.com/rolpotamias/WiLoR/blob/fcb911312a38fa8badd30d9656a167485d61b8f9/wilor/models/heads/refinement_net.py#L148-L202)

作者的 HO3D 逐帧评测报告了较低抖动。补充材料也展示了拥挤画面中漏掉小手、极端指姿重建失败，以及相机空间结果用于世界空间时的偏差。 [论文表 6](https://arxiv.org/html/2409.12259#S5.SS3) · [附录限制](https://arxiv.org/html/2409.12259#S9)

## 官方 CLI 实际运行什么

1. `demo.py` 加载 `detector.pt` 和 `wilor_final.ckpt`。重建加载器使用发布的 `model_config.yaml`，将 MANO 路径指向本地 `mano_data/`，并从配置移除训练用的骨干初始化权重路径。CLI 对每张图运行 Ultralytics YOLO，默认检测置信度 0.3。 [入口](https://github.com/rolpotamias/WiLoR/blob/fcb911312a38fa8badd30d9656a167485d61b8f9/demo.py#L17-L66) · [加载器](https://github.com/rolpotamias/WiLoR/blob/fcb911312a38fa8badd30d9656a167485d61b8f9/wilor/models/__init__.py#L6-L36)
2. 按手框扩边裁剪，左手输入镜像成右手。模型将裁剪图送进 ViT 和 MANO 细化，得到关节、网格和相机量。CLI 再镜像回左手，换算全图相机平移，用于显示。公式中深度估计为 `2f/(框尺寸 × 预测尺度)`，演示从配置的焦距常数和图像尺寸算 `f`，没有读取现场相机标定和真实深度。 [裁剪](https://github.com/rolpotamias/WiLoR/blob/fcb911312a38fa8badd30d9656a167485d61b8f9/wilor/datasets/vitdet_dataset.py#L33-L100) · [模型输出](https://github.com/rolpotamias/WiLoR/blob/fcb911312a38fa8badd30d9656a167485d61b8f9/wilor/models/wilor.py#L97-L161) · [平移与重投影](https://github.com/rolpotamias/WiLoR/blob/fcb911312a38fa8badd30d9656a167485d61b8f9/demo.py#L74-L145)
3. 默认落盘是叠加图，`--save_mesh` 另存每只手的 OBJ。取原始数值用模型输出 `pred_keypoints_3d`、`pred_vertices`、`pred_mano_params` 和相机量。脚本不落盘结构化关键点、时间戳或跨帧 ID。`--fast` 使用 FP16、编译 ViT 并跳过 5 个 Transformer 块。README 报告最高 1.6 倍加速，消费显卡上的单手和双手吞吐需单独测试。 [Demo](https://github.com/rolpotamias/WiLoR/blob/fcb911312a38fa8badd30d9656a167485d61b8f9/demo.py) · [跳块实现](https://github.com/rolpotamias/WiLoR/blob/fcb911312a38fa8badd30d9656a167485d61b8f9/wilor/models/backbones/vit.py#L352-L369)

## 可复刻资源

| 目标 | 已核到的入口和缺口 |
| --- | --- |
| 在线体验 | 作者提供 [Gradio Space](https://huggingface.co/spaces/rolpotamias/WiLoR) 与 [Colab](https://colab.research.google.com/drive/1bNnYFECmJbbvCNZAKtQcxJGxf0DZppsB?usp=sharing)。实测 Space 提交 `99fe3d7` 的 `/render_reconstruction`，使用其内置公开样图 `test6.jpg`、阈值 0.3。成功返回 WebP 叠加图及文本报告 9 只手，输出图 URL 实际返回 200 和 `image/webp`。没有人工逐手核对，也没有测试连续帧。 |
| 本地推理 | 官方历史配置 Python 3.10、PyTorch 2.0.0、CUDA 11.7。公开 [权重目录](https://huggingface.co/spaces/rolpotamias/WiLoR/tree/99fe3d7acff8104ecca1055df7467709506c2fa6/pretrained_models) 中检测约 53.6 MB、重建约 2.56 GB，均为磁盘体积。另需从 [MANO 网站](https://mano.is.tue.mpg.de/) 注册取得 `MANO_RIGHT.pkl`，放在 `mano_data/`。从仓库根运行 `python demo.py --img_folder demo_img --out_folder demo_out --save_mesh`，也可运行 `python gradio_demo.py`。未测本地显存、端到端 FPS 或指定显卡。 [官方安装](https://github.com/rolpotamias/WiLoR/blob/fcb911312a38fa8badd30d9656a167485d61b8f9/README.md#L34-L79) |
| 嵌入 Python | README 链接的第三方 [WiLoR-mini](https://github.com/warmshao/WiLoR-mini) 提供 `pipe.predict(image)`。它是便于接入的封装，作者将其列为简化 Demo。官方仓库提供脚本 CLI 与在线 Gradio API，未在该提交发现机器人控制入口、代理插件或 Skill。 |
| 重训与评测 | [WHIM](https://huggingface.co/datasets/rolpotamias/WHIM/tree/main) 提供标注与仓库内视频清单，核到 1,431 条训练、26 条测试视频 ID。视频帧需从原始视频抽取。当前 [下载脚本](https://github.com/rolpotamias/WiLoR/blob/fcb911312a38fa8badd30d9656a167485d61b8f9/download_videos.py#L7-L56) 实际依赖 `--root` 和已解包标注路径。HF 训练分卷为 `.z01` 至 `.z03` 与 `.zip`，文档里的 `train_split.zip*` 通配不能匹配前三卷。重建另用了 14 个数据集，论文附录合计约 420 万张图。仓库保留部分训练逻辑、配置及数据准备说明，未找到一键训练与论文评测脚本，未验证原始视频可完整取回。 [数据说明](https://github.com/rolpotamias/WiLoR/blob/fcb911312a38fa8badd30d9656a167485d61b8f9/whim/Dataset_instructions.md) · [重建训练数据](https://arxiv.org/html/2409.12259#S10) |

公开 WiLoR 模型的标注许可为 CC BY-NC-ND 4.0。MANO 文件有独立非商用许可，Ultralytics 依其许可。公开下载、商业部署和再分发是不同的权限。 [WiLoR 许可说明](https://github.com/rolpotamias/WiLoR/blob/fcb911312a38fa8badd30d9656a167485d61b8f9/README.md#L81-L87) · [MANO 许可](https://mano.is.tue.mpg.de/license.html)

可看 [作者项目页](https://rolpotamias.github.io/WiLoR/) 和 [手部重建演示 MP4](https://rolpotamias.github.io/WiLoR/static/images/video_0.mp4)。抽查后一链接的响应为 `200 video/mp4`。视频用于观察重建效果，未作为计时证据。

## 机器人采用与适用边界

- **[OneHand](../cases/onehand.md)** 将 WiLoR 的人手重建接到实时双臂遥操作。通过 RGB-D 深度融合确定桌面坐标中的捏合点，再计算 Piper-X 的夹爪目标与关节角。案例记录了端侧量化、吞吐与延迟。
- **DexImit（RSS 2026）** 用 WiLoR 推断手网格，公开代码使用 WiLoR-mini。之后借助手部点云对齐平移和深度尺度，估计物体 6D 位姿，并把轨迹转到共同世界坐标。再拆分双臂子任务、合成满足条件的抓取、规划双臂轨迹和扩增训练示范。这条公开链路显示 WiLoR 是示范感知的组件。 [论文 §III-A](https://arxiv.org/html/2602.10105#S3.SS1) · [开源实现 README](https://github.com/mujc2021/DexImit-Open)
- **WinDEX 预印本 v1** 用五种物体、两种机器人手，比较不同人手运动参考。手型内训练配置相同，每种物体每手型每方法各 10 次评测，仿真抓取、抬升 10 cm、放置平均成功率为 WinDEX 61%、HaWoR 17%、WiLoR 8%。该数字衡量这套下游训练和测试设置。 [论文 Fig. 12 与 §VII-D](https://arxiv.org/html/2611.21143v1#S7.SS4)

对 [ScaleVLA 真机双臂插接](../cases/scalevla.md#机械臂实际做了什么) 这类任务，WiLoR 可用于从视频找人手、估计捏合与交接时机、给出接触候选。若要生成真机示范，还需有尺度的腕部与物体轨迹、手和工具或夹爪的对应关系、机器人逆解与碰撞检查。插入阶段要单独测插头相对插孔的平移、朝向和末端接触效果。WiLoR 的论文没有提供这条任务的验证。
