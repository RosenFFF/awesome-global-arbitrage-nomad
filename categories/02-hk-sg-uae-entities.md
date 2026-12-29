# 02. 香港、新加坡、英国与迪拜自由区公司架构及官方入口

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-global-arbitrage-nomad/#cat=hk-sg-uae-entities) · [📥 待补充留空区](../BACKLOG.md)

> 全面覆盖香港、英国、新加坡与阿联酋迪拜自由区（IFZA / Meydan / DMCC）四大全球主流跨境贸易与低税枢纽的政府官方注册门户、2026最新官方规费底盘、离岸利得税与合资格自由区人士（QFZP / FSIE / SUTE）免税合规边界，以及国家级工商开放 API 与开源 KYB / MCP 自动化尽调工具链。

**本专题统计**：收录 **20** 条精选资源 ｜ GitHub 累计 **426** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 四大跨境枢纽底价对比与税务豁免真相

跨境设立海外主体的核心损耗，源于中介对政府规费的信息差溢价及对“离岸零税率”的过时误读。

#### 1. 官方规费与刚性维护底盘
- **英国（Companies House）**：“12 英镑注册”已成历史。受 ECCTA 法案驱动，官方线上注册费于 **2026 年 2 月调至 £100**（年度确认声明 £50）。可官网直注无需秘书，但强制董事身份验证（IDV）并禁用 PO Box 地址；企业税 19%~25%，适合欧美收单与品牌节点。
- **香港（CR + IRD）**：电子注册官方规费共 **HK$3,895**（注册费 HK$1,545 + 2026/27 商业登记证 HK$2,350）。刚性成本为持牌秘书及**每年强制香港 CPA 审计**。
- **新加坡（ACRA + IRAS）**：Bizfile 官方规费仅 **S$315**，但非居民须委任**本地常住董事**（年费 S$1,500~3,000）与持牌秘书；小型公司可**合法豁免年度审计**。
- **迪拜自由区（IFZA / Meydan）**：零签证牌照官方价 **AED 12,500~12,900/年**，100% 外资远程设立且零个税；开立本地实体银行通常需叠加居留签证与 Emirates ID。

#### 2. 离岸豁免与 0% 税率避坑红线
- **香港离岸豁免与 FSIE**：主动贸易离岸免税举证极严（港内禁设雇员、签约或履约）；外地股息、利息、IP 及处置收益受 **FSIE 机制**约束，须具备在港经济实质。中小团队直接适用**双级制利得税（首 200 万港元利润仅 8.25%）**性价比更高。
- **新加坡 SUTE 计划**：初创前 3 年首 S$10 万利润免税 75%（实际税率 **4.25%**），次 S$10 万实际税率 **8.5%**。
- **迪拜 QFZP 0% 逻辑**：阿联酋实施 9% 企业税后，自由区并非自动免税！所有主体须在 **EmaraTax** 登记报税；主张 **QFZP 0% 税率**须满足经济实质、非合资格收入不超 5%（或 AED 500 万）且**强制提交审计财报**，违者连续 5 年丧失 0% 资格。

## ⚡ 实操落地路线

