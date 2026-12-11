# 使用机器学习的机械臂落地案例

[Wiki 首页](../index.md) · [完整场景与部署证据](manipulation-deployments-2026-12.md) · [逐例技术拆解](manipulation-deployment-technical-analysis.md)

核验于 2026-12-10。从已调研的落地场景中，按机器学习在工作流中实际承担的任务选案例。优先核对具名工位和模型的对应关系。监督学习、模仿学习、强化学习、学习型世界模型均可纳入。工程推测用于补全流程，可作为小规模验证方案。

## 动作与操作决策

| 案例 | 学习负责哪一步 | 工程上可验证什么 |
|---|---|---|
| **Henri Wartner / Gobano 折毛巾** | 先用示范训练动作策略，另学任务专用世界模型，再用强化学习改善双臂折叠。现场逐步检查和恢复重试。 [工厂部署](https://www.gobano.ai/news/autonomous-worker) · [训练方案](https://www.gobano.ai/news/introducing-toutatis) | 同批毛巾、相同工装下，比固定顺序和几何关键点策略多处理多少折叠、滑移和漏抓。计入重试耗时与人工接管。 |
| **FedEx / Dexterity Mech 双臂装车** | 现场使用从生产经验训练的 Foresight 世界模型，选择放置点并考虑稳定性、可达性和双臂并行。 [现场发布](https://dexterity.ai/blog/fedex-hagerstown-physical-ai-deployment) · [规划与执行](https://dexterity.ai/blog/foresight-evals) | 以相同箱序比较学习型候选评分和纯几何装箱，在接触或纸箱位姿有偏差时测稳定率、空间利用率和可并行比例。 |
| **华天科技 / 智元 G2 芯片料盘** | 并线报道关联 BEE 真机强化学习。公开方法用视觉语言动作模型提出动作块，再学接触阶段的修正。机台到位信号可触发重试，产线具体权重未披露。 [工位报道](https://robot.ofweek.com/2026-12/ART-8321202-12003-30715638.html) · [BEE 技术](https://genie-universal-algorithm.github.io/BEE/) | 在随机化料盘偏移下，比对视觉对位加传统力控与学得的精调策略，记录首次入位、接触异常、重试恢复和节拍。 |
| **龙旗南昌 / 智元 G2 平板质检上下料** | 智元公开称该类高精度接触式上下料使用了真机强化学习，并举龙旗现场部署。喇叭 BOX 是另一工序，现场算法待核实。 [技术演讲](https://jixin.tech/mobile/show.php?bclassid=0&cid=1&cpage=0&id=7480&style=0) · [厂商案例](https://www.agibot.com/news/newsroom/agibot-and-longcheer-technology-achieve-60) | 把双臂持件同步、放入治具和检测机握手分开计时，专门测接触阶段的策略对夹具偏差和换型的适应范围。 |

## 感知与抓取目标选择

| 案例 | 学习负责哪一步 | 工程上可验证什么 |
|---|---|---|
| **DHL / Stretch 卸箱** | 训练过的视觉系统处理杂乱货堆，识别可抓箱子。厂商讨论深度学习和实地数据，现场网络未披露。 [设备研发](https://bostondynamics.com/blog/idea-to-application-with-stretch/) · [客户部署](https://bostondynamics.com/case-studies/stretch-at-dhl/) | 采集贴邻、遮挡、破损箱子，比较几何分割与学习视觉的漏抓、重抓和掉箱率，保持吸盘和运动程序一致。 |
| **Sewts VELUM 织物喂料** | 厂商伙伴披露 AI 视觉，投资方确认 VELUM 来自神经网络平台。机械臂提取、交接，导轨夹具展平。网络输出的具体形式未知。 [工位分工](https://www.fanuc.eu/uk-en/case-studies/fanuc-robots-wash-away-inefficiency) · [平台说明](https://nabtesco-ventures.com/sewts-investment/) | 让同一套下游展平夹具接收不同抓取方案的输出，检查单件分离、抓住布边和成功喂料的比例。 |
| **Amy’s Kitchen / Chef Robotics 配餐** | 客户案例的技术报道确认机器学习视觉检测托盘位置和食材表面形态。Chef 另有食品操控模型 FFM，客户工位的模型版本及轨迹生成方式未披露。 [现场技术](https://www.automationworld.com/process/robotics/article/55131189/amys-kitchen-boosts-yields-and-production-with-chef-robotics) · [FFM](https://www.chefrobotics.ai/artificial-intelligence) | 保持餐具与目标份量一致，对比食材形态变化后的份量误差、重新配置时间和每盘节拍。 |
| **Recorra / Recycleye 废料分拣** | 深度学习从输送带图像识别废料类别，机械臂抓取并投进指定料箱。 [识别技术](https://recycleye.com/solutions/) · [现场说明](https://www.recorra.co.uk/blog/recycleye-smart-sorting-arm-debuts-at-recorra/) | 分开记视觉误分类、轨迹错过抓取窗口与吸取失败，以免把吞吐瓶颈都算在模型上。 |

## 学习参与工作流和待证实的现场版本

- **ROMAIN 风机叶片检测与贴补。** 项目方披露训练过的模型用剪切散斑成像和热成像检测缺陷。机械臂搭载检查及修复工具，公开资料确认贴补由地面操控。可作为学习型检测与机械臂协作的案例。 [项目技术海报](https://windeurope.org/annual2026/conference/posters/PO511/) · [项目成果](https://www.cordis.europa.eu/article/id/467882-automated-wind-turbine-maintenance-delivers-benefits)
- **Argonne RAPID 自主实验。** 机器学习根据数据选择后续实验条件，机械臂负责串接实验设备。可作为模型、仪器和机械臂组成闭环的案例。 [研究记录](https://www.anl.gov/article/autonomous-discoverydriven-argonne-study-inspires-paradigm-shift-in-battery-research)
- **inaho 采番茄、GrayMatter Scan&Sand 民航打磨。** inaho 的产品资料说明用 AI 选果，研发材料提到用深度学习检测作物、估计成熟度。GrayMatter 的研发文档披露过传感器误差预测和缺陷检测等学习模块。欧洲温室现场和 IAC 机库具体装了哪些学习模块，仍需核对。 [inaho 产品](https://inaho.co/product/tomato-harvesting-robot) · [inaho 研发职责](https://herp.careers/v1/inaho/tWCE7yqJ1N01) · [GrayMatter 工程文档](https://factory.graymatter-robotics.com/how-smart-robotic-cells-powered-by-physics-informed-ai-are-advancing-manufacturing-applications/)
