---
title: SimReady Central · 机器人仿真资产目录与复用
verified: 2026-12-09
---

# SimReady Central · 机器人仿真资产目录与复用

[Wiki 首页](../index.md) · [SimReady 概念](../concepts/simready.md) · [讨论记录](../discussions/simready-central.md)

**SimReady Central 是跨供应商的 OpenUSD 资产目录。** NVIDIA 把厂商和资产供应方各自发布的机械臂、夹爪、物体、设备和场景组织成可搜索、可下载、可按具体版本复用的资源。资产包可包含视觉网格、材质和纹理、语义、质量、碰撞体、关节与物理引擎变体。实际齐备程度看资产的 profile、版本和随附证据。 [NVIDIA 文档](https://docs.omniverse.nvidia.com/simready/latest/simready-central.html) · [发布介绍](https://huggingface.co/blog/nvidia/simready-central-assets-robotics-ai-factories)

## 三处入口和资产数量

| 入口 | 提供什么 |
| --- | --- |
| [Hugging Face Space](https://huggingface.co/spaces/nvidia/simready-central) | 在线搜索、筛选、预览、查看证据和下载。查阅 Space 源码应在 Files 查看 Docker 部署和服务 |
| [GitHub 镜像](https://github.com/NVIDIA-Omniverse/simready-central/tree/552f18697435b7b62fd3a4217c1f9b54dcdce1d6) | 公开只读登记清单、下载后建本地索引的示例脚本和 Skill。每条记录锁定供应方 dataset 的 40 位提交和资产包定义 JSON |
| [Hugging Face 登记库](https://huggingface.co/datasets/nvidia/simready-central-library) | 贡献者申请权限、提交登记 PR 和接收审核。USD 文件实际存放在各所有者的资产数据集 |

核验 2026-12-09 的 GitHub `552f1869`（对应 HF 登记库 `8a8978eb`）。34 份数据集清单，28 个命名空间，**5,050 条不同的固定版本 URL**。去掉 URL 中的 commit 后有 **4,958 个不同的包路径**，仍可能有跨供应方重复模型。Space 代码版本是 `72a9b4f1`，在线搜索结果无需与当天登记清单逐条对应。匿名读取登记库的文件被拒绝，公开镜像和下面抽查的资产链接可读。 [镜像说明](https://github.com/NVIDIA-Omniverse/simready-central/blob/552f18697435b7b62fd3a4217c1f9b54dcdce1d6/README.md) · [全部登记清单](https://github.com/NVIDIA-Omniverse/simready-central/tree/552f18697435b7b62fd3a4217c1f9b54dcdce1d6/submissions) · [Space 版本](https://huggingface.co/spaces/nvidia/simready-central/blob/72a9b4f1152220c80b3af7a8867860bebea79567/README.md)

## 公开 API、CLI、Skill 与实现

- **找资产。** Space 的 `GET /search?description=...&limit=3` 免登录。本次实际请求了 `robot gripper`（前三是 Robotiq Hand-E C10、Hand-E 和 2F-140）、`双臂机械臂`（前两项是 OpenArm 双臂和 Franka FR3 Duo）、`circular connector`（首项是 Rigyd 圆形连接器）。精确文本 `Franka FR3 Duo` 的正确条目排第三。因此把 `url` 和 `score` 当候选排序，随后检查结构化证据。SDK `simready-search` 支持 Python 集成。 [API 文档](https://nvidia-simready-central.hf.space/docs) · [SDK](https://pypi.org/project/simready-search/)
- **下载资产。** Web 的 Download with hf 生成固定版本命令。也可用 HF API 按目录取得包，保留相对路径、材质、纹理与依赖。Space 的 Dockerfile 组合 nginx、OpenSearch、DeepSearch API、资产图服务及 SigLIP2/Triton。公开的 FastAPI 下载服务按登记包解析并打包 ZIP，资产来源仍指向所有者。Isaac Sim 的 Asset Search 是独立扩展。核查时 6.2 文档注明自然语言搜索结果仅来自 Isaac Sim 6.1 资产库，引擎及扩展版本需要核对。 [Dockerfile](https://huggingface.co/spaces/nvidia/simready-central/blob/72a9b4f1152220c80b3af7a8867860bebea79567/Dockerfile) · [下载实现](https://huggingface.co/spaces/nvidia/simready-central/blob/72a9b4f1152220c80b3af7a8867860bebea79567/pipeline/package_download/app.py) · [Isaac Sim 6.2 扩展说明](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/utilities/tutorial_search_extension.html)
- **本地建库。** 镜像中的 `index-to-library` 是公开的 Agent Skill。实现先由 `simready-manage pull` 下载指定登记清单，再由 `index_to_library.py` 读包定义、USD 元数据、验证和 benchmark 旁车，产出 `library.json`，最后由 `library_page.py` 渲染可过滤的 `library.html`。GitHub 的 `submit-simready-assets` 文件负责把流程导向受权限控制的 HF 登记库。贡献者从供应方公开 dataset 固定版本登记，验证使用 SimReady Foundation 的 `simready-validate` 及运行测试工具。两种 Skill 与浏览器扩展用途不同。 [建库 Skill](https://github.com/NVIDIA-Omniverse/simready-central/blob/552f18697435b7b62fd3a4217c1f9b54dcdce1d6/.agents/skills/index-to-library/SKILL.md) · [读取实现](https://github.com/NVIDIA-Omniverse/simready-central/blob/552f18697435b7b62fd3a4217c1f9b54dcdce1d6/docs/examples/index_to_library.py) · [提交入口](https://github.com/NVIDIA-Omniverse/simready-central/blob/552f18697435b7b62fd3a4217c1f9b54dcdce1d6/.agents/skills/submit-simready-assets/SKILL.md) · [Foundation](https://github.com/NVIDIA/simready-foundation)

## 抽查的真实资产

| 资产包 | 能查到的内容 | 运行报告的边界 |
| --- | --- | --- |
| [Rigyd M12 圆形连接器](https://huggingface.co/datasets/rigyd/simready-manipulation-assets/resolve/ecd01d998fc20c0f5aa10baf7b53527c1b726c69/assembly_circular_connector/com.nvidia.simready.packaging.json) | CC BY 4.0，`Robotics-Prop 5.0.0`。根层 `simready_usd/assembly_circular_connector.usd` 与 base、mesh、physics 三个 payload 组成资产 | 公布的 Isaac Sim 6.2 报告里，普通引擎通过 14 项、失败 1 项、跳过 2 项。失败项 `grasp_and_lift` 的记录是夹爪定位超时 2 秒。Newton 通过 10 项、跳过 3 项。 [运行报告](https://huggingface.co/datasets/rigyd/simready-manipulation-assets/resolve/ecd01d998fc20c0f5aa10baf7b53527c1b726c69/assembly_circular_connector/.metadata/assembly_circular_connector_benchmark.json) |
| [Franka FR3 Duo](https://huggingface.co/datasets/frankarobotics/simready-assets/resolve/3d74c388b5d3dd5581ed4f4ff6f77fd8a4558bcf/fr3_duo/com.nvidia.simready.packaging.json) | CC BY 4.0，`Robot-Body 3.0.0`，含 PhysX、Newton、MuJoCo 的物理变体文件 | 公布的 Isaac Sim 6.1 报告里，两侧第 2 关节未通过全范围扫描，两侧第 4、6 关节未通过位置精度测试。Newton 组 14 项通过、4 项跳过。存在 MuJoCo 变体，所读报告未给该引擎单独的运行结果。 [运行报告](https://huggingface.co/datasets/frankarobotics/simready-assets/resolve/3d74c388b5d3dd5581ed4f4ff6f77fd8a4558bcf/fr3_duo/.metadata/fr3_duo_benchmark.json) |
| [Universal Robots UR17g-1300](https://huggingface.co/datasets/TeradyneRobotics/UniversalRobots/resolve/d5d8eb795a487a5c929909bc337ee4834d62b0da/ur17g_1300/com.nvidia.simready.packaging.json) | 包标 `other`。组件按不同许可证提供，图形使用 UR 条款，组成和运动学等使用 BSD-3-Clause | 公布的 Isaac Sim 6.1 测试 14 项通过、4 项跳过，Newton 的速度限值测试失败。使用或分发前应看包内 NOTICE 和对应许可。 [许可说明](https://huggingface.co/datasets/TeradyneRobotics/UniversalRobots/resolve/d5d8eb795a487a5c929909bc337ee4834d62b0da/ur17g_1300/NOTICE.txt) · [运行报告](https://huggingface.co/datasets/TeradyneRobotics/UniversalRobots/resolve/d5d8eb795a487a5c929909bc337ee4834d62b0da/ur17g_1300/.metadata/ur17g_1300_benchmark.json) |

**本地实际核验。** 从固定修订取得 M12 的四个 USD 文件（约 11.06 MB），逐个核对 BOM 的 SHA-256。用 OpenUSD 26.11 在本地加载，四层可解析、无未解析依赖，默认 prim 为 `/Root`，Z-up、1 米/单位，默认变体下视觉外接框约 **20.2 × 20.2 × 77.7 mm**，读取到 5 个刚体及 5 个声明为 SDF 网格近似的碰撞体。该检查覆盖文件、组成和物理属性的声明。本轮未启动 Isaac Sim，未独立复跑接触、抓取或插接。 [根层](https://huggingface.co/datasets/rigyd/simready-manipulation-assets/resolve/ecd01d998fc20c0f5aa10baf7b53527c1b726c69/assembly_circular_connector/simready_usd/assembly_circular_connector.usd) · [BOM](https://huggingface.co/datasets/rigyd/simready-manipulation-assets/resolve/ecd01d998fc20c0f5aa10baf7b53527c1b726c69/assembly_circular_connector/.metadata/com.nvidia.simready.packaging.bom.json)

## 和已有机械臂案例怎么接

- 对 [Agentic Data Curation](../cases/agentic-data-curation.md)，可用现成资产组成或扩展工位。仍需教师程序、示范采集、场景扰动和策略评测。对 [3D World Simulator](../cases/3d-world-simulator.md)，USD 可提供场景初始构成或物理仿真资产，其观测、动作和动态训练数据仍要用对应管线生成。
- 对 [Auriga](../cases/auriga.md) 与 [ScaleVLA](../cases/scalevla.md)，可选已有双臂和物体，另做新插接任务。复跑已有任务需原始机器人、插头与插座、相机、任务脚本、重置和成功条件。精密接触最关心碰撞代理、摩擦、间隙和控制在目标引擎里的行为。需要针对目标工位检验，不能从目录条目或一段外观回放计算任务成功率。
- 采购或分发时按**逐包许可与目标渠道**判断。NVIDIA 文档说 CC BY 4.0 的条目才纳入 Isaac Sim 浏览体验和中国分发渠道，其他许可可以在 HF 目录中收录。GitHub 镜像的 Apache-2.0 是仓库代码许可。 [NVIDIA 许可说明](https://docs.omniverse.nvidia.com/simready/latest/simready-central.html#licensing)
