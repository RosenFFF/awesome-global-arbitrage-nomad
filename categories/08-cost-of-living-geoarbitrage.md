# 08. 地理购买力套利 (Geoarbitrage)、全球生活成本与宜居指数

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-global-arbitrage-nomad/#cat=cost-of-living-geoarbitrage) · [📥 待补充留空区](../BACKLOG.md)

> 围绕“赚强势货币、在低成本高宜居城市生活”的地理购买力套利（Geoarbitrage）核心范式，系统整合全球城市微观物价（Numbeo / Expatistan / The Earth Awaits）、数字游民综合评分与街区避坑地图（Nomads.com / Hoodmaps）、空间网格宽带与测速数据库（Speedtest Global Index / Ookla Open Data / M-Lab）、实时环境空气质量（IQAir AirVisual / OpenAQ / WAQI）、宏观购买力平价与安全医疗基准（World Bank ICP / GPI / WHO GHED / GHS Index）以及跨时区远程协同开源基础设施。

**本专题统计**：收录 **22** 条精选资源 ｜ GitHub 累计 **62,561** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、地理购买力套利（Geoarbitrage）的底层逻辑与核心信息差
地理购买力套利的本质是**解耦“收入货币区”与“消费物价区”**：通过全球远程工程开发、跨国咨询、SaaS 独立产品或异步协作岗位赚取美元（USD）、欧元（EUR）、瑞士法郎（CHF）等强势货币，同时将日常居住地迁移至非贸易品（房租、餐饮、本地交通、家政服务与基础医疗）具备显著购买力平价（PPP）折价的高宜居城市。

初级实践者最易踩入的认知误区是**盲信单一数据库的城市均价**。事实上，世界银行 ICP 宏观 PPP 反映的是本国居民大宗民生消费篮子，Numbeo 与 Expatistan 反映的是外派及本地中产家庭长租物价，而 Nomads.com（原 Nomad List）测算的则是“短租民宿 + 精品咖啡馆 + 高频西式外食”的游民溢价账单——同一座城市在三套统计口径下的月度真实开销差距可达 **2.0 倍至 3.5 倍**。

### 二、全球典型城市层级费用对比（单人高品质远程生活基准）
- **欧美一线高成本基准区**（旧金山 / 纽约 / 伦敦 / 苏黎世）：月均综合支出约 **4,800 – 7,500 USD**，核心区一居室房租与高昂服务业税费吞噬绝大部分税后现金流。
- **亚太与拉美黄金套利区**（清迈 / 岘港 / 吉隆坡 / 麦德林）：月均综合支出约 **1,100 – 2,000 USD**（含带泳池健身房现代公寓、高频外食与高速光纤），在居住体验升级的前提下，个人净储蓄率可从 15% 跃升至 **60%–75%**。
- **泛欧温和套利与时区友好区**（瓦伦西亚 / 波尔图 / 第比利斯 / 贝尔格莱德）：月均综合支出约 **1,800 – 2,800 USD**，兼顾欧洲/美东工作时区重叠与高品质公共空间。

### 三、实操四大避坑指南
1. **剥离“外籍泡泡街区”溢价**：先用 Hoodmaps 识别游客陷阱区（Tourist Traps）与外籍扎堆炒房区，下沉至紧邻地铁的本地中产安静社区，同等品质租金立降 30%–45%。
2. **穿透网速均值与季节性空气污染**：东南亚及南亚部分低成本城市存在严重季节性烟霾（如清迈 2–4 月烧山季 PM2.5 爆表），务必用 IQAir 与 OpenAQ 核查**全年逐月历史曲线**，并结合 Ookla 空间网格验证目标街区光纤上行带宽。
3. **核算医疗自付与税务红线**：利用 WHO GHED 排查个人医疗自付比例过高的地区并补齐国际商业医疗险，同时严格管理各国 183 天税务居民触发红线。
4. **防范夏令时（DST）跨区错位**：欧美每年两次切换夏令时而亚洲大多数国家不切换，需用 World Time Buddy 全年推演核心会议重叠窗口。

## ⚡ 实操落地路线

