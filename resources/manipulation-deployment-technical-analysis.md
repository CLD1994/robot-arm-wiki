# 机械臂的真实落地场景 · 技术方案逐例拆解

[使用机器学习的案例](learning-based-manipulation-deployments.md) · [场景与部署证据](manipulation-deployments-2026-12.md)

核验日期 2026-12-10。覆盖前一份调研里的 24 个具名案例。每例先记公开资料说明的实现，再给一条可行的工程补全。可行推测尚未上机验证，也不能用于判断厂商的未公开实现。

**只有部分案例依赖深度学习。** 判断时看系统哪一步用训练得来的模型。感知模型可以输出「这是什么、在哪里」，动作策略可以输出「接下来怎样动」，实验决策模型可以输出「下一轮测什么」。轨迹规划、伺服反馈、重试和工位联锁各自也能用几何、规则和传感器做闭环。遥操作系统则由人决定动作。强化学习说明一种策略优化方法，具体是否用深度网络要看实现。视觉语言动作模型（VLA）指从视觉、语言等输入生成机器人动作的一类模型，[π₀.₅](../concepts/pi05.md)是一个例子。

## 仓储与制造

### 1. DHL / Boston Dynamics Stretch · 从拖车卸箱

**公开。** Boston Dynamics 明确其视觉系统由机器学习训练，并在研发回顾中讨论深度学习对图像和经验数据的需求。摄像头边放箱边看下一件，吸盘取箱，箱子进入输送线。文档未给部署版本的视觉网络和路径控制算法。 [设备研发回顾](https://bostondynamics.com/blog/idea-to-application-with-stretch/) · [视觉与抓手](https://bostondynamics.com/blog/3-takeaways-after-debuting-stretch-at-modex-2022/) · [DHL 工位](https://www.dhl.com/us-en/home/innovation-in-logistics/logistics-trend-radar/indoor-mobile-robots.html)

**可行推测。** 用实例分割识别紧挨、遮挡的纸箱，结合深度求每个箱子的可吸平面与法向。先取面大、无遮挡的箱子，传统避碰规划生成进退轨迹。由真空压力确认吸稳，失压停止转运并重拍。价值主要在于分类和分辨箱面，比为每种箱形写规则省工。

### 2. FedEx / Dexterity Mech · 双臂装车

**公开。** Hagerstown 的 Mech 使用从生产经验训练的 Foresight 世界模型。厂商公开其视觉、深度、触觉输入和装载规划，把紧密、稳定、可达、双臂并行一起评估，还描述了预测式执行调度。未披露站点模型拓扑和训练配置。 [现场部署](https://dexterity.ai/blog/fedex-hagerstown-physical-ai-deployment) · [模型说明](https://dexterity.ai/blog/foresight) · [装箱与双臂执行详解](https://dexterity.ai/blog/foresight-evals)

**可行推测。** 以车厢占用体素图记录已装纸箱，对候选放置预测承托和堆垛风险，先用可达性与碰撞约束筛选，再选位置和手臂。两个动作只有在扫掠空间和预留区域互不冲突时才并行。目标位置与实际接触不符时更新地图并重规划。此类小规模场景也可先用几何搜索与稳定性规则评估。

### 3. 华天科技南京 / 智元精灵 G2 · 芯片料盘上下料

**公开。** 并线报道把精细操作与真机强化学习 BEE 相联系，并披露定制防静电夹爪、机台报警后可自动重放，以及上游 AGV 供料和既有系统调度。BEE 公开方法是让 VLA 提出动作块，再以真机反馈学动作修正，并根据人工纠正的一致性分配每个动作维度的约束。未见该产线的骨干、权重、训练配置和各工位使用范围。 [工位与 BEE 报道](https://robot.ofweek.com/2026-12/ART-8321202-12003-30715638.html) · [生产分工](https://dcapp.netwin.cn/a/202612/09/s6b1931dce4b03169d5dc3c6d.html) · [BEE 论文及项目](https://genie-universal-algorithm.github.io/BEE/)

**可行推测。** 料架和料口先做工位标定，按名义坐标抓盘和长距离移动。近端视觉重定位，再由接触精调策略或带力反馈的传统控制补偿偏差。机台负责到位验收，软件限制重试次数，超限后转人工。前述容差是工位要求，不能当作实测的关节定位精度。

### 4. 龙旗南昌 / 智元精灵 G2 · 平板质检上下料与喇叭 BOX 装配

**公开。** 平板工位由机械臂上下料，检测功能由产线设备承担。智元在公开演讲中称为龙旗这类接触式上下料使用了真机强化学习。11 月的喇叭 BOX 并线是另一个工序，未查到该工序的模型或控制配置。 [厂商案例](https://www.agibot.com/news/newsroom/agibot-and-longcheer-technology-achieve-60) · [公开演讲实录](https://jixin.tech/mobile/show.php?bclassid=0&cid=1&classid=1&cpage=0&id=7480&style=0) · [装配报道](https://finance.eastmoney.com/a/202611273941920986.html)

**可行推测。** 质检上下料可用双臂同步持平板、治具定位、相机确认对位和检测机握手。喇叭装配可用局部视觉求零件位姿，近接触时限制力并沿导向结构装入，再用高度、卡位或外观检测验收。两种任务都值得单独验证换型、错位和越力后的恢复。平板策略不能直接推定到喇叭工位。

### 5. STAMIT / UR10 · CNC 上下料

**公开。** UR 案例描述了编程与换产、双指夹爪、CNC 和机械臂之间的通讯。工人重新配置后用同一工作区处理其他零件。 [UR 客户案例](https://www.universal-robots.com/case-stories/stamit-sro/)

**可行推测。** 已知料盘格位和治具坐标即可教点位，用程序按「机床空闲、开门、换件、工件夹紧、退臂、允许运转」推进。夹爪到位和机台信号负责确认，换产品时换夹爪指尖或调用另一套配方。这条方案无需训练模型。

## 食品、织物和农业

### 6. Amy’s Kitchen / Chef Robotics · 按份装食材

**公开。** 客户案例和技术报道公开了机械臂、专用分餐工具和学习型视觉，用于检测托盘位置与食材表面形态。Chef 另公开食物操控模型 FFM，以真实产线上的机器人分餐记录训练，学习不同食材的取放。Amy’s 各工位的 FFM 部署范围以及轨迹生成方式，资料未交代。 [客户案例](https://www.chefrobotics.ai/case-studies/amys-kitchen) · [现场技术](https://www.automationworld.com/process/robotics/article/55131189/amys-kitchen-boosts-yields-and-production-with-chef-robotics) · [FFM 和产线数据](https://www.chefrobotics.ai/artificial-intelligence)

**可行推测。** 相机看料面与容器位置，按食材选勺或夹具，用模型或经验表估计取料量，结合传送带速度做放料时序。称重台或抽检记录实际分量，线体控制按偏差调整取料参数。称重布置是可行设计，资料中的份量统计本身不能证明每勺都在线称重。

### 7. Henri Wartner / Gobano Station · 双臂折毛巾

**公开。** Gobano 明确把现场工位和 Toutatis 关联。用人类示范建立模仿策略，另学任务专用世界模型，再用真机尝试和强化学习改善动作。现场编排逐步检查，抓空等可恢复错误会回到工序起点，超出恢复范围由人处理。 [工厂部署和恢复策略](https://www.gobano.ai/news/autonomous-worker) · [Toutatis 训练流程](https://www.gobano.ai/news/introducing-toutatis)

**可行推测。** 用图像或深度给策略提供布料形态，用夹爪反馈确认抓取，再在展平和折叠后检查轮廓、角点或叠放位置。出界或抓多层时把布重新置于可取位置。复刻价值主要在会恢复的软物动作策略，整站还需工序级验收。

### 8. Wäscherei Aschenbrenner / Sewts VELUM · 给折叠机喂料

**公开。** FANUC 明确有 AI 视觉。Sewts 投资方称产品来自一个神经网络软件平台。现场的两臂分别取单条、再定位给导轨夹具，夹具展开毛巾并送入专用折叠机。未披露网络输出是角点、抓点还是整段轨迹。 [现场分工](https://www.fanuc.eu/uk-en/case-studies/fanuc-robots-wash-away-inefficiency) · [神经网络平台出处](https://nabtesco-ventures.com/sewts-investment/)

**可行推测。** 让视觉网络找从布堆中提起单件的区域，输送带把毛巾送到平整、光照固定的拍摄区，再做一次边角定位。后续按预设交接轨迹夹住布边，由直线导轨负责张紧，由传感器看喂料成功与否。让工装承担展平，缩小需要学习的动作范围。

### 9. inaho · 温室采摘小番茄

**公开。** 厂商介绍用 AI 视觉根据颜色和尺寸选果。日文产品页说明两个采摘头从两侧合拢，靠皮带轻扭使一串中多颗果实脱离。没有查到成熟度网络、3D 位姿生成和运动控制实现。 [产品和视觉](https://inaho.co/en) · [采摘头工作方式](https://inaho.co/product/tomato-harvesting-robot) · [采收试验](https://inaho.co/news-en/snack-tomato-robot-update-expands-to-belgium-45-labor-reduction-2026-3)

**可行推测。** 光照和品种稳定时，可先用颜色阈值、轮廓及尺寸筛果，用立体视觉求深度和果串走向，沿两侧可达方向接近。遮挡、反光和光照变化使误判增多时，可将识别换成实例分割或成熟度网络。低损伤取果仍要验证错摘、漏采和果损率。

## 实验、质检、测试与加工

### 10. Argonne RAPID / UR5 · 串联自动化实验

**公开。** RAPID-200 由 UR5 串联不同仪器。Argonne 另一份 RAPID 液流电池研究报告称机器学习根据实验结果指导后续迭代。该报告不交代上样轨迹算法，也未据此把全部实验归因于一台 UR5。 [平台](https://www.anl.gov/autonomous-discovery/rapid200-autonomous-lab-for-materials-and-chemistry) · [实验选择流程](https://www.anl.gov/article/autonomous-discoverydriven-argonne-study-inspires-paradigm-shift-in-battery-research)

**可行推测。** 实验调度器将样本、仪器、流程步骤排成队列。机械臂按标准样本架坐标搬运，扫码确认样本，用仪器 API 或完成信号推进步骤。记录的测量数据再交给主动学习或统计优化器选择后续实验。研究决策和搬样策略可独立实现。

### 11. MIT · 搭建并对准光学实验

**公开。** 论文披露 xArm7、顶视双目、末端 LiDAR 相机、标准磁吸模组和 ArUco 标记。机械臂负责粗定位和搬运，专用电动工具按光束相机反馈调旋钮。公开实例用参考图相减、光斑中心测量、贝叶斯优化等完成角度对准，精调效果由光学测量反馈。 [论文方法与结果](https://arxiv.org/html/2603.21496v2#S4) · [MIT 实验介绍](https://news.mit.edu/2026/robotic-lab-runs-optics-experiments-on-demand-0917)

**可行推测。** 保留分级精度。末端相机只需把标准件抓稳、摆进测量范围。把量程小但分辨率高的微调留给独立机构，再以仪器读数迭代。桌面应用可用几何标记和廉价传感器跑通同样的闭环思路。论文展示的关键流程可用显式目标和数值搜索实现。

### 12. Apple Daisy · 按 iPhone 型号拆解并回收

**公开。** Apple 报告公开了拆成独立部件、覆盖型号和回收用途。公开报告未给出 Daisy 工位的识别、定位或动作模型，也应与报告的其他设备分开理解。 [Apple 2026 环境报告](https://www.apple.com/environment/pdf/Apple_Environmental_Progress_Report_2026.pdf#page=49)

**可行推测。** 先通过序号、外形或工装检查确认型号，用专用定位夹具固定，按型号选择拆解顺序、工具和点位。每步用视觉、位移、力或扭矩检查部件是否分离，异常机停止或旁路。这种有限产品族可以用程序配方做，无需先解决开放世界物品识别。

### 13. Metropolitan Mechanical Contractors / Novarc SWR · 管道环焊

**公开。** 具名案例明确使用 SWR 做管段回转焊。产品线有 NovEye Assist 和 NovEye Autonomy 等不同视觉、自主配置，客户案例没指明装了哪款，不能把选配功能直接算作本现场已部署算法。 [MMC 案例](https://www.novarctech.com/resources/case-studies/metropolitan-mechanical-contractors/) · [SWR 产品线](https://www.novarctech.com/products/spool-welding-robot/)

**可行推测。** 用定位器转动管件，先给焊枪标定起始位置，转动中由相机轮廓或轮廓传感器跟踪焊缝几何。控制器修正枪位并同步转速及焊接设备，操作者装夹和确认工艺，焊后按规定质检。规则路径与几何跟踪可先做，学习可用于难以稳定检测的焊缝或生产质量预测。

### 14. International Aerospace Coatings / GrayMatter Scan&Sand · 民航机翼打磨

**公开。** The Robot Report 在现场案例中明确实时感知、移动导航和自适应力控制。GrayMatter 公开的研发模块涵盖传感器误差预测和缺陷检测等学习技术。机库工位具体使用了哪些学习模块，以及表面规划和力控制的内部实现，仍待核对。 [机库现场报道](https://machinesitalia.org/sites/default/files/publication_pdf/the-robot-report-robotics-innovation-awards-2026-special-report.pdf#page=21) · [厂商研发技术](https://factory.graymatter-robotics.com/how-smart-robotic-cells-powered-by-physics-informed-ai-are-advancing-manufacturing-applications/)

**可行推测。** 扫描曲面后拟合局部法向，按区域生成覆盖路径，保持工具朝向和力在工艺允许范围。力传感器修正法向误差，作业后检查漏磨和表面质量。几何规划叠加力控就能构成基本方案，学习适合处理遮挡下的分区或难定义的质量特征。

### 15. FAWE R / SHINING 3D RobotScan · 汽车零件尺寸全检

**公开。** 扫描头和转台从不同角度取点云，并对照 CAD 测量同轴度、垂直度，自动输出工件报告。 [RobotScan 现场案例](https://www.shining3d.com/resources-center/case-study/air-spring-automated-3d-inspection-with-shining-3d-robotscan)

**可行推测。** 机械臂运行固定扫描位姿，按已知工装基准粗对齐多视点云，再以刚体配准和圆柱、平面拟合求尺寸误差，按公差阈值判定。几何方案的瓶颈是标定、可见性和测量重复性。模型可另用于难以规则描述的外观缺陷。

### 16. TÜV Rheinland / KUKA KR Agilus · 耐久循环

**公开。** 机械臂按程序重复执行按键和拉动家具部件等测试，可为不同产品安排工况。 [KUKA 实验室案例](https://www.kuka.com/en-de/industries/solutions-database/2020/02/kr-agilus-w-laboratorium-tuv)

**可行推测。** 固定样件、示教按压或拉开方向，按速度、力度、次数运行，记录位移、力和电气响应。在基线之外的力变化或开关未响应时停下并留下日志。主价值是自动、可重复地施加工况和取数，状态机加传感反馈即可起步。

### 17. Serendix / ABB IRB 6700 · 建筑构件打印

**公开。** ABB 介绍了延伸工作范围的外部轴、专用喷头和数字程序驱动的逐层砂浆打印。初岛站主要部件在厂内制造，现场由人组装。 [ABB 客户案例](https://new.abb.com/news/detail/134689/cstmr-abb-robot-helps-serendix-build-japans-first-3d-printed-railway-station)

**可行推测。** 从 CAD 对部件切层并生成喷头路径，同步运动、挤出流量与外部轴。对层高或料条宽度做抽样测量，按配方调整或停机。几何切片、运动控制和质量监测可以独立完成，无需学习动作策略。

## 遥操作、维修和分拣

### 18. Sellafield RrOBO · 远程隔离作业

**公开。** 两处实际设施的试点由人员远程操控机器人，保留实体隔离。 [Sellafield 与英国 NDA](https://www.gov.uk/government/news/rrobo-world-first-demonstrates-the-future-of-nuclear-clean-up-is-in-safe-hands)

**可行推测。** 人根据多视角画面决定动作，机械臂将输入转成限速、限位的运动，约束范围与状态监控负责及时停止。核心能力来自人决策、机械执行和远端可见性，遥操作可完全以传统控制实现。

### 19. Intuitive da Vinci 5 · 医生控制下的手术操作

**公开。** 医生控制器械动作，系统把兼容器械测到的接触力反馈到医生控制台。其他数字分析功能的存在不能用于判断手术动作由模型生成。 [操控和力反馈](https://www.intuitive.com/en-us/about-us/newsroom/force-feedback)

**可行推测。** 典型控制链是把医生手柄位移映射为器械目标，按比例缩放并做稳定伺服和限位，将感测值映射为触觉反馈。这里指出的是可行的控制架构，公开说明不足以推断各代系统的具体滤波和安全算法。

### 20. JR 西日本 ZIZAI · 铁路高空维护

**公开。** 运营方说明人通过头显实时看双目摄像画面并操控，机械臂随升降结构进入作业区，执行涂装、清除妨碍线路的树枝等任务。 [JR 西日本设备说明](https://www.westjr.co.jp/press/article/items/251006_00_press_Sodatetucollaboration.pdf#page=2)

**可行推测。** 由人判断遮挡和下一步动作，末端工具按任务配置，系统处理两臂运动映射、工作区限位与联锁。主要难点是视野、工具接触和操控稳定性。这些能力可用传统运动控制实现。

### 21. TECNALIA / Aerones · 风机叶片贴补

**公开。** ROMAIN 项目的 Alerion 训练模型从剪切散斑和热成像图像识别缺陷。Aerones 集成 UR20，贴补工作由地面人员操控，贴补工具适应叶片曲面。公开材料未给出具体模型结构或贴补控制算法。 [项目技术海报](https://windeurope.org/annual2026/conference/posters/PO511/) · [TECNALIA 项目分工](https://www.tecnalia.com/en/news/a-robotic-system-revolutionises-the-repair-of-wind-blades)

**可行推测。** 巡检图像上的损伤检测与位置标注可用学习，人确认位置并操控贴补机构到位，执行器用几何顺应和传感反馈跟随曲面。AI 的证据落在损伤数据环节，机械贴补本身可独立完成。

### 22. Recorra / Recycleye · 输送带混合废料分拣

**公开。** Recycleye 明确以深度学习识别废料，Recorra 使用视觉识别配合吸取式机械臂将对象送入目标料箱。未见客户现场的控制程序或具体识别版本。 [深度学习用途](https://recycleye.com/solutions/) · [Recorra 现场](https://www.recorra.co.uk/blog/recycleye-smart-sorting-arm-debuts-at-recorra/)

**可行推测。** 相机检测类别和轮廓，结合输送带编码器预测工件经过取料区的时刻，在可达窗口触发吸抓。真空反馈确认抓取，分拣逻辑按类别选落料口。分类难点和机械节拍要分别验收，用预先标注的物体甚至可以独立测试运动控制。

### 23. Kinova Jaco · 用户辅助取物

**公开。** 用户可通过轮椅操纵杆等接口控制机械臂，切换不同控制模式以移动、对准或开关夹爪。无需从产品用途推断抓取由模型执行。 [产品与输入方式](https://assistive.kinovarobotics.com/product/jaco-robotic-arm) · [用户手册](https://assistive.kinovarobotics.com/uploads/EN-UG-007-Jaco-user-guide-R05.pdf#page=15)

**可行推测。** 将操纵杆指令映射为末端速度和方向，通过逆运动学转成关节命令。保留可调速率、空间限制和停止控制。人决定抓哪件、什么时候松手，机械臂负责可达性和动作执行。

### 24. Dextre / Canadarm2 · 空间站舱外维护

**公开。** Dextre 与 Canadarm2 协作，执行标准舱外设备搬运、替换等任务。加拿大航天局记载从地面控制，有些任务与航天员配合。 [Dextre 工作方式](https://www.asc-csa.gc.ca/eng/iss/dextre/about.asp) · [在轨任务](https://www.asc-csa.gc.ca/eng/iss/news-2017.asp)

**可行推测。** 标准抓取接口和固定几何约束允许逐步校准、执行事先检查的轨迹并确认对接。摄像与状态信号让地面人员监督和暂停。技术依赖精确接口和可预测执行，不应从「可独立承担部分舱外作业」推导出学习策略。

## 对闲置双臂的启发

> 先弄清任务里哪一种变化让规则失效，再决定把学习放在哪一步。

一种可验证的桌面方案是让一臂持件、翻面，另一臂拿相机或接触式量具。先用标准夹具和已知几何做测量，记录重复测量的误差和失败后的恢复。若未知零件的识别或摆放变化成为主要失败来源，可先补视觉模型。若同一件软物在抓取后仍会以难以描述的方式变化，再比较学习型动作策略。上述是从案例归纳的工程假设，设备能力和项目选择仍待确认。
