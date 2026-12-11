# 机械臂的真实落地场景 · 2026 年 12 月

[Wiki 首页](../index.md) · [研究前沿](manipulation-frontiers-2026-12.md) · [闲置双臂项目讨论](../discussions/idle-dual-arm.md)

[使用机器学习的案例](learning-based-manipulation-deployments.md) · [全部场景的技术分析](manipulation-deployment-technical-analysis.md)

核验日期 2026-12-10。选取能点名具体工位或运营方的近期案例。公开资料包括运营方公告、财报、企业案例和研究机构的原始报告。采购计划、首批并线、现场试点和日常运营应按各自证据理解。以下是代表案例，未实地复核。

## 仓储物流 · 从混杂货堆取件与装车

- **DHL / Boston Dynamics Stretch｜已商业运营。** 移动底座把视觉引导的机械臂送到集装箱或拖车内。机械臂从码放堆里取纸箱，放到输送线上。DHL 于 2026 年 11 月披露已累计完成 1,000 万次纸箱卸载，计数单位是箱。该统计不等于单机时产，也未给接管频率。 [客户公告](https://www.dhl.com/us-en/home/press/press-archive/2026/dhl-supply-chain-doubles-down-on-digitalization-strategy-pilots-adaptive-robotics-and-ai-orchestration.html) · [设备和任务](https://www.dhl.com/us-en/home/innovation-in-logistics/logistics-trend-radar/indoor-mobile-robots.html)
- **FedEx / Dexterity Mech｜现场扩展验证。** 双臂接收尺寸、重量与到达顺序变化的纸箱，决定放在哪里，尽量装得紧且稳。客户扩大到马里兰州 Hagerstown 枢纽，并在电话会上将高峰至高峰后的周期描述为验证窗口。已到具名运营现场，持续吞吐、人工介入频率和网络复用范围未查到公开实测。 [客户发布](https://newsroom.fedex.com/newsroom/global-english/fedex-and-dexterity-expand-physical-ai-deployment-for-autonomous-trailer-loading-at-hagerstown-hub) · [设备实现](https://dexterity.ai/blog/fedex-hagerstown-physical-ai-deployment) · [客户电话会](https://s21.q4cdn.com/665674268/files/doc_financials/2026/q3/v2/Earnings-Transcript-Q3CY26.pdf#page=3)

## 制造 · 机台上下料、质检与小件装配

- **华天科技南京 / 智元精灵 G2｜首批并线。** 2026 年 12 月 8 日厂商宣布，机器人取放待测料盘、补空盘、搬走测试后料盘。AGV 做转运，既有工厂信息系统参与调度。厂商称覆盖 6 类动作、72 个料口，单摞取放不超过 25 秒。放置不到位时机台报警可触发重放。这是工位范围和节拍口径。报道中的 99.9% 和 99.999% 是提出的要求或目标，未查到相应长期实测。 [《证券日报》报道](https://finance.eastmoney.com/a/202612083950209721.html) · [深圳商报口径核对](https://dcapp.netwin.cn/a/202612/09/s6b1931dce4b03169d5dc3c6d.html)
- **龙旗南昌 / 智元精灵 G2｜质检上下料已现场运行，装配后续并线。** 双臂搬运平板至检测治具并进行上下料，6 月报道具名工厂和 8 台设备的六天公开运行。11 月厂商另宣布承担喇叭 BOX 安装。两个工序的成功率和节拍应独立核对。 [厂商发布](https://www.agibot.com/news/newsroom/agibot-and-longcheer-technology-achieve-60) · [公开运行报道](https://www.shobserver.com/journal/getMobileArticle.htm?id=518123) · [装配进展](https://finance.eastmoney.com/a/202611273941920986.html)
- **STAMIT / UR10｜既有小批量生产。** 协作臂处理 CNC 上下料，生产由此增加第三班。这是多品种、小批量机台照料的成熟参照。机器臂工序要和机台状态与上下游对接。 [供应商客户案例](https://www.universal-robots.com/case-stories/stamit-sro/)

## 食品制造 · 多配方产线定量分配

**Amy’s Kitchen / Chef Robotics｜多个工厂日常运行。** 协作臂加专用餐具，根据输送线上的托盘位置分配食材。供应商案例报告 Santa Rosa 以及 Oregon、Idaho 两地工厂采用，案例吞吐数字为 34 碗/分钟、每天两次换产，未给出对应的单臂节拍。Chef 2026 年 4 月公开累计 1 亿次 servings，按公司口径保留，适用于其客户设施的配餐作业。现场还要处理料源补给、计量误差、换料清洁以及停机。 [Amy’s Kitchen 案例](https://www.chefrobotics.ai/case-studies/amys-kitchen) · [累计工作量](https://www.chefrobotics.ai/post/100-million-servings-and-counting)

## 商业洗衣 · 抓软物、展平、折叠和处理漏抓

- **Henri Wartner / Gobano Station｜客户场地运行。** 2026 年夏起在法国 Argenteuil 的洗衣工厂处理毛巾。双臂工位折叠和堆叠，分步骤确认结果，抓取失败时可以退回起点重试。供应商报告可连续数小时自主，任务成功率 99.5%，一段 18 小时班次的吞吐约为人工的 68%。成功率总试次数未见披露。人员负责补料、维护和机器人无法自己恢复的异常。部署视频在厂商网页，另一个实验室回放有独立标识。 [工位与恢复机制](https://www.gobano.ai/news/autonomous-worker) · [行业媒体报道](https://innovationintextiles.com/henri-wartner-group-automates-towel-folding/)
- **Wäscherei Aschenbrenner / Sewts VELUM｜专用工序。** 在每个工位，一臂从堆中取一条，输送到下一臂；第二臂摆给两只沿导轨运行的夹具，夹具把毛巾展平并送折叠机。FANUC 报告两套工位合计最高约 700 条/小时，衡量的是为折叠机备料。 [FANUC 现场案例](https://www.fanuc.eu/uk-en/case-studies/fanuc-robots-wash-away-inefficiency)

## 农业 · 温室挑成熟果实并采收

**inaho / 商业温室｜生产环境试点。** 视觉按颜色和大小判断成熟度，机械装置采摘小番茄。2026 年 6–8 月在荷兰、比利时各一家商业温室加入日常采收。厂商报告 2025 年荷兰试验单台超过 20 kg/小时、采收率超过 45%，与 2026 年夏季的站点范围分别理解。可持续运行仍受可见果实比例、品种、果损、漏采和温室通道影响。 [厂商早期数据](https://inaho.co/news-en/snack-tomato-robot-update-expands-to-belgium-45-labor-reduction-2026-3) · [2026 年现场追踪](https://www.hortidaily.com/article/9890382/harvest-robot-completes-summer-pilots-at-two-european-growers/)

## 科研 · 自动上样、测量和重新布置实验

- **Argonne RAPID｜实际科研平台。** RAPID-200 用一台 UR5 串联实验设备，项目覆盖能源与材料等方向。Argonne 报告其 RAPID 实验室的一项液流电池材料研究在约五个月完成 6,000 多项实验，总量由机器人、实验设备、软件和研究人员共同产生。 [平台与官方视频](https://www.anl.gov/autonomous-discovery/rapid200-autonomous-lab-for-materials-and-chemistry) · [实际研究记录](https://www.anl.gov/article/autonomous-discoverydriven-argonne-study-inspires-paradigm-shift-in-battery-research)
- **MIT 自动光学台｜研究原型。** 桌面机械臂从组件库取装在带 ArUco 定位标记的支座里的镜片、反射镜，按用户设计搭台。专用电动机构负责细调。作者实际搭建并运行了光学装置，论文应用还包括拆除、换件、搭新实验。官网视频标注 2 倍速。 [论文方法](https://arxiv.org/html/2603.21496v2#S4) · [MIT 报告与视频](https://news.mit.edu/2026/robotic-lab-runs-optics-experiments-on-demand-0917)

## 拆解、危险环境和医疗 · 机械臂扩大人的可达范围

- **Apple Daisy｜专用回收流程。** Apple 2026 年环境报告披露，Daisy 到 2025 年可把 36 款 iPhone 拆成单独部件用于材料回收，且与外部回收伙伴合作收集设备。36 是型号覆盖，报告另述的 Cora 属于其他回收设备。 [Apple 环境报告](https://www.apple.com/environment/pdf/Apple_Environmental_Progress_Report_2026.pdf#page=49)
- **Sellafield RrOBO｜真实设施试点。** 在两处实际核设施手套箱内加装机械臂，由人员远程操控来完成箱内操作并保持密封。价值来自把人员与现场风险隔开。该资料证明工位级可行性。 [运营方与英国 NDA](https://www.gov.uk/government/news/rrobo-world-first-demonstrates-the-future-of-nuclear-clean-up-is-in-safe-hands)
- **Intuitive da Vinci｜成熟人控系统。** 截至 2026 年三季度，厂商财报登记在装约 12,094 套 da Vinci 整个系列系统。da Vinci 5 的新器械把尖端力反馈给医生，手术动作由医生操控。 [三季度报告](https://isrg.intuitive.com/news-releases/news-release-details/intuitive-announces-third-quarter-earnings-6) · [控制界面和力反馈](https://www.intuitive.com/en-us/about-us/newsroom/force-feedback)

## 更多应用场景

- **管道焊接｜工厂实用。** Metropolitan Mechanical Contractors 采用 Novarc SWR，由机械臂带焊枪执行管段环焊，配合工装让工件以可重复的方式运动。厂商案例把产出按折算管径英寸每班衡量，不能换成固定件数。 [Novarc 客户案例](https://www.novarctech.com/resources/case-studies/metropolitan-mechanical-contractors/)
- **民航机翼打磨｜在役机库部署。** International Aerospace Coatings 在实际喷漆机库使用 GrayMatter Scan&Sand 对机翼下表面做涂装前打磨。机械臂要跟随曲面，工作区里也有技师和其他设备。行业报道所列 700 架/年是 IAC 的业务量，未披露机器臂贡献了多少架。 [2026 年 The Robot Report 现场报道](https://machinesitalia.org/sites/default/files/publication_pdf/the-robot-report-robotics-innovation-awards-2026-special-report.pdf#page=21)
- **自动三维全检｜已接入产线。** SHINING 3D 在 FAWE R 集团子公司的汽车空气弹簧线上部署扫描工位。转台与扫描头从不同角度采集点云，与 CAD 对比同轴度、垂直度等，报告与工件绑定。供应商称扫描、处理和出报告约 2 分钟，由离线抽检转为逐件检查。 [RobotScan 现场案例](https://www.shining3d.com/resources-center/case-study/air-spring-automated-3d-inspection-with-shining-3d-robotscan)
- **产品寿命测试｜测试实验室实用。** 波兰 TÜV Rheinland 用 KUKA 搭载测试工具，按程序重复按键盘或开合家具部件，供检测人员评估寿命和性能。收益是工况可重复，也容易换一种产品继续测。 [KUKA 客户案例](https://www.kuka.com/en-de/industries/solutions-database/2020/02/kr-agilus-w-laboratorium-tuv)
- **建筑构件打印｜实际工程交付。** Serendix 用 ABB IRB 6700 在工厂逐层挤出砂浆，制造日本初岛站的主要结构件。工人在现场组装，安装用一晚。该时间属于现场安装，未计入前期打印。 [ABB 客户案例](https://new.abb.com/news/detail/134689/cstmr-abb-robot-helps-serendix-build-japans-first-3d-printed-railway-station)
- **铁路与风机维修｜运营设备及现场验证。** JR 西日本自 2024 年在营业线路维护中使用 ZIZAI，例如给架线支撑件刷漆、处理侵入线路的树枝。2026 年 10 月另公布高空重物辅助单臂和沿线修剪型设备的引入计划与起用月份，公告所列人手降约三成属于目标。风机方向，TECNALIA 与 Aerones 公布地面操控机械臂把补片贴合到叶片曲面，在实际条件下验证。 [JR 西日本在用任务](https://www.westjr.co.jp/press/article/items/251006_00_press_Sodatetucollaboration.pdf#page=2) · [新设备公告](https://www.westjr.co.jp/press/article/2026/10/16/items/261016_00_press_takinoutetsudoujuki.pdf) · [风机验证](https://www.tecnalia.com/en/news/a-robotic-system-revolutionises-the-repair-of-wind-blades)
- **混合废料分拣｜回收厂上线。** 英国 Recorra 的 Recycleye 机械臂用视觉从运动输送带识别纸板、塑料、咖啡杯，再用吸头分到各料箱。运营方报告 35–60 件/分钟的处理能力，仍在优化拾取和回收率。 [Recorra 现场报告](https://www.recorra.co.uk/blog/recycleye-smart-sorting-arm-debuts-at-recorra/)
- **辅助日常生活｜真实用户使用。** 轮椅上的 Kinova Jaco 由用户通过操纵杆等接口控制，可拿水杯、捡掉落物和操作手边开关。2026 年 CHI 的 55 人研究中有 3 名 Jaco 使用者，记录了具体使用经验。样本为质性研究，不能外推为普及率。 [设备说明](https://assistive.kinovarobotics.com/product/jaco-robotic-arm) · [用户研究](https://doi.org/10.1145/3772318.3791867)
- **空间站舱外作业｜在轨实用。** 地面控制人员调度 Dextre 和 Canadarm2 搬取舱外设备、配合更换电池，部分环节与航天员舱外作业衔接。关键价值是节省航天员时间并降低出舱需求。 [加拿大航天局在轨记录](https://www.asc-csa.gc.ca/eng/iss/news-2017.asp)

对桌面双臂来说，可以进一步讨论小件三维测量、自动耐久测试与加工后自检。成熟度、工具速度和传感精度要结合具体设备核实。这些方向和现场表演并行，尚未确定实施项目。

## 与现有双臂课题相关的观察

> 试验看机器人能不能做成一次。实际工作还要看两次人工介入之间，能交付多少合格产出。

按业务目标选件数、质量、一致性、人工介入和故障恢复时间。双臂布局可在工序间接力、用一只臂固定另一只臂操作，或让一只臂备料而另一只臂占用仪器。专用夹具、交接台、可识别托盘和仪器提供的到位反馈，往往决定一个实际任务是否容易自动化。
