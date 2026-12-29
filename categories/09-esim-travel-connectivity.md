# 09. 全球漫游 eSIM 比价、海外实体号保号、全球医保与差旅工具

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-global-arbitrage-nomad/#cat=esim-travel-connectivity) · [📥 待补充留空区](../BACKLOG.md)

> 面向跨境业务、数字游民与高频国际差旅的通信与保障基础设施全景库：涵盖 eSIMDB/MobiMatter 全球流量实时比价与 Roamless 按量漫游套利、开源 lpac/EasyLPAC 实体 eUICC 写卡破局方案、英国 Giffgaff 与美国 Tello 低成本原生号合规保号接码、SafetyWing/Genki 全球弹性医疗保险，以及 FlightConnections、Seats.aero 与 IATA Timatic 航线签证核验工具链。

**本专题统计**：收录 **20** 条精选资源 ｜ GitHub 累计 **35,478** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、漫游流量信息差与无 eSIM 硬件破局
传统运营商国际漫游日包普遍高达 25~30 元/天（约 $4/GB），而借助 **eSIMDB** 与 **MobiMatter** 实时比价引擎直采区域套餐（如 **RedteaGO**、Sparks），可将跨国流量成本压缩 60%~85%（低至 $0.8~$1.8/GB），或用 **Airalo** 覆盖 200+ 国家。高频跨国跳岛可选用 **Roamless** 单一全球 eSIM，按量扣费且余额永不过期。漫游 eSIM 天然提供境外原生移动出口 IP，风控信任度远超机房代理。针对无内置 eSIM 的国行手机，仅需可插拔 eUICC 实体卡配合开源 **lpac / EasyLPAC** 桌面读卡写卡工具即可零门槛破局。

### 二、海外原生号码低成本保号与接码风控
海外银行（Mercury/Chase/HSBC）、券商及主流 AI 平台普遍拦截 VoIP 虚拟号段。高性价比合规基建首选“英美双原生保号组合”：
- **英国 Giffgaff（0 月租）**：全球免费收短信，每 180 天发 1 条短信（约 £0.30）即可永久保号，年均成本不足 ¥6；需注意其在英国境外不支持 Wi-Fi Calling，海外依赖蜂窝漫游收信。
- **美国 Tello vs Ultra PayGo**：**Tello** 最低 $5/月（无流量纯通话短信），属 T-Mobile 原生号段，配置 E911 与 **Wi-Fi Calling** 后可在全球零漫游费收发美国银行 2FA 验证码；而 **Ultra Mobile PayGo**（$3/月）首次启用 Wi-Fi Calling 强依赖美国本土基站握手，境外直开极易失败。多张实体卡异地留守可搭配安卓开源 **SmsForwarder** 自动加密转发验证码。

### 三、全球游民医保与航线入境避坑
长期旅居切忌误买单次短途旅游险。**SafetyWing** 支持出发后按 28 天弹性订阅，覆盖突发急诊与延误；**Genki**（Explorer/Native）提供 0 免赔额选项及长期全球健康险。出行前先用 **FlightConnections** 规划直飞与转机路线，借 **Seats.aero** 监控里程商务舱余票，并在 **IATA Travel Centre**（直连航司柜台 **Timatic** 库）核验过境免签与护照有效期，规避拒载风险。

## ⚡ 实操落地路线