1. 第一步：锁定强势货币现金流与经度带——基于远程岗位或独立业务明确收入币种（USD/EUR）及每日必须同步在线的核心重叠窗口（如与欧美团队重叠 3-4 小时），利用 World Time Buddy 划定候选时区经度带。
2. 第二步：宏观购买力与安全医疗底线初筛——结合 World Bank ICP（PPP 价格水平指数）、Global Peace Index（治安和平指数）及 WHO GHED / GHS Index，一票否决高暴力犯罪、恶性通胀及急重症医疗匮乏地区。
3. 第三步：双口径生活成本交叉建模——用 Numbeo、Expatistan 与 The Earth Awaits 测算 6 个月以上本地长租基准预算，同时对照 Nomads.com 的短租游民预算，量化“短租转长租”的折价空间并锚定 ≥50% 的目标储蓄率。
4. 第四步：街区级网速与季节性环境压力测试——通过 Speedtest Global Index 与 Ookla Open Data 空间网格核查目标街区宽带上下行速率与延迟，并用 IQAir（AirVisual）、OpenAQ 及 WAQI 历史日历排查全年逐月 PM2.5 极值（规避烧山季与重污染季）。
5. 第五步：微观街区落位与一个月试住验证——利用 Hoodmaps 避开游客陷阱与高溢价外籍泡沫街区，锁定高性价比本地中产社区；先通过 1 个月短租实测房屋隔音、ISP 晚高峰跨洋网速与周边医疗配套，确认无误后再签署本地长租合约。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["收入锚定: 强势货币远程收入 (USD/EUR/CHF)"] --> B["宏观初筛: World Bank ICP PPP 与 OECD 宜居福祉"]
    B --> C["多维硬指标交叉核验"]
    C --> C1["生活成本双口径: Numbeo (长租) + Expatistan / Nomads (游民)"]
    C --> C2["数字基建穿透: Speedtest Global Index + Ookla 空间网格"]
    C --> C3["环境健康底线: IQAir AirVisual + OpenAQ 季节性 PM2.5"]
    C --> C4["安全与医疗审计: Global Peace Index + WHO GHED"]
    C1 --> D["微观选址与时区排班: Hoodmaps 街区避坑 + World Time Buddy"]
    C2 --> D
    C3 --> D
    C4 --> D
    D --> E["套利闭环: 高品质宜居生活 + 60%以上高储蓄率复利"]
