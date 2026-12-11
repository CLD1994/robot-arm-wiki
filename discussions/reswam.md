# ResWAM 的讨论

[Wiki 首页](../index.md) · [ResWAM 案例](../cases/reswam.md)

## 从截图论断到可比较的证据

用户提供 ResWAM 的介绍并请求调研。本轮沿此前关心的技术贡献、硬件成本和复现深度，核对了三个说法，即预测变化是否更有效、93.8% 在什么训练和评测口径下得到、不到 100 ms 测了哪一段。

> ResWAM 最值得记住的是，它改变了策略需要预测什么。稳定背景可从当前观测继承，训练把更多监督留给会动的机械臂和物体。价值要看同一架构下任务成功率能涨多少，以及完整闭环能省下多少时间。

这是本轮调研判断。RoboTwin 同一设计系列中，预测完整未来特征的 90.9% 提升到 DINOv3 残差的 93.8%，给出了较直接的证据。它与 [3D World Simulator](3d-world-simulator.md) 的用途不同，前者选择当前动作块，后者提供可沿外部动作滚动预测的观测和状态。RoboTwin 的混域训练和 48 GB RTX A6000 上纯模型计时，也分别限定了数据量和硬件判断。 [结果与口径](../cases/reswam.md#哪部分增益有直接对照)

## 追问 23 亿参数至少需要多少显存

用户关注的是部署时的最低显存门槛。公开脚本的默认精度折算约 **5.43 GiB 权重驻留**。**12 GB** 是单路策略服务的规划起点，尚无作者发布的运行峰值或最低卡型实测。把策略单独放上 GPU 时，和将仿真渲染也放在同一张卡时，应分别预算。待实测的是加载阶段和一帧、多帧推理的峰值，以及 8 GB 卡在给定相机数和输入尺寸下能否持续运行。 [显存测算](../cases/reswam.md#推理部署显存)

## 下次从哪里接

- 控制相同示范量、相机、骨干与动作执行长度，比较仅动作、完整未来、视觉残差三组。再比较视觉分支执行时保留和跳过，验证改进来自训练目标还是来自测试时的联合预测。
- 延续 [ScaleVLA](scalevla.md) 的成本比较角度，按同一张 GPU 和同一端到端时段测预处理、动作块往返和实际任务周期。对新工位的预期仍取决于相机是否移动、动作结果是否足够可见，以及下游示范要重新采多少。


## 追问有没有量化权重

2026-12-09 复核发现，作者公开的 LIBERO、RoboTwin 2.0、RoboDojo 仓库各有一个约 9.34 GB 的完整 model.pt。官方集合与 Hugging Face 同名模型搜索均未找到可直接部署的 INT8、INT4 或 FP8 ResWAM 检查点。现有加载器构造完整策略并严格加载其 state_dict，未提供量化加载选项。即使找到 RynnBrain 的量化版本，完整策略仍需要匹配的微调权重和动作、残差分支。压缩后的显存、速度和操作成功率要按实际部署测量。 [官方权重集合](https://huggingface.co/collections/OPTML-Group/reswam) · [原始加载器](https://github.com/OPTML-Group/ResWAM/blob/c8564aa33ca1a039cbe7b1ec2ac27d203adb136f/scripts/eval/eval_robotwin2.py#L130-L169)

## 追问能否自行量化以及参考资料

可以试发布策略的训练后量化。建议先依据原始加载器完整读入已微调的 checkpoint，再在 GPU 实例上仅将 RynnBrain 文本层 MLP 中的 Linear 改为 INT8 权重。第一轮保留视觉编码、注意力与双分支 DiT，便于在同一输入、相机与动作采样种子下判断量化的影响。用同一批仿真试次对照动作块偏差、峰值显存、延迟与闭环成功率。量化动作分支或压到 INT4 时，再查动作敏感度和标定方案。 [TorchAO INT8](https://docs.pytorch.org/ao/stable/api_reference/generated/torchao.quantization.Int8WeightOnlyConfig.html) · [筛选模块的 API](https://docs.pytorch.org/ao/stable/api_reference/generated/torchao.quantization.quantize_.html)

[QVLA 实操文档](https://github.com/AutoLab-SAI-SJTU/QVLA/blob/main/docs/weight_only.md)公开了 OpenVLA/OpenVLA-OFT 的仅权重量化与同基准验证流程。 [QuantVLA](https://arxiv.org/abs/2602.20309)提供 VLA 的 DiT 量化、注意力与输出尺度标定方法，公开代码示例面向 GR00T N1.5。两者可供移植参考，完整 ResWAM 的显存、延迟和成功率仍待实测。

本轮在 CPU 上用 PyTorch 2.6.0、TorchAO 0.12.0、Transformers 5.2.0 构造了含线性注意力和全注意力的两层 Qwen3.5 小模型。按模块名仅量化 MLP 后，验证 6 个权重张量为 INT8、注意力投影保留原存储类型，前向输出形状正确且数值有限。该检查覆盖筛选与执行接口，完整 ResWAM 权重和 RTX 5080 路径待测。