1. 步骤 1【终端硬件就绪】：确认主力机支持原生 eSIM；若使用国行双物理卡槽手机，购入可插拔 eUICC 实体芯片卡与 PC/SC 读卡器，安装开源 EasyLPAC / lpac 建立写卡环境。
2. 步骤 2【海外原生号构建】：申请英国 Giffgaff 开启 0 月租保号（设每 150 天日历提醒发短信），在线开通美国 Tello $5/月无流量套餐并配置 E911 地址与 Wi-Fi Calling；留守实体卡接入备用安卓机运行 SmsForwarder 转发验证码。
3. 步骤 3【航线与入境核验】：利用 FlightConnections 排查全球直飞或第五航权中转节点，配合 Seats.aero 检索常旅客里程余票，并在出票前通过 IATA Travel Centre (Timatic) 校验签证与过境免签（TWOV）合规性。
4. 步骤 4【漫游流量按需直采】：出发前在 eSIMDB 或 MobiMatter 按 $/GB 筛选目的地高性价比流量包（如 RedteaGO），高频跨多国行程激活一张 Roamless 全球按量永不过期 eSIM 作为主副卡无缝备份。
5. 步骤 5【全球医保与足迹归档】：按旅居周期订阅 SafetyWing（短期突发保障）或 Genki Explorer/Native（0 免赔额/长期国际健康险），避开 Level 4 免责高危区，并用自托管 AirTrail 记录飞行里程与税务居留天数。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph S1["1. 航线里程与入境合规"]
        A1["FlightConnections 直飞航线图"] --> A2["Seats.aero 里程票监控"]
        A2 --> A3["IATA Timatic 官方签证核验"]
    end
    subgraph S2["2. 全球漫游流量套利"]
        B1["eSIMDB / MobiMatter 实时比价"] --> B2["Airalo / RedteaGO / Roamless"]
        B2 --> B3["内置 eSIM 或 EasyLPAC 实体写卡"]
    end
    subgraph S3["3. 海外原生号保号接码"]
        C1["英国 Giffgaff (0月租保号)"] --> C3["银行开户与 SaaS 合规 2FA"]
        C2["美国 Tello ($5/月 Wi-Fi Calling)"] --> C3
        C3 --> C4["SmsForwarder 多卡远程转发"]
    end
    subgraph S4["4. 游民全球医疗保障"]
        D1["SafetyWing (28天弹性订阅)"] --> D2["全球急诊与差旅风控闭环"]
        D3["Genki (Explorer / Native 医保)"] --> D2
    end
    S1 --> S2 --> S3 --> S4
