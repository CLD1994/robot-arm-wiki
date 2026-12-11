# OneHand · 徒手遥操作双臂抓取橘子

[Wiki 首页](../index.md) · [讨论记录](../discussions/onehand.md)

核验日期 2026-12-09。审阅官方仓库提交 `8385715` 和项目技术文档。真机展示与硬件数字来自作者报告。本地另抽跑深度融合、驱动状态机、服务调度与仿真跟随组件。 [中文项目页](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/README_zh.md) · [技术文档](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/docs/DESIGN.md)

## 机械臂实际做了什么

项目方在 DDC 2026 展台展示徒手遥操作。观众在 Intel RealSense D435i 斜上视角下，捏住、拿起或放回人手工位的橘子。两台松灵 AgileX Piper-X 并排放在另一个工位，每只人手控制对应侧夹爪。两边各有一个橘子，机器臂追随人手的捏合点、开口和朝向。演示过程由观众持续给目标，未找到独立任务成功率、物体扰动试验或精密插接实验。 [展台布局与任务](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/docs/DESIGN.md#L9-L24)

同一份目标关节流供真机、网页 3DGS 大屏和 [MotrixSim](../concepts/motrixsim.md) 使用。仿真里，人手捏合点进入橘子附近并关到设定阈值时，橘子按规则附着到手上。对应机械臂跟手且末端足够接近时，另一边的橘子才附到夹爪。松手后一起释放，满足条件会自动复位。这段效果可验证视觉化和跟随逻辑，精确摩擦和接触抓取成功率需单独检验。 [仿真规则](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/sim/README.md#L87-L98) · [附着实现](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/sim/motrixsim/scripts/follow_joints.py#L98-L286)

未在固定源码、Releases 或公开检索中核到可归属本项目的独立真机视频直链。DDC 2026 会议信息可由主办方核对，具体操作依据作者技术文档。 [官方仓库](https://github.com/xiongqi123123/OneHand/tree/8385715dbbd3d7d9c44953bcfc401683496e3bd6) · [官方社区活动页](https://developer.d-robotics.cc/)

## 从相机到两条机械臂

1. **启动与标定。** `deploy/deploy.sh` 依次启动相机、感知、IK、可选真机驱动、网页和仿真。D435i 的深度对齐到 RGB，A4 ArUco 板用于定义用户桌面坐标，机械臂工位的底座位置、桌边、TCP 偏置在 `arm.yaml` 配置。两台机械臂前的展台纸不参与相机标定。 [启动脚本](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/deploy/deploy.sh#L168-L217) · [标定文档](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/docs/DESIGN.md#L101-L133) · [工位配置](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/src/ddc2026_arm/config/arm.yaml)
2. **把 [WiLoR](../concepts/wilor-model.md) 接到真实三维空间。** `perception.launch.py` 起 CUDA 或 BPU 服务，或连接现有的 WebSocket 服务。推理返回关键点、[MANO](../concepts/mano.md) 网格等，OneHand 用真实内参拟合相机平移，随后按相机时间戳和相差不超过 20 ms 的对齐深度配对。在手腕和四个指根取深度，去掉离群背景点，默认只用深度修正平移，保留模型的朝向。作者明确记载，橘子同时遮住多个掌部点时可能误锚到橘子。 [Launch](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/src/ddc2026_bringup/launch/perception.launch.py#L35-L72) · [相机平移代码](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/inference/wilor_server/wilor_model.py#L70-L110) · [深度融合](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/docs/DESIGN.md#L145-L161)
3. **把人指变成夹爪。** 拇指和食指的三维中点作为目标，间距映射到两指开口，两指关节点拟合夹爪朝向。跨帧关联、左右手投票和 One Euro 滤波处理误检跳动。按手的身份分配机械臂，右手伸到左边仍驱动右臂。 [捏合计算及跟踪](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/docs/DESIGN.md#L162-L191) · [几何代码](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/src/ddc2026_perception/ddc2026_perception/hand.py#L44-L145)
4. **求解与执行。** 单个 `dual_arm_ik` 用 Pinocchio 求两臂逆运动学，检查 URDF 网格凸包间距、桌面及桌沿，叠加软限位、速度限制和丢手回零。输出的 `/<side>/joint_states` 是目标，`/<side>/feedback/joint_states` 才是真臂反馈。真机驱动支持 USB-CAN 或 CAN-over-Ethernet，默认只读演练。网页的“急停”在程序里是取消跟手和有控制的回零。 [两臂求解](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/src/ddc2026_arm/ddc2026_arm/dual_arm.py) · [碰撞代码](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/src/ddc2026_arm/ddc2026_arm/collision.py) · [接口表](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/docs/DESIGN.md#L325-L354) · [真机驱动](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/src/ddc2026_piper/README.md)

## 为什么能在端侧跑

[地瓜 RDK S600](../concepts/rdk-s600.md) 版本保留 WiLoR 的两段式推理。检测器和 ViT-H 加多尺度反卷积导出为板端 `.hbm`。默认 v5 的 ViT M7 大部分采用 INT16 路线，LayerNorm、Softmax 保留 FP16，部分算子内部权重按硬件规则仍使用 INT8。NMS 和 MANO 蒙皮、细化后处理留在 CPU。三个 worker 按帧并行处理，共享四个 BPU 核，桌面候选筛选放在检测后、ViT 前。 [BPU 切图与配置](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/inference/wilor_bpu/README.md#L7-L25) · [M7 量化配置](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/inference/wilor_bpu/ptq/int16_max_fp16ln.json) · [服务并行实现](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/inference/wilor_bpu/server_bpu.py#L44-L133) · [工具链取舍](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/inference/wilor_bpu/OE_NOTES.md#L92-L107)

| 作者报告 | 测量口径 |
| --- | --- |
| **30 个结果/秒** | 每个结果对应一帧，双手；三路在途工作共享四核。WiLoR WebSocket 往返中位约 74 ms，测自 30 FPS 双手回放。备选 v2 约 23 个结果/秒。 |
| **99 ms** | S600 收到 RGB 图像至发布目标关节角，中位数，抓橘子示例最大 106 ms。 |
| **约 150 ms** | 上述设定中，D435i 经 RDK X5 与千兆网送到 S600，加上约 50.7 ms 的相机时间戳到收图段。浏览器显示与机械臂实际到位滞后未测。 |
| **约 3 GB 显存，双手 48.5 ms** | RTX 3060 上 CUDA FP16 WiLoR 服务，848×480，单手 33.7 ms。PC 上的完整链路未获作者端到端验证。仿真及服务各有单独测试。 |
| **2.08 mm / 5.22 mm** | BPU v5 对 CUDA FP16 的捏合点差，均值 / p95。单段录制的 150 帧、286 只手，夹爪目标姿态平均差 0.78°、p95 1.65°。这些是两后端输出差，真值、开度线性与长时间稳定性未测。 |

延迟分段条件是 S600 跑感知与 IK，D435i 接 X5 并经千兆网传输，页面和仿真在 RTX 3060 PC。S600 本地也能做离屏渲染，作者记录总共约 20 帧/s，同时运行使手部跟踪少 3–5 个结果/s。 [性能分段](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/docs/DESIGN.md#L613-L667) · [量化精度与样本](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/inference/wilor_bpu/README.md#L83-L123) · [RTX 3060 口径](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/inference/wilor_server/README.md#L43-L54)

## 可复刻资源

| 目标 | 公开入口和实际依赖 |
| --- | --- |
| 模块与仿真回放 | 自带 A4 标定 PDF、Piper 资产、仿真场景、关节回放、ROS 2 启动配置和网页。文档锁定 MotrixSim 1.0.0，完整的网页实景还缺展台 3DGS PLY，缺文件时显示占位画面。人手实时仿真还需要 MANO 文件。 [仿真与启动](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/sim/README.md) · [外部资产](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/deploy/README.md#L117-L125) |
| PC 现场遥操 | Linux ROS 2 Humble/Jazzy，D435i，NVIDIA GPU，Python 3.10 环境，另取固定 WiLoR 源码、检测和重建权重、MANO 文件。Piper-X 的 URDF 与网格由 `fetch.sh` 从松灵上游取。对照真机还需 CAN 适配器、工位实测标定与核验固件。 [安装](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/README_zh.md#L64-L99) · [CUDA 依赖](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/inference/wilor_server/README.md#L10-L54) |
| S600 展示路线 | TROS Jazzy 与 S600 BPU 运行时。公开 `export.py`、`ptq.py`、量化 JSON 和 Dockerfile，用 OpenExplorer 3.7.0 导出和编译，需自备手部校准帧及 MANO 文件。仓库没有 `detector.hbm`、`wilor_vit.hbm`、`wilor_tail.npz`，也未找到作者用于比较的完整 session1 下载。手部网络不需重训，复制作者测量条件仍需自建实拍和对照。 [BPU 文件与复现](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/inference/wilor_bpu/README.md#L27-L107) · [OE 版本](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/inference/wilor_bpu/OE_NOTES.md#L1-L25) |
| 输出训练示范 | 已有控制目标、夹爪量、相机、真机反馈接口，可用作采集起点。该提交未找到训练数据集打包、LeRobot 导出、任务标注或策略训练入口。标准动作和观测对齐、接触阶段质检仍由采集应用补齐。 [ROS 接口表](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/docs/DESIGN.md#L325-L354) |

项目代码声明 Apache 2.0。WiLoR 模型和 MANO 服从各自的非商用许可，Piper-X 上游资产的许可证未在该仓库声明。项目提供 Bash CLI、ROS launch、健康检查与 WebSocket 服务，未找到代理插件或 Skill。 [许可证与依赖](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/README_zh.md#L127-L140) · [CLI 参数](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/deploy/README.md#L14-L34)

## 本地验证

- 在 Windows Python 3.12 隔离环境，`test_hand.py` 和 `test_follower.py` 合计 **42 项通过**，覆盖深度融合、拇指食指映射、换手、超时和驱动状态机。使用 Python UTF-8 模式读中文配置。 [感知测试](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/src/ddc2026_perception/test/test_hand.py) · [驱动测试](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/src/ddc2026_piper/test/test_follower.py)
- 官方 `test_pipe.py` 在回环 WebSocket 和假模型下跑通四种安排。三 worker 的模拟输入收到 **150/150 帧**，结果帧号递增且核互斥，限定桌面区域的测试确认区外手在 ViT 前被过滤。运行不覆盖实际模型和板端性能。 [服务自检](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/inference/wilor_bpu/test_pipe.py)
- MotrixSim 1.0.0 的 `test_follow_joints.py` 首轮 **11/12**，工位 YAML 用例遇到 Windows 打开临时文件的句柄限制。只在测试进程中调整临时文件关闭策略，重跑该用例后通过。测试覆盖回放关节流、橘子附着和释放规则与工位几何。未测完整 ROS 2、实时相机与真臂链路。 [仿真测试](https://github.com/xiongqi123123/OneHand/blob/8385715dbbd3d7d9c44953bcfc401683496e3bd6/sim/motrixsim/tests/test_follow_joints.py)