1. 业务画像与法域锚定：依据目标客群地域、收单通道需求（Stripe/传统离岸大行/数字银行）及利润体量，在英国（低成本门面）、香港（8.25%低税贸易结算）、新加坡（4.25%初创税负+免审计）与迪拜自由区（零个税+QFZP 0%企业税）间确定单层或控股-运营双层架构。
2. 核算真实全周期TCO（总拥有成本）：穿透中介首年低价噱头，将官方注册规费与次年刚性续期成本（如香港每年强制CPA审计费、新加坡本地常住董事年费、迪拜自由区牌照续费+QFZP强制审计费+签证更新费）纳入三年期财务测算。
3. 直连官方入口注册或严选持牌秘书：英国主体通过 GOV.UK 完成董事 IDV 身份核验并绑定非 PO Box 真实地址直注；迪拜通过 Meydan/IFZA 官方透明渠道核定最多 3 项跨类经营活动；香港与新加坡通过查验持牌资格（香港 TCSP 牌照、新加坡 ACRA RFA 资质）的服务商在 e-Services / Bizfile 完成电子设立。
4. 银行收款账户与税务居民身份闭环：在香港/新加坡准备真实上下游业务合同与物流单据开立商业银行或持牌金融科技账户；迪拜自由区主体若需开立阿联酋本地传统商业银行或获取税务居民证明（TRC），同步办理股东居留签证、Emirates ID 与本地租约证明。
5. 常态化税务申报与自动化KYB风控：迪拜公司在下证后立即登录 EmaraTax 完成企业税号登记并严控非合资格收入在 5% 红线内；香港公司留存完整境外履约或经济实质凭证以应对 FSIE 核查；同时接入 Companies House / ACRA 开放 API 与 OpenSanctions（yente）对跨境交易对手进行自动化制裁筛查，守护银行账户安全。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    Start["跨境业务与套利主体选型"] --> Scene{"核心业务诉求与客群定位"}
    Scene -->|"欧美SaaS收单与轻量品牌门面"| UK["英国 Ltd (Companies House 线上 £100)"]
    Scene -->|"离岸贸易结算与亚太供应链控股"| HK["香港 Ltd (电子注册规费 HK$3,895)"]
    Scene -->|"亚太区域总部与高信誉低税运营"| SG["新加坡 Pte Ltd (Bizfile S$315 + 本地董事)"]
    Scene -->|"Web3咨询与零个税资金归集"| UAE["迪拜自由区 IFZA / Meydan (AED 12,500起)"]
    UK --> UKTax["完成董事IDV身份核验 + 年度确认声明£50 + 19%-25%企业税"]
    HK --> HKTax{"收入来源与性质判定"}
    HKTax -->|"常规跨境或涉港运营"| HKTwoTier["双级制利得税 (首200万港元 8.25%) + 强制CPA审计"]
    HKTax -->|"纯境外履约或外地被动收入"| HKFSIE["传统离岸豁免证据链 / FSIE经济实质合规"]
    SG --> SGTax["IRAS初创SUTE免税 (首10万新币实际4.25%) + 小型公司免审计"]
    UAE --> UAETax["EmaraTax强制税号登记 + 满足QFZP经济实质与审计享0%税率"]