```

## 📚 精选索引表（共 20 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**lpac**](https://github.com/estkme-group/lpac) | 开源 eUICC 写卡与通信管理 | `GitHub Repo` | 必看核心 | ⭐ 781<br><sub>2026-12-27</sub> | 开源跨平台 C 语言 Local Profile Assistant (LPA) 核心引擎，是让无内置 eSIM 手机通过可插拔实体芯片使用全球 eSIM 的底层技术基石。<br><sub>💡 完整兼容 GSMA SGP.22 v2.2.2 协议，基于 C 语言构建且跨平台轻量无依赖，支持通过 PC/SC 智能卡读卡器、AT 指令或蜂窝模组直接对物理 eUICC 芯片执行下载、启…</sub> | `克隆仓库编译或下载预编译二进制文件，连接插入了可编程 eUICC 卡（如 ESTK.me、9eSIM）的 USB CCID 读卡器执行命令…` |
| 2 | [**Airalo**](https://www.airalo.com/) | 全球 eSIM 比价与流量平台 | `Platform` | 必看核心 | —<br><sub>Active (2026)</sub> | 全球用户量与覆盖面最广的头部消费级 eSIM 商城及企业级漫游分发 API 平台，适合作为陌生国家落地的稳健兜底方案。<br><sub>💡 覆盖全球 200+ 国家和地区，拥有极佳的 App 交互体验、多国区域卡（Discover Global 含短信通话选项）以及面向企业差旅与开发者集成分发的 Airalo Partner…</sub> | `下载 Airalo 官方 App 在线直接下发 eSIM Profile，企业与出海开发者可申请 Partner API 批量自动化签发全…` |
| 3 | [**eSIMDB**](https://esimdb.com/) | 全球 eSIM 比价与流量平台 | `Platform` | 必看核心 | —<br><sub>Active (2026)</sub> | 全球规模最大、数据更新最及时的旅游与跨境漫游 eSIM 实时比价搜索引擎，消除运营商漫游与零售渠道的巨额信息差。<br><sub>💡 聚合全球超过 70 家主流与小众 eSIM 供应商的数万个套餐，支持按国家/地区、流量大小、有效天数、每 GB 单价及优惠码进行毫秒级横向筛选对比。</sub> | `浏览器直接访问 https://esimdb.com/ ，输入目的地国家并按 $/GB 排序，注意查看套餐是否支持热点共享（Hotspot…` |
| 4 | [**FlightConnections**](https://www.flightconnections.com/) | 航线规划、里程与开源差旅工具 | `Tool` | 必看核心 | —<br><sub>Active (2026)</sub> | 全球商业客运直飞航线图与航司时刻表可视化检索神器，是规划多国串联差旅、小众中转及里程票路由的核心底座。<br><sub>💡 在交互式全球地图上一键呈现任意机场的所有直飞目的地、执飞航司、每周排班日历、执飞机型，并支持按三大航空联盟（星空联盟、寰宇一家、天合联盟）过滤以设计高性价比里程兑换与第五航权中转路线。</sub> | `Web 端免费使用基础全球直飞航线图与航司班期查询，高频里程玩家可订阅 Pro 解锁联盟/舱位与机型高级筛选器。` |
| 5 | [**Genki (全球数字游民健康保险)**](https://genki.world/) | 全球游民医保与安全合规 | `Platform` | 必看核心 | —<br><sub>Active (2026)</sub> | 专为全球数字游民、远程工作者与长期旅居者设计的德国背景高品质国际医疗与急诊保险方案。<br><sub>💡 由德国保险科技团队联合安联（Allianz Partners）等顶级承保方打造：Genki Explorer 支持按月随时取消、可选 0 免赔额且不设常规医疗保额硬顶上限（适合中长期游民）…</sub> | `在 genki.world 根据旅居时长选择 Explorer（最长保 2 年、按月付）或 Native（长期全面医保），住院支持全球医院…` |
| 6 | [**Giffgaff (英国 0 月租保号卡)**](https://www.giffgaff.com/) | 海外号码合规保号与接码 | `Platform` | 必看核心 | —<br><sub>Active (2026)</sub> | 英国 O2 网络旗下的零月租海外原生手机号保号标杆方案，年均保号成本不足 6 元人民币，广泛用于跨境金融与海外平台合规接码。<br><sub>💡 无需购买月度套餐即可长期持有英国 +44 原生移动手机号；全球漫游免费收短信，每 180 天发一条短信（£0.30）或产生任意扣费即可保号；支持免费邮寄实体 SIM 卡至全球及 App 内…</sub> | `官网申请免费平邮实体卡或下载 giffgaff App 直接激活，首充 £10 激活号码（切勿勾选自动续费套餐，选择 Pay As You…` |
| 7 | [**IATA Travel Centre (Timatic 官方门户)**](https://www.iatatravelcentre.com/) | 全球游民医保与安全合规 | `Official Portal` | 必看核心 | —<br><sub>Official Standard</sub> | 国际航空运输协会（IATA）面向公众免费开放的权威护照、签证与过境转机合规核验官方通道，彻底杜绝因签证规则误判导致的机场拒载。<br><sub>💡 底层直接对接全球几乎所有航空公司值机柜台与边检放行所依据的 IATA Timatic 实时规则库，精准判定免签、电子签（eVisa/ETA）、过境免签（TWOV）、护照剩余有效期及黄热病疫…</sub> | `免费访问官网输入国籍、居住国、出发地、中转经停机场及目的地，即可生成与航司值机柜台完全一致的官方入境合规核验报告。` |
| 8 | [**SafetyWing (Nomad Insurance)**](https://safetywing.com/) | 全球游民医保与安全合规 | `Platform` | 必看核心 | —<br><sub>Active (2026)</sub> | 全球数字游民与分布式远程团队普及率最高的按月弹性订阅制跨境旅行医疗保险平台。<br><sub>💡 打破传统旅游险“必须在出发前从母国购买”的限制，支持人在海外随时在线投保生效，按每 28 天自动扣费订阅且随时可停，覆盖全球 180+ 国家突发伤病住院、紧急医疗转运、行李丢失及有限天数的…</sub> | `官网选择 Nomad Insurance Essential（突发医疗与旅行险）或 Complete（全面健康险），按年龄段与是否包含美国…` |
| 9 | [**Tello Mobile (美国 $5/月原生保号)**](https://tello.com/) | 海外号码合规保号与接码 | `Platform` | 必看核心 | —<br><sub>Active (2026)</sub> | 依托美国 T-Mobile 网络的高自由度 MVNO 运营商，提供非 VoIP 的美国原生实体移动号段与丝滑的全球 Wi-Fi Calling 体验。<br><sub>💡 支持海外在线直接购买并扫码激活 eSIM（建议搭配合规 E911 地址配置），自定义最低 $5/月套餐（No Data + 100 分钟通话 + 免费无限短信），开启 Wi-Fi Call…</sub> | `在 Tello 官网 Build Your Own Plan 选择无流量 + 100 分钟（$5/月），下载 eSIM 并在账户后台填写美…` |
| 10 | [**SmsForwarder (安卓开源短信转发器)**](https://github.com/pppscn/SmsForwarder) | 海外号码合规保号与接码 | `GitHub Repo` | 强烈推荐 | ⭐ 29.9k<br><sub>2026-12-29</sub> | 高人气开源 Android 短信、来电与应用通知自动转发工具，完美解决多张海外实体保号卡异地值守与团队共享接码刚需。<br><sub>💡 支持按卡槽、发件人正则与关键词精准过滤规则，将海外实体保号卡收到的银行 OTP 验证码与未接来电实时加密推送至 Telegram Bot、飞书、钉钉、企业微信、Bark、邮箱或自定义 We…</sub> | `在留守家中的双卡备用 Android 手机上安装 GitHub Release APK，关闭系统电池优化并配置自启动与 Telegram/…` |
| 11 | [**EasyLPAC**](https://github.com/creamlike1024/EasyLPAC) | 开源 eUICC 写卡与通信管理 | `GitHub Repo` | 强烈推荐 | ⭐ 859<br><sub>2026-12-07</sub> | 基于 lpac 打造的 Windows / macOS / Linux 跨平台图形化 eSIM 桌面管理工具，大幅降低无 eSIM 国行手机写入海外 eSIM 的操作门槛。<br><sub>💡 内置 libeuicc 核心库，支持直接导入 eSIM 二维码图片或粘贴 LPA 激活码字符串，可视化查看芯片剩余容量（NVRAM）、一键切换激活的运营商配置并自动发送运营商通知。</sub> | `从 GitHub Releases 下载对应系统的安装包，配合十几元的标准 PC/SC 智能卡读卡器在电脑端写好 eSIM 后插回任意国行…` |
| 12 | [**MobiMatter**](https://mobimatter.com/) | 全球 eSIM 比价与流量平台 | `Platform` | 强烈推荐 | —<br><sub>Active (2026)</sub> | 集比价与直购返现于一体的跨境漫游 eSIM 交易市场，在跨洲多国共享长周期流量包上具备显著价格优势。<br><sub>💡 不仅提供多供应商比价，还直接集成一站式购买、订单管理与高达 10% 的积分返现机制，其聚合的 Sparks 与 3HK 欧美亚多国通用包性价比极高。</sub> | `通过 Web 端或 iOS/Android App 选购区域套餐，下单后直接获取二维码或一键安装至支持 eSIM 的设备。` |
| 13 | [**RedteaGO (红茶移动 eSIM)**](https://redteago.com/) | 全球 eSIM 比价与流量平台 | `Platform` | 强烈推荐 | —<br><sub>Active (2026)</sub> | 红茶移动旗下的高性价比全球漫游 eSIM 服务商，对中文跨境差旅用户支付友好且亚欧短途流量单价极低。<br><sub>💡 深耕底层 eSIM 连接技术，亚太及欧美热门目的地资费极具竞争力，原生支持微信/支付宝/海外信用卡结算并提供清晰的中文客服支持。</sub> | `访问官网或下载 RedteaGO App 选购目的地流量包，亦支持配合可插拔实体 eUICC 写卡器写入国行双卡手机使用。` |
| 14 | [**Seats.aero**](https://seats.aero/) | 航线规划、里程与开源差旅工具 | `Tool` | 强烈推荐 | —<br><sub>Active (2026)</sub> | 全球常旅客里程票与国际商务/头等舱余票高速搜索引擎，帮助跨境商务人士以极低积分成本锁定洲际高舱位机票。<br><sub>💡 支持“大区域对大区域（如北美/欧洲至东亚）”整年跨度的里程余票闪电检索，覆盖加航 Aeroplan、美联航、法荷航、阿拉斯加、澳航等近 20 家主流常旅客计划，并提供余票放出邮件/短信告警…</sub> | `在官网免费检索近期 60 天内的全球航司里程放票库存，或使用 Pro 版监控远期 365 天洲际两舱（商务/头等舱）临期放票机会。` |
| 15 | [**Ultra Mobile PayGo (美国 $3/月保号卡)**](https://www.ultramobile.com/paygo/) | 海外号码合规保号与接码 | `Platform` | 强烈推荐 | —<br><sub>Active (2026)</sub> | 经典的 $3/月超低月租美国原生实体手机卡保号方案，适合长期留存用于美国银行、税务及证券账户验证码接收。<br><sub>💡 仅 $3/月即包含 100 分钟美国通话、100 条短信及 100MB 流量，属于美国 T-Mobile 原生实体号段，通过所有严苛金融机构的实名风控校验；需注意首次启用 Wi-Fi Ca…</sub> | `购买专属紫卡（Ultra Mobile PayGo 实体卡），激活后在设置中配置 E911 地址并开启 Wi-Fi Calling，保持账…` |
| 16 | [**fast-flights (AWeirdDev/flights)**](https://github.com/AWeirdDev/flights) | 航线规划、里程与开源差旅工具 | `Data/API` | 前沿追踪 | ⭐ 2.15k<br><sub>2026-11-15</sub> | 基于 Protobuf 协议封装的高性能开源 Google Flights Python 数据抓取与机票实时查价 SDK，适合构建自动化差旅价格监控机器人。<br><sub>💡 基于底层 Protobuf 请求编码直接获取实时航班时刻、舱位价格与历史价格高低评估，无需启动沉重的无头浏览器（Playwright/Selenium）即可高并发嵌入自定义机票比价监控脚本…</sub> | `通过 pip install fast-flights 安装 Python 库，调用 get_flights() 接口传入出发到达机场 I…` |
| 17 | [**AirTrail**](https://github.com/johanohly/AirTrail) | 航线规划、里程与开源差旅工具 | `GitHub Repo` | 前沿追踪 | ⭐ 1.81k<br><sub>2026-12-26</sub> | 现代化开源自托管个人航班追踪与跨国差旅足迹统计系统，原生集成 Model Context Protocol (MCP) 远程服务端点。<br><sub>💡 支持导入 Flightradar24 / App in the Air / Jetlovers 历史航程数据，提供全球飞行航线 3D/2D 地图、国家足迹与税务居留天数统计，并原生内置远程…</sub> | `通过 Docker Compose 一键自托管部署（docker compose up -d），在后台生成 API Key 或通过 OAu…` |
| 18 | [**Roamless**](https://roamless.com/) | 全球 eSIM 比价与流量平台 | `Platform` | 前沿追踪 | —<br><sub>Active (2026)</sub> | 采用“单一全球 eSIM + 余额永不过期（Pay-as-you-go）”模式的创新漫游平台，彻底解决多国中转频繁换卡与流量浪费痛点。<br><sub>💡 颠覆传统“一国一卡、到期作废”模式，全自动接入全球 180+ 国家本地运营商网络，账户充值余额永不过期，App 内还集成低资费国际直拨语音电话功能。</sub> | `注册后仅需在手机中安装唯一一张全球通用 eSIM，充入任意金额即可在全球落地秒连，按实际消耗 MB 扣费。` |
| 19 | [**Rome2Rio**](https://www.rome2rio.com/) | 航线规划、里程与开源差旅工具 | `Tool` | 进阶扩展 | —<br><sub>Active (2026)</sub> | 全球多式联运点对点交通路由搜索引擎，无缝串联飞机、跨国高铁、城际大巴、轮渡与自驾路线对比。<br><sub>💡 整合全球超过 160 个国家的 5000+ 家铁路、城际巴士、轮渡、地铁与支线航司时刻及票价区间，解决机场落地后跨国陆路衔接与海岛接驳的最后一公里交通信息盲区。</sub> | `访问网站输入任意两个城市、地标甚至跨国小镇名称，一键对比时间最快与花费最低的多式联运交通方案。` |
| 20 | [**U.S. State Department Travel Advisories**](https://travel.state.gov/) | 全球游民医保与安全合规 | `Official Portal` | 进阶扩展 | —<br><sub>Official Portal</sub> | 美国国务院官方全球差旅安全评级与领事风险情报门户，也是诸多跨国企业差旅合规与全球商业医疗险免责条款的重要参考基准。<br><sub>💡 提供细化至全球每个国家与重点地区的四级旅行风险预警（Level 1 至 Level 4）、当地治安/医疗撤离预案、紧急领事协助指南及免费行程备案告警系统（STEP）。</sub> | `跨国前往新兴市场或地缘敏感地区前检索对应国家的 Country Information Page，评估安全等级并排查商业医保免责区（通常…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] GSMA SGP.32 新一代远程 eSIM 规范落地：打破消费级扫码限制，实现多国运营商 Profile 自动化远程静默下发与切换
- [ ] 手机直连低轨卫星漫游商业化（Starlink Direct to Cell / AST SpaceMobile）：消除跨洋航行、无人区与极端灾害场景下的通信盲区
- [ ] 海外金融机构反欺诈升级与 Passkeys 普及：从传统 SMS 2FA 向硬件密钥及运营商 SIM Swap 实时风控 API 迁移的合规演进
- [ ] AI Agent 原生差旅自动化协议（MCP 航班/酒店/里程搜索网关）：如 AirTrail MCP 与实时余票聚合接口驱动的自然语言动态改签与套利
- [ ] 欧盟 ETIAS 电子旅行授权系统与全球数字化电子边境（e-Gates / Digital Travel Credentials）全面启用后的免签合规新规
- [ ] 跨境多币种虚拟卡/稳定币支付与全球 eSIM API 的深度耦合：面向出海团队与隐私旅行者的免 KYC/轻量化即时通信分发网络

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