```

## 📚 精选索引表（共 22 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Expatistan**](https://www.expatistan.com) | 全球生活成本与购买力对比 | `Platform` | 必看核心 | —<br><sub>持续活跃更新</sub> | 面向跨国搬迁者与外籍长居人士的众包生活成本计算平台，按饮食、住房、衣物、交通、个人护理与娱乐六大类输出直观的双城百分比价差。<br><sub>💡 围绕外派与跨国移居人群真实消费习惯设计权重，直观给出“目标城市比原居住地便宜/昂贵 X%”的总览结论及分项价差，有效识别进口消费品溢价陷阱。</sub> | `在双城对比页输入现居高收入城市与目标移居城市，重点核查 Housing（住房）与 Personal Care / Food 各项折价率差异。` |
| 2 | [**Global Peace Index (Vision of Humanity)**](https://www.visionofhumanity.org) | 全球治安、安全与医疗数据库 | `Paper/Benchmark` | 必看核心 | —<br><sub>年度权威发布</sub> | 经济与和平研究所（IEP）每年发布的全球和平指数（GPI）官方可视化门户，对全球 163 个独立国家和地区的社会治安、冲突风险与安全稳定性进行权威量化排名。<br><sub>💡 综合暴力犯罪率、凶杀率、政治恐怖指数、社会动荡风险、内外部冲突及警力军事化等 23 项定量与定性指标，客观量化全球 99.7% 人口所在地区的安全水位。</sub> | `在 Vision of Humanity 交互式全球和平地图中核查目标国家总排名及“社会安全与治安（Safety & Security）”…` |
| 3 | [**Hoodmaps**](https://hoodmaps.com) | 城市街区微观画像与选址 | `Tool` | 必看核心 | —<br><sub>持续活跃更新</sub> | 众包驱动的全球城市街区氛围与人群画像热力地图，帮助跨国旅居者穿透宏观城市均价，精准避开游客陷阱与高溢价外籍聚居泡泡。<br><sub>💡 用六种直观色彩分区（游客区、文青区、富人区、大学区、办公区、普通居民区）叠加用户高赞街头标签，一眼看穿城市内部的治安断层与高溢价游客陷阱区。</sub> | `确定目标套利城市后打开对应城市地图（如 hoodmaps.com/bangkok-neighborhood-map），优先在安静宜居且远离…` |
| 4 | [**IQAir (AirVisual)**](https://www.iqair.com) | 全球空气质量与环境健康 | `Platform` | 必看核心 | —<br><sub>实时更新 + 年度全球报告</sub> | 全球领先的实时空气质量监测平台（AirVisual）与年度全球城市 PM2.5 排名发布机构，是评估低成本发展中城市呼吸健康风险的核心工具。<br><sub>💡 融合政府监管监测站、社区低成本传感器与卫星模型，不仅提供实时三维风场污染地图与 AirVisual API，还每年发布权威《全球空气质量报告》揭示城市逐月 PM2.5 均值。</sub> | `查阅目标城市主页的历史月度 PM2.5 分布图（精准规避如清迈 2-4 月烧山烟霾季或德里冬季重污染季），或申请 AirVisual AP…` |
| 5 | [**Nomad List (Nomads.com)**](https://nomads.com) | 数字游民与宜居城市综合评分 | `Platform` | 必看核心 | —<br><sub>持续活跃更新</sub> | 全球数字游民与远程工作者旗舰级城市选址决策平台（现主域名整合为 nomads.com），聚合游民月度预算、实测 Wi-Fi 速率、安全、气候、空气质量与社区打卡热度。<br><sub>💡 针对“短租公寓 + 共享办公/咖啡馆 + 高频外食”的数字游民真实消费结构建模，集成实时气温湿度、体感舒适度、LGBTQ+ 友好度、女性独行安全度与会员实时驻留趋势。</sub> | `在首页按月度预算上限（如 <$2,000/mo）、最低网速（如 >30 Mbps）、空气质量与各大洲时区组合筛选器动态过滤全球候选旅居城市。` |
| 6 | [**Numbeo**](https://www.numbeo.com) | 全球生活成本与购买力对比 | `Platform` | 必看核心 | —<br><sub>持续活跃更新 (月度/季度指数发布)</sub> | 全球规模最大的众包城市生活成本与生活质量结构化数据库，提供细颗粒度商品服务单价、长租房价租金比、本地购买力指数及治安医疗多维对比。<br><sub>💡 覆盖全球上万座城市的餐饮、市场零售、交通、公用事业、市中心与郊区房租明细，内置双城购买力等效薪资换算器及犯罪率、医疗满意度、污染与交通通勤子指数。</sub> | `访问官网 Cost of Living Comparison 模块输入基准城市与目标城市（如 San Francisco vs Chian…` |
| 7 | [**Speedtest Global Index**](https://www.speedtest.net/global-index) | 全球网速与数字基建数据库 | `Data/API` | 必看核心 | —<br><sub>按月持续更新</sub> | Ookla 基于全球数亿次真实用户测速按月发布的全球固定宽带与移动网络上下行网速、延迟及抖动权威排行榜。<br><sub>💡 分别展示固定宽带（Fixed Broadband）与移动网络（Mobile）的国家及重点城市级中位数速率排名，直观反映目的地光纤入户普及度与跨国远程会议稳定性。</sub> | `在选址前查阅目标国家及具体城市（City Rankings）的固定宽带中位数下载/上传速率与延迟，淘汰上行带宽不足以支撑高清视频协作的地区。` |
| 8 | [**World Bank International Comparison Program (ICP - PPP)**](https://www.worldbank.org/en/programs/icp) | 宏观购买力平价 (PPP) 与宜居基准 | `Official Portal` | 必看核心 | —<br><sub>权威官方持续维护 (最新ICP周期数据…</sub> | 世界银行主持的全球最大规模跨国价格统计工程，覆盖近 200 个经济体，发布权威购买力平价（PPP）与价格水平指数（PLI）宏观基准。<br><sub>💡 消除单纯按外汇市场汇率折算的价格扭曲，提供食品、住房租金、医疗保健、教育、交通通信等细分消费篮子的官方价格水平指数（Price Level Index, PLI）。</sub> | `访问 ICP Data Portal 下载各国家庭最终消费支出（Actual Individual Consumption）的 PPP 转…` |
| 9 | [**World Time Buddy**](https://www.worldtimebuddy.com) | 全球时区对比与跨国远程协同 | `Tool` | 必看核心 | —<br><sub>持续活跃</sub> | 跨国远程团队与数字游民标杆级可视化时区对齐工具，支持多城市水平时间轴对比、工作时间重叠窗口高亮与夏令时自动校准。<br><sub>💡 采用多城市并排水平小时网格与色彩高亮机制，直观标出跨洲办公的黄金重叠时段（Overlap），并自动处理欧美与亚太不同步的夏令时（DST）跳变日期。</sub> | `添加雇主/客户所在时区（如 San Francisco / London）与候选旅居城市（如 Lisbon / Kuala Lumpur…` |
| 10 | [**Awesome Remote Job**](https://github.com/lukasz-madon/awesome-remote-job) | 强势货币远程收入与游民生态 | `Awesome List` | 强烈推荐 | ⭐ 56.8k<br><sub>2026-09-21</sub> | GitHub 超 56k Star 的全球远程工作生态权威精选清单，系统收录发放美元/欧元强势货币薪资的远程招聘渠道、全球异步协作企业名录及跨国税务法务工具。<br><sub>💡 地理购买力套利的“强势货币收入端”核心弹药库，汇总支持 Work-from-Anywhere（全球不限地域同薪或高基准美元定薪）的科技企业清单、跨国代雇主（EOR）合规发薪与远程协作工具栈。</sub> | `优先筛选清单中标注全球异步（Async-first）与不限国籍驻地的远程职位板及全球远程企业名录，建立稳定的美元/欧元现金流以打通套利闭环。` |
| 11 | [**Ookla Open Data**](https://github.com/teamookla/ookla-open-data) | 全球网速与数字基建数据库 | `GitHub Repo` | 强烈推荐 | ⭐ 329<br><sub>2026-04-16</sub> | Ookla 官方开源的全球固定宽带与蜂窝网络季度空间网格（Spatial Tiles）性能数据集与示例代码仓库，支持下钻至街区级精度评估网络质量。<br><sub>💡 以 Web Mercator 空间网格（约 610m × 610m 精度）聚合全球每季度的固定与移动网络平均下载/上传速率、延迟及样本量，提供 Parquet 与 Shapefile 格式…</sub> | `通过仓库提供的 AWS S3 公共桶路径（s3://ookla-open-data/）结合 GeoPandas、DuckDB 或 QGIS…` |
| 12 | [**OpenAQ Official Python SDK**](https://github.com/openaq/openaq-python) | 全球空气质量与环境健康 | `GitHub Repo` | 强烈推荐 | ⭐ 26<br><sub>2026-12-23</sub> | 非营利开源全球空气质量数据聚合平台 OpenAQ 的官方 Python 客户端库，支持编程化检索全球数万个监测站点的实时与历史污染物浓度数据。<br><sub>💡 对接全球上百个国家和地区的政府级与科研级空气监测站原始测量流（PM2.5、PM10、O3、NO2、SO2、CO），替代老旧废弃第三方封装，原生支持现代类型注解与同步/异步查询。</sub> | `执行 pip install openaq 安装官方 SDK，注册免费 OpenAQ API Key 后按地理经纬度半径批量拉取候选旅居城…` |
| 13 | [**Livingcost.org**](https://livingcost.org) | 全球生活成本与购买力对比 | `Platform` | 强烈推荐 | —<br><sub>持续活跃更新</sub> | 覆盖全球九千余座城市的众包与统计融合型生活成本数据库，提供单人及四口之家月度开支、税后本地薪资与宜居排名对比。<br><sub>💡 覆盖 197 个国家、9000+ 座中小城市的长尾样本，同步展示税后平均薪资能够覆盖多少个月的本地生活支出，适合挖掘尚未被游客炒热的第二梯队高性价比城市。</sub> | `用于交叉验证 Numbeo 样本较少的中小城市物价，并通过 Best Places to Live 榜单横向对比生活成本与人类自由度/宜居…` |
| 14 | [**OECD Better Life Index**](https://www.oecdbetterlifeindex.org) | 宏观购买力平价 (PPP) 与宜居基准 | `Official Portal` | 强烈推荐 | —<br><sub>官方权威基准门户</sub> | 经合组织（OECD）发布的交互式国家宜居与民生福祉评估门户，从住房、收入、环境、医疗、治安、工作生活平衡等 11 个维度超越单一 GDP 衡量宜居度。<br><sub>💡 支持用户根据个人偏好自由调节 11 个宜居维度的权重（如把“安全”、“环境”与“工作生活平衡”调至最高），动态生成个性化的跨国福祉排名。</sub> | `通过交互式花瓣图自定义各项宜居指标权重，对比欧洲、美洲与亚太发达及新兴成员国的综合生活品质底线。` |
| 15 | [**The Earth Awaits**](https://theearthawaits.com) | 全球生活成本与购买力对比 | `Tool` | 强烈推荐 | —<br><sub>持续活跃</sub> | 交互式跨国移居与FIRE（财务自由提前退休）生活成本预算筛选器，支持按家庭规模、住房标准与消费风格反向检索全球符合预算的宜居城市。<br><sub>💡 支持自定义家庭人口数（单人/伴侣/带娃家庭）、居住档次（市中心一居室/郊区三居室）与消费丰俭度（节俭/标准/宽裕），并叠加犯罪指数、污染度与机场连通性过滤。</sub> | `设置月度美元预算上限、家庭结构与生活方式偏好，一键生成全球范围内符合生活品质底线的可负担城市清单。` |
| 16 | [**WHO Global Health Expenditure Database (GHED)**](https://apps.who.int/nha/database) | 全球治安、安全与医疗数据库 | `Official Portal` | 强烈推荐 | —<br><sub>WHO 官方持续更新</sub> | 世界卫生组织（WHO）官方维护的全球医疗卫生支出数据库，涵盖近 200 个国家与地区的医疗总投入、政府医保覆盖度及家庭个人自付比例可比数据。<br><sub>💡 精确揭示各国按购买力平价（PPP）计算的真实人均医疗投入，以及居民看病个人自付比例（Out-of-pocket expenditure），防止移居至低物价但突发大病致贫的高自付风险国家。</sub> | `在 GHED 门户检索候选国家的人均医疗卫生支出（PPP 美元）及家庭自付占比指标，据此决定是否需额外配置高额国际商业医疗及紧急医疗转运保…` |
| 17 | [**World Air Quality Index (WAQI / AQICN)**](https://aqicn.org) | 全球空气质量与环境健康 | `Data/API` | 强烈推荐 | —<br><sub>实时更新</sub> | 非营利世界空气质量指数项目官方门户与免费实时 API 平台，提供细粒度城市街道级 AQI 监测、历史跨年污染热力日历与气象关联数据。<br><sub>💡 覆盖全球 130+ 个国家的数万个地面站点，提供极其简洁的免费 JSON 数据接口与历史每日 AQI 日历热力图，非常适合快速复盘某座城市过去 5-10 年的空气优良天数占比。</sub> | `访问目标城市站点页下载历史 CSV 空气质量日历，或申请免费 Token 调用 api.waqi.info/feed/:city/ 实时获…` |
| 18 | [**Spacetime**](https://github.com/spencermountain/spacetime) | 全球时区对比与跨国远程协同 | `GitHub Repo` | 进阶扩展 | ⭐ 4.10k<br><sub>2026-12-28</sub> | 零外部依赖的轻量级 JavaScript/TypeScript 全球时区计算与夏令时引擎，内置完整半球与夏令时规则，适合构建跨国游民排班与时区对比应用。<br><sub>💡 无需依赖臃肿的系统环境即可在前端或服务端执行跨时区时间加减、夏令时状态检测、昼夜作息判断及多城市当前办公状态对比，API 极其优雅直观。</sub> | `执行 npm install spacetime，在自研数字游民仪表盘或跨时区日程工具中调用 s.goto('Asia/Bangkok')…` |
| 19 | [**Timezone Boundary Builder**](https://github.com/evansiroky/timezone-boundary-builder) | 全球时区对比与跨国远程协同 | `GitHub Repo` | 进阶扩展 | ⭐ 1.14k<br><sub>2026-11-01</sub> | 从 OpenStreetMap 提取并构建全球精确地理时区多边形边界（输出 GeoJSON 与 Shapefile）的核心开源项目，是空间地理套利地图的底层时区数据源。<br><sub>💡 基于 OpenStreetMap 实时维护全球陆地与领海的 IANA 时区精确地理边界，解决了夏令时政策在省州乃至县市级行政边界不一致的空间查询难题。</sub> | `从 GitHub Releases 直接下载最新编译好的 timezones.geojson.zip，导入自建地理套利地图引擎实现“任意经…` |
| 20 | [**Measurement Lab NDT Server (M-Lab)**](https://github.com/m-lab/ndt-server) | 全球网速与数字基建数据库 | `GitHub Repo` | 进阶扩展 | ⭐ 140<br><sub>2026-12-26</sub> | 全球开源互联网性能测量联盟 Measurement Lab 的核心网络诊断测试（NDT5/NDT7）服务端仓库，支撑全球跨国链路吞吐量、丢包与拥塞开放数据体系。<br><sub>💡 由学术机构与 Google 等共同支持的开放互联网测量基础设施，所有全球历史测速数据均无偿公开于 Google BigQuery 公共数据集，零商业黑盒偏见。</sub> | `可部署本地 NDT7 测速客户端检测长租房跨洋链路吞吐量，或通过 M-Lab BigQuery 公共表查询目标国家不同运营商（ISP）的晚…` |
| 21 | [**Numbeo Cost of Living Scraper & Local API**](https://github.com/Phernando82/numbeo_api_cost_of_living) | 全球生活成本与购买力对比 | `GitHub Repo` | 进阶扩展 | ⭐ 21<br><sub>2026-06-03</sub> | 基于 Python、Scrapy、SQLAlchemy 与 Flask 构建的开源生活成本采集与本地 REST API 服务，用于自建城市物价量化分析管线。<br><sub>💡 针对 Numbeo 官方 API 商业收费门槛较高的问题，提供基于 Scrapy 抓取管道、关系型数据库持久化与本地 RESTful API 封装的完整工程参考架构。</sub> | `克隆仓库后配置 Python 虚拟环境与 SQLAlchemy 数据库连接，按需运行爬虫采集指定候选城市列表并通过本地 Flask 端点供…` |
| 22 | [**Global Health Security Index (GHS Index)**](https://www.ghsindex.org) | 全球治安、安全与医疗数据库 | `Paper/Benchmark` | 进阶扩展 | —<br><sub>国际权威评估基准</sub> | 覆盖全球 195 个国家的公共卫生安全与医疗体系容量评估基准，系统量化各国医疗基础设施质量、临床救治能力与传染病防控韧性。<br><sub>💡 由核威胁倡议组织（NTI）与约翰斯·霍普金斯大学卫生安全中心联合研发，深度评估各国医院床位承载力、医护人员密度、药品供应链与跨境公共卫生危机应对韧性。</sub> | `在长居选址尽调阶段查阅目标国在“Health System（医疗系统可及性与质量）”维度的分项得分，与商业生活成本平台的主观医疗评分交叉印…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 全球数字游民签证（Digital Nomad Visa）与属地免税政策动态演进：重点追踪西班牙、葡萄牙、泰国（DTV 签证）、马来西亚（DE Rantau）、日本等国居留门槛与 183 天税务居民全球征税豁免细则的变化。
- [ ] 低轨卫星互联网（Starlink Roam / Direct-to-Cell）对偏远高宜居地带的套利解锁：打破传统固网光纤覆盖限制，使海岛、高山及超低生活成本乡村地区具备稳定低延迟跨国音视频办公能力。
- [ ] AI 驱动的多维动态候鸟迁徙引擎：融合实时汇率波动、机票价格、季节性 AQI 历史预测、短租月度折扣与免签停留天数限制的自动化跨国生活组合优化 Agent。
- [ ] 新兴城市“数字游民绅士化（Nomad Gentrification）”监管反噬：持续监测里斯本、墨西哥城、巴厘岛、清迈等热门套利地因外籍高薪远程人群涌入引发的本地房租暴涨与短租限令。
- [ ] 跨境多币种金融基建与链上稳定币合规化：追踪多币种账户（如 Wise / Revolut）结汇损耗压缩、USDC/USDT 消费卡合规演进以及 CRS 税务信息交换对跨国资金流转成本的影响。
- [ ] 气候变化下的全球宜居度重定价：在极端热浪与跨境季节性烟霾常态化背景下，高海拔温带低成本城市（如拉美高原城市、外高加索及巴尔干半岛）的长期宜居溢价上升趋势。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