```

## 📚 精选索引表（共 20 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**ACRA Bizfile Portal (新加坡会计与企业管制局官方电子注册门户)**](https://www.bizfile.gov.sg) | 新加坡公司注册与合规 | `Official Portal` | 必看核心 | —<br><sub>2026 Active</sub> | 新加坡政府官方企业注册、股权变更、年度申报（Annual Return）及官方商业档案（Business Profile）签发的核心数字化政务平台。<br><sub>💡 成立私人有限公司（Pte. Ltd.）官方政府规费仅需 S$315（S$15 核名费 + S$300 注册费）；注意外国创始人无 Singpass/Corppass 不可自助裸注，法定须委…</sub> | `本地居民及董事可直接通过 Singpass/Corppass 登录 `bizfile.gov.sg` 在线完成核名、章程确认与董事签署；海…` |
| 2 | [**Companies House Developer Hub & REST API (英国公司注册处官方开放 API 平台)**](https://developer.company-information.service.gov.uk) | 政府开放数据与查册 API | `Data/API` | 必看核心 | —<br><sub>2026 Active</sub> | 全球数据开放度最高的国家级工商注册署官方开发者平台，为跨境贸易 KYB 尽调、对手方信用核验与离岸架构监控提供免费实时官方接口。<br><sub>💡 完全免费开放注册，提供 REST API 与实时事件流 Streaming API，支持实时拉取全英注册公司工商档案、董事任职履历、PSC 实控人穿透信息、资产抵押及历年财报 PDF/iX…</sub> | `在 Developer Hub 注册免费账号并创建 Application 获取 HTTP Basic Auth API Key，即可直接…` |
| 3 | [**GOV.UK Register a Private Limited Company (英国 Companies House 官方在线注册通道)**](https://www.gov.uk/limited-company-formation/register-your-company) | 英国公司注册与合规 | `Official Portal` | 必看核心 | —<br><sub>2026 Fee Updated</sub> | 英国政府官方私人有限公司（Ltd）在线直注入口，支持全球创业者无需强制聘请本地公司秘书即可在线完成英国主体设立与股权登记。<br><sub>💡 破除早年“12英镑注册”过时信息差：自 2026 年 2 月 1 日起，官方线上标准注册费为 £100（当日加急软件通道 £156，年度 Confirmation Statement 线上…</sub> | `准备好非 PO Box 的英国合规注册办公地址、SIC 行业代码及股东董事身份核验码后，通过 GOV.UK Web Incorporati…` |
| 4 | [**HKIRD Foreign-Sourced Income Exemption (FSIE) Portal (香港税务局外地收入豁免征税专页)**](https://www.ird.gov.hk/eng/tax/bus_fsie.htm) | 离岸利得税豁免与税务合规 | `Guide` | 必看核心 | —<br><sub>2026 Active</sub> | 香港税务局关于地域来源征税原则与外地收入豁免征税（FSIE）机制的权威官方法规库，划定了被动离岸收入与传统主动跨境贸易离岸豁免的法律边界。<br><sub>💡 明确跨国企业实体（MNE）在港收取外地股息、利息、知识产权收入及资产处置收益时，须满足在港经济实质要求（员工人数与营运开支）、持股免税条件或关联法（Nexus）方可维持免税；同时提供 Fo…</sub> | `查阅官方专题指引、常见问答（FAQs）及税务局释义及执行指引第 21 号（DIPN 21），在利得税报税表对应栏位如实申报离岸收入豁免或…` |
| 5 | [**Hong Kong Companies Registry e-Services Portal (香港公司注册处电子服务网站)**](https://www.e-services.cr.gov.hk) | 香港公司注册与合规 | `Official Portal` | 必看核心 | —<br><sub>2026 Active</sub> | 香港特区政府官方一站式电子公司成立、周年申报表（NAR1）提交及企业公众查册门户，已全面启用以商业登记号码为核心的唯一业务识别码（UBI）。<br><sub>💡 官方电子提交成立股份有限公司注册费为 HK$1,545（纸本 HK$1,720），同步代收税务局商业登记证费及征费（2026/27 年度 1 年期共 HK$2,350），最快 1 小时内在…</sub> | `直接访问官网注册个人或持牌秘书用户账号，在线提交法团成立表格（NNC1）及章程细则并完成电子缴费；同时内置免费/付费电子查册（ICRIS/…` |
| 6 | [**IFZA - International Free Zone Authority (迪拜硅谷绿洲国际自由区官方门户)**](https://ifza.com) | 阿联酋迪拜自由区与税务 | `Official Portal` | 必看核心 | —<br><sub>2026 Active</sub> | 位于迪拜硅谷绿洲（DSO）的高性价比旗舰自由区官方门户，是跨境贸易、软件研发、控股及咨询团队低成本落地迪拜的主流选择之一。<br><sub>💡 支持 100% 外资所有权、零实缴注册资本门槛、全程远程视频/电子签署设立；零签证配额基础商业/咨询牌照基准成本约 AED 12,900/年起，单张牌照可免费涵盖最多 3 项同组经营活动。</sub> | `通过 IFZA 官网查询合资格经营活动列表（Activity List）并对接官方授权合作伙伴获取标准透明报价单，下证后可按需追加股东/雇…` |
| 7 | [**IRAS Corporate Tax & Start-Up Tax Exemption (新加坡税务局初创企业免税门户)**](https://www.iras.gov.sg) | 离岸利得税豁免与税务合规 | `Guide` | 必看核心 | —<br><sub>2026 Active</sub> | 新加坡国内税务局官方网站，详述 17% 基准企业所得税制下的新初创企业免税计划（SUTE）、境外汇入收入免税条件及第 10L 条外地资产处置收益经济实质规则。<br><sub>💡 符合条件的初创公司（股东 ≤20 人且至少一名自然人持股 ≥10%，非纯投资控股或地产开发）前 3 个评税年度（YA）首 S$10 万应税利润豁免 75%（实际税负仅 4.25%），次 S…</sub> | `无需单独前置审批，每年通过 IRAS myTax Portal 在线提交预估应税收入（ECI）及企业所得税申报表（Form C-S / F…` |
| 8 | [**Meydan Free Zone (迪拜迈丹自由区全数字化官方直注平台)**](https://www.meydanfz.ae) | 阿联酋迪拜自由区与税务 | `Official Portal` | 必看核心 | —<br><sub>2026 Active</sub> | 坐落于迪拜迈丹核心区的全数字化政府自由区平台，以官网明码标价、无强制中介捆绑及 60 分钟 Fawri 极速电子发照著称。<br><sub>💡 价格高度公开透明：标准零签证自由区牌照官方起步价 AED 12,500/年，Fawri 60 分钟极速发照通道约 AED 15,000；允许在 2,500+ 经营活动中免费跨类别组合多达…</sub> | `直接在 `meydanfz.ae` 官网使用在线费用计算器（Cost Calculator）测算牌照、签证卡（Establishment…` |
| 9 | [**UAE FTA & EmaraTax Portal (阿联酋联邦税务局报税系统与自由区 QFZP 0% 官方指南)**](https://tax.gov.ae) | 离岸利得税豁免与税务合规 | `Official Portal` | 必看核心 | —<br><sub>2026 Mandatory</sub> | 阿联酋联邦税务局官方电子税务平台（EmaraTax）与法规中心，权威界定了 9% 联邦企业所得税框架下自由区公司维持 0% 优惠税率（QFZP）的严苛法定条件。<br><sub>💡 核心避坑指南：所有迪拜自由区公司均须在 EmaraTax 强制注册企业税号（逾期罚款 AED 10,000）；若申请合资格自由区人士（QFZP）0% 企业税豁免，必须同时满足在自由区具备充…</sub> | `取得自由区营业执照（Trade License）后立即使用 UAE Pass 或邮箱登录 EmaraTax 门户完成 Corporate…` |
| 10 | [**opensanctions/yente (开源跨境实体制裁筛查与反洗钱 KYB 搜索引擎)**](https://github.com/opensanctions/yente) | 开源 KYB 与工商接口工具 | `GitHub Repo` | 强烈推荐 | ⭐ 195<br><sub>2026-12-29</sub> | 基于 FastAPI 与 Elasticsearch 构建的开源跨境制裁名单与高风险实体匹配 API 引擎，是离岸公司维护银行账户生命线的风控利器。<br><sub>💡 聚合 OFAC、UK OFSI、EU、UN 等全球百余个官方制裁与政治公众人物（PEP）数据库，提供高性能模糊实体匹配 REST API 并原生支持 MCP 协议调用，有效防范离岸贸易收款…</sub> | `使用 Docker 一键私有化部署 `ghcr.io/opensanctions/yente` 容器，在跨境签单与收付款前自动化调用 `/…` |
| 11 | [**companieshouse/api-enumerations (英国注册署官方 API 枚举与 SIC 行业字典库)**](https://github.com/companieshouse/api-enumerations) | 开源 KYB 与工商接口工具 | `GitHub Repo` | 强烈推荐 | ⭐ 110<br><sub>2026-09-11</sub> | 由英国 Companies House 官方工程团队在 GitHub 开源维护的标准枚举常量库，涵盖公司状态码、SIC 行业分类、财报豁免类型及清盘状态映射。<br><sub>💡 包含 `constants.yml`、`sic_descriptions.yml`、`filing_history_descriptions.yml` 等核心官方字典文件，可直接集成至 P…</sub> | `通过 `git clone https://github.com/companieshouse/api-enumerations.git`…` |
| 12 | [**stefanoamorelli/companies-house-mcp (英国工商注册署全功能 MCP Server)**](https://github.com/stefanoamorelli/companies-house-mcp) | 开源 KYB 与工商接口工具 | `MCP Server` | 强烈推荐 | ⭐ 32<br><sub>2026-06-21</sub> | 基于 TypeScript 构建的英国 Companies House 模型上下文协议（MCP）服务器，让大模型智能体具备直接穿透查询英国企业工商与股权底层的能力。<br><sub>💡 封装了 45+ 个精细化工商检索工具，覆盖公司搜索、高管交叉任职追踪、PSC 实益所有人穿透、资产质押（Charges）与年报逾期核查，支持 Claude Desktop、Cursor 及…</sub> | `配置环境变量 `COMPANIES_HOUSE_API_KEY` 后，通过 `npx` 或 Node.js 启动该 MCP Server…` |
| 13 | [**ACRA Official Website & Audit Exemption Guides (新加坡企业管制局合规主站)**](https://www.acra.gov.sg) | 新加坡公司注册与合规 | `Official Portal` | 强烈推荐 | —<br><sub>2026 Active</sub> | 新加坡公司法监管机构官方网站，提供小型公司审计豁免判定标准、实益控制人名册（RORC）维护与持牌企业服务提供商（CSP）监管名录。<br><sub>💡 明确新加坡“小型公司（Small Company）”法定审计豁免红线：私营公司满足年营收 ≤ S$1,000 万、总资产 ≤ S$1,000 万、全职员工 ≤ 50 人三项中任意两项即可免…</sub> | `访问官网查阅 Companies Act 合规日历、年检逾期罚则及外国公司新加坡分公司/可变动资本公司（VCC）设立指南。` |
| 14 | [**data.gov.sg - ACRA Information on Corporate Entities (新加坡政府开放企业注册数据集与 API)**](https://data.gov.sg/datasets/d_c0650f23e94c42e7a20921f4c5b75c24/view) | 政府开放数据与查册 API | `Data/API` | 强烈推荐 | —<br><sub>2026 Monthly Updated</sub> | 由新加坡政府开放数据平台托管并按月更新的 ACRA 全量注册企业基础信息数据集与免费查询接口。<br><sub>💡 支持 CSV 全量下载与免鉴权/轻量 REST API 按唯一实体编号（UEN）或公司名称检索新加坡注册企业存续状态、成立日期、企业类型与 SSIC 行业分类代码。</sub> | `直接通过浏览器预览下载或调用 `data.gov.sg` 提供的开放 API 端点，将新加坡主体真实性核验集成至跨境自动化风控系统。` |
| 15 | [**DMCC - Dubai Multi Commodities Centre (迪拜多种商品交易中心旗舰自由区)**](https://www.dmcc.ae) | 阿联酋迪拜自由区与税务 | `Official Portal` | 强烈推荐 | —<br><sub>2026 Active</sub> | 多次获评全球第一自由区的迪拜国家级大宗商品、Web3 加密资产与跨国企业区域总部自由区官方平台。<br><sub>💡 旗下设有专属 DMCC Crypto Centre、Gaming Centre 与大宗商品交易生态；虽然首年设立与灵活办公工位/实体办公室综合成本较高（通常 AED 35,000~50,0…</sub> | `通过 DMCC 官方门户提交在线预审申请，完成合规背景核查（KYC）、名称预留、章程电子签署及办公场地租约绑定后获发牌照。` |
| 16 | [**pipeworx-io/mcp-open-corporates (OpenCorporates 全球跨法域工商查册 MCP Server)**](https://github.com/pipeworx-io/mcp-open-corporates) | 开源 KYB 与工商接口工具 | `MCP Server` | 前沿追踪 | ⭐ 0<br><sub>2026-11-09</sub> | 对接全球最大开放企业注册聚合库 OpenCorporates API 的开源 MCP 服务器，实现多司法管辖区企业实体的自然语言智能检索。<br><sub>💡 支持跨香港、新加坡、英国及欧美等 140+ 个司法管辖区按公司名、注册号及董事高管姓名执行统一结构化检索，适合跨国多层离岸架构关联核查。</sub> | `配置 OpenCorporates API Token 后运行该 MCP Server，即可在 AI Agent 会话中自动化执行跨法域工…` |
| 17 | [**openownership/data-standard (全球实益所有权数据标准 BODS 官方开源规范)**](https://github.com/openownership/data-standard) | 开源 KYB 与工商接口工具 | `GitHub Repo` | 进阶扩展 | ⭐ 89<br><sub>2026-11-10</sub> | 国际通用的企业最终受益所有人（UBO / PSC）穿透建模开源数据标准仓库，被英国 Companies House 等多家注册机构采纳参考。<br><sub>💡 定义了实体（Entity）、自然人（Person）及控制权益声明（Ownership-or-control statement）的标准化 JSON Schema，可精准表达跨港、新、英、阿…</sub> | `克隆仓库参考 Schema 规范或集成官方验证工具，用于企业内部跨境股权台账管理、银行开户 KYC 股权架构图生成与合规披露建模。` |
| 18 | [**elankeeran/Companies-House-MCP-Server (面向 KYB 风控的英国工商 MCP 工具箱)**](https://github.com/elankeeran/Companies-House-MCP-Server) | 开源 KYB 与工商接口工具 | `MCP Server` | 进阶扩展 | ⭐ 0<br><sub>2026-01-20</sub> | 专注于跨境商业尽职调查（KYB）与风险自动化识别的英国 Companies House 开源 MCP 服务器。<br><sub>💡 针对跨境B2B收付款与供应商准入场景，内置自动化合规红旗预警（如逾期未交账目、频繁更换地址/董事、休眠空壳特征识别）与 UBO 受益人提取能力。</sub> | `克隆仓库并安装依赖后填入免费申请的 Companies House API Token，作为 MCP 工具服务接入企业尽调工作流。` |
| 19 | [**Invest in Dubai (迪拜经济与旅游部 DET 官方一站式企业设立门户)**](https://www.investindubai.gov.ae) | 阿联酋迪拜自由区与税务 | `Official Portal` | 进阶扩展 | —<br><sub>2026 Active</sub> | 迪拜政府官方投资与在岸（Mainland）/自由区企业设立统一入口，提供即时商业牌照申办与法域对比工具。<br><sub>💡 支持 100% 外资控股大多数迪拜在岸工商业活动（无需本地保人），帮助企业清晰对比迪拜在岸公司（可直接面向阿联酋本土 B2C 市场及政府采购，超过 AED 375,000 利润缴 9% 企…</sub> | `使用 UAE Pass 登录门户在线运行业务活动匹配器，申办迪拜在岸 Instant License 或查询各自由区管辖权限。` |
| 20 | [**InvestHK (香港投资推广署官方企业落地门户)**](https://www.investhk.gov.hk) | 香港公司注册与合规 | `Official Portal` | 进阶扩展 | —<br><sub>2026 Active</sub> | 香港特区政府专责吸引和协助海外及内地企业赴港开业的官方部门门户，汇总了公司架构选型、税务优惠、工作签证与银行开户的权威政府指南。<br><sub>💡 提供官方免费一对一落地咨询、香港双级制利得税（首 200 万港元应评税利润税率仅 8.25%，其余 16.5%）政策解读、商业银行开户指引及家族办公室/创科企业补贴对接。</sub> | `通过官网下载各行业赴港设立公司实操手册，或在线预约全球各办事处行业专员获取官方免费落地支援。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] OECD 支柱二（Pillar Two）15% 全球最低企业税率在香港、新加坡及阿联酋针对大型跨国集团（营收 ≥7.5 亿欧元）的本土最低补足税（DMTT）扩围动向
- [ ] 英国《经济犯罪与企业透明度法案》（ECCTA）后续阶段：全面收紧授权企业服务提供商（ACSP）备案与纯软件数字化财报强制提交（iXBRL）
- [ ] 阿联酋联邦企业税小型企业税收减免（Small Business Relief，营收 ≤300 万迪拉姆免税政策窗口至 2026 年底）到期后的自由区轻量主体切换策略
- [ ] 香港特区政府引入外地公司迁册来港机制（Company Re-domiciliation Regime）及公司注册处唯一业务识别码（UBI）跨部门开放 API 进展
- [ ] 加密资产申报框架（CARF）与 CRS 2.0 在香港、新加坡及阿联酋（2027-2028 首批交换周期）对离岸控股及数字资产账户透明度的穿透影响
- [ ] 基于 MCP 协议的多法域工商查册智能体与全球实益所有权数据标准（BODS）自动化合规审计工作流演进

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
