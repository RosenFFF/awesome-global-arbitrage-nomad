# 03. 爱沙尼亚电子居民 (e-Residency) 与欧盟全远程数字公司

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-global-arbitrage-nomad/#cat=estonia-eresidency-eu) · [📥 待补充留空区](../BACKLOG.md)

> 系统梳理爱沙尼亚电子居民（e-Residency）官方政务通道、Open eID / Web eID 开源密码学底座、OÜ 有限责任公司全远程设立、0% 未分配利润再投资与 22/78 分红税制、Xolo / Companio / Enty 合规财税托管对比，以及 Wise + Stripe + VAT OSS 进入欧盟单一市场的完整金融收单实操架构。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **1,123** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、核心机制与三大认知盲区破除
爱沙尼亚电子居民（**e-Residency**）是欧盟首创的跨国政府级数字身份项目，底层遵循欧盟 **eIDAS** 法规与开源 **Open eID / X-Road** 架构，赋予全球创业者在线签署具有欧盟最高法律效力的**合格电子签名（QES）**并全远程设立与运营欧盟私人有限责任公司（**OÜ**）的能力。实操中必须首先厘清三大信息差：
1. **数字身份 ≠ 居留权或免税居民**：电子居民卡不是签证、居留许可或税务居民身份，不免除创始人在实际居住国的个人纳税义务。
2. **注册资本门槛已降至 €0.01**：爱沙尼亚《商法典》已废除早期 €2,500 最低注册资本限制，目前单人设立 OÜ 仅需最低 **€0.01** 实缴股本确认。
3. **手机免读卡器操作**：首次使用 USB 读卡器激活实体卡后，可立即免费注册绑定 **Smart-ID** 手机应用，此后登录税务局（e-MTA）、商业登记处（RIK）与签署合同均可摆脱物理读卡器。

### 二、0% 留存利润再投资税制与 2025–2026 最新税率真相
爱沙尼亚税制的核心竞争力在于**现金流递延红利**：只要利润留存在 OÜ 公司账户内用于研发、算力采购、广告买量或全球业务再投资，**企业所得税恒为 0%**。仅在利润实际分配（派发股息或视同分红的非商业支出）时才触发征税：
- **分红企业所得税（22/78 规则）**：现行分红税率统一为 **22%**（按净派发金额的 **22/78** 计算，即股东每到手 €78 需由公司向 EMTA 缴纳 €22 企业所得税，有效税负约 **28.21%**）；原针对定期分红的 14/86 优惠低税率已正式废止。在爱沙尼亚公司层面完税后的股息，当地不再重复扣缴非居民个人预提所得税。
- **增值税（VAT & 欧盟 OSS）**：本土标准 VAT 税率已调升至 **24%**（年应税营业额超 **€40,000** 须强制登记）。若向欧盟其他成员国个人消费者（B2C）销售 SaaS 或数字产品且全欧盟年销售额超 **€10,000**，可通过 e-MTA 激活 **欧盟一站式申报（VAT OSS）**，按买家所在国税率每季度汇总申报一次，无需在欧盟 27 国分别注册税号；欧盟内部 B2B 交易经 **VIES** 校验对方税号后适用 **0% VAT 逆向征税（Reverse Charge）**。

### 三、官方规费与主流托管平台成本对比
- **政府一次性硬性成本（共 €415）**：PPA 电子居民申请费 **€150**（注：2027 年 1 月起调至 €165）+ RIK 在线设立 OÜ 国家规费 **€265**。
- **年度合规托管选型**：非居民运营 OÜ 法定必须聘请持牌本土**联络人（Contact Person）与法定注册地址**。**Xolo**（€59~€99/月）自动化程度极高，最契合单人 SaaS 与独立顾问；**Companio**（约 €89/月起，注意核对年报附加费）与 **Enty**（年付基础版约 €51/月起）对多股东架构及跨境电商高频订单更具性价比；**1Office**（€135+/月）则适合需跨国发薪与人工深度税筹的成熟团队。

### 四、金融收单与跨国合规避坑指南
切勿盲目执着于爱沙尼亚传统本土银行（如 LHV Pank 要求证明强本土业务关联且必须飞往塔林线下核验）。在欧盟单一欧元支付区（SEPA）法规下，**Wise Business（全远程开立欧洲 EUR IBAN）+ Stripe Estonia（全球信用卡/Apple Pay 收单 + Stripe Tax 自动计税）** 已是经过数万电子居民验证的零差旅标准黄金栈。此外，务必警惕实际居住国的**实际管理机构（PoEM）与常设机构（PE）**穿透认定风险，大额分红前应结合居住国与爱沙尼亚的双重征税协定（DTA）完成合规备案。

## ⚡ 实操落地路线

1. 步骤 1：在线申领与使领馆取卡 —— 在 PPA 官方门户（eresident.politsei.ee）提交护照、证件照与商业计划简述并支付 €150 国家规费，约 3~8 周审批通过后前往所选驻外使领馆或官方取卡点录入指纹并领取 e-Residency 数字身份卡包（含智能卡、USB 读卡器与 PIN1/PIN2/PUK 密码信封）。
2. 步骤 2：数字身份初始化与无卡化绑定 —— 从 id.ee 安装 Open eID / DigiDoc4 套件及 Web eID 浏览器插件，插卡验证证书激活状态；随后立即在手机端下载并绑定 Smart-ID，解锁日常免读卡器移动端 QES 合格电子签名与政务门户登录能力。
3. 步骤 3：签约合规托管并在线设立 OÜ —— 在 Xolo、Companio 或 Enty 中选定匹配业务形态（单人 SaaS vs 多股东/电商）的服务商获取法定地址与联络人（Contact Person），登录 RIK 电子商业登记处（ariregister.rik.ee）以 PIN2 电子签名在线设立 OÜ（支付 €265 规费，认缴确认 ≥ €0.01 注册资本），通常 1 个工作日内获批商业注册码。
4. 步骤 4：搭建欧盟远程银行与全球收单栈 —— 凭 RIK 英文商业登记摘录在线申请 Wise Business 获取欧盟 EUR IBAN 与多币种收款账户，随后以 Estonia OÜ 主体开通 Stripe Estonia 收单网关并关联 Wise IBAN 结算，同步在 Stripe 中开启 Stripe Tax 自动识别全球买家税区。
5. 步骤 5：税务通道配置与欧盟 VAT 合规 —— 登录爱沙尼亚税务局 e-MTA 授权托管会计师权限；欧盟 B2B 业务通过 VIES 校验客户税号执行 0% VAT 逆向征税；当年应税营收达 €40,000 或对欧盟 B2C 数字销售超 €10,000 时，在 e-MTA 申请 VAT 号与欧盟 OSS 一站式季度申报通道。
6. 步骤 6：0% 留存再投资运营与法定年报闭环 —— 将 Wise/Stripe API 直连托管平台实现月度自动对账；日常业务利润留存公司内享受 0% 企业所得税复利增长，每财年结束 6 个月内在 RIK 电子签署提交法定财务年报，确需提取个人收益时按 22/78 税率合规申报派发股息。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["1. PPA 在线申请 e-Residency (€150)"] --> B["2. 使领馆指纹核验领卡"]
    B --> C["3. Open eID 驱动 + 激活手机 Smart-ID"]
    C --> D["4. 签约 Xolo / Companio / Enty 法定联络人"]
    D --> E["5. RIK 商业登记处在线设立 OÜ (€265 / 资本 ≥ €0.01)"]
    E --> F["6. 远程开立 Wise EU IBAN + Stripe 收单网关"]
    F --> G{"7. 欧盟单一市场营收与利润分配"}
    G -->|"留存公司 / 买量研发再投资"| H["0% 企业所得税 (递延税制红利)"]
    G -->|"向股东派发股息 (Dividends)"| I["申报 e-MTA 缴纳 22/78 分红税 (~28.21%)"]
    G -->|"欧盟跨境 B2C 数字销售 > €10,000"| J["Stripe Tax 计税 + e-MTA 季度 VAT OSS 统一申报"]
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**DigiDoc4-Client**](https://github.com/open-eid/DigiDoc4-Client) | 数字身份、电子签名与商业登记开源底座 | `GitHub Repo` | 必看核心 | ⭐ 148<br><sub>2026-12-28</sub> | 爱沙尼亚国家信息系统局（RIA）维护的官方开源桌面端数字身份客户端，用于签署与验证 .asice/.bdoc 数字签名容器、文件加密及智能卡 PIN 码管理。<br><sub>💡 欧盟 eIDAS 合格电子签名（QES）核心桌面工具，生成的签名在全欧盟境内与手写签名具备同等最高法律效力。</sub> | `从 id.ee 下载或编译安装，插入 USB 智能卡读卡器与 e-Residency 卡，使用信封中的 PIN1（认证）、PIN2（签名）…` |
| 2 | [**Estonia e-Residency Official Portal**](https://www.e-resident.gov.ee/) | 欧盟与爱沙尼亚政府官方门户 | `Official Portal` | 必看核心 | —<br><sub>官方持续运营</sub> | 爱沙尼亚政府电子居民项目官方总门户，提供项目法规解读、全球取卡点分布地图、商业场景指南及官方认证服务商目录。<br><sub>💡 官方权威政策中枢，集成资格自测、成本计算器与经过官方背景审查的合规服务商市场（Marketplace）。</sub> | `访问官网查阅申请条件、全球取卡使领馆名单，并在 Marketplace 按业务类型（SaaS/自由职业/跨境电商）筛选持牌服务商。` |
| 3 | [**Estonian Tax and Customs Board (e-MTA)**](https://www.emta.ee/) | 欧盟与爱沙尼亚政府官方门户 | `Official Portal` | 必看核心 | —<br><sub>官方持续运营</sub> | 爱沙尼亚税务与海关局（EMTA）官方电子办税平台，承载企业增值税（VAT）登记、月度 TSD 薪资与分红税申报、欧盟 OSS 跨境税申报及完税证明开具。<br><sub>💡 支持英文界面与 API 会计软件直连，集成欧盟跨境 B2C 数字服务一站式增值税申报（VAT OSS / IOSS）。</sub> | `通过 e-Residency 卡或 Smart-ID 登录 e-MTA，授权 Xolo/Companio 等会计代表权限，按月提交 TSD…` |
| 4 | [**ID.ee Official Software & Support Portal**](https://www.id.ee/en/) | 数字身份、电子签名与商业登记开源底座 | `Tool` | 必看核心 | —<br><sub>官方持续运营</sub> | 爱沙尼亚官方数字身份软件分发与技术支持中心，提供 Windows、macOS 与 Ubuntu/Linux 全套驱动、桌面客户端下载及证书排障文档。<br><sub>💡 一站式打包 DigiDoc4、Web eID 浏览器插件及底层智能卡驱动，提供完整的读卡器识别故障自检指南。</sub> | `首次领到 e-Residency 卡包后第一时间访问该站点下载对应操作系统安装包，并在浏览器中启用 Web eID 扩展。` |
| 5 | [**PPA e-Residency Application Portal**](https://eresident.politsei.ee/) | 欧盟与爱沙尼亚政府官方门户 | `Official Portal` | 必看核心 | —<br><sub>官方持续运营</sub> | 爱沙尼亚警察与边防局（PPA）官方电子居民在线申请系统，直接受理全球申请人的身份核验与 €150 国家规费缴纳（通常 3~8 周审批制卡）。<br><sub>💡 唯一官方发证申请入口，全程在线上传证件并追踪警方背景审查进度，无任何中介加价。</sub> | `准备有效护照扫描件、标准电子证件照、商业动机陈述（Motivation Statement）及 Visa/Mastercard 信用卡在线…` |
| 6 | [**RIK e-Business Register (e-Äriregister)**](https://ariregister.rik.ee/) | 欧盟与爱沙尼亚政府官方门户 | `Official Portal` | 必看核心 | —<br><sub>官方持续运营</sub> | 爱沙尼亚官方电子商业登记处，支持电子居民 100% 在线设立私人有限责任公司（OÜ）、变更章程股权、登记受益所有人（UBO）及提交法定财务年报。<br><sub>💡 最快数小时完成欧盟公司注册；《商法典》改革后支持最低 €0.01 注册资本设立 OÜ，全流程无公证人纸质干预。</sub> | `使用已激活的 e-Residency 智能卡或 Smart-ID 登录，填写公司名称、EMTAK 经营范围代码、绑定本土法定联络人，使用…` |
| 7 | [**Stripe Estonia & Stripe Tax**](https://stripe.com/) | 欧盟单一市场商业银行与全球收单栈 | `Platform` | 必看核心 | —<br><sub>全球收单标准</sub> | 欧盟数字公司接入全球信用卡、Apple Pay、Google Pay 与欧洲本地支付方式（SEPA Direct Debit / iDEAL / Klarna）的首选收单网关，完美适配 SaaS 订阅与数字产品出海。<br><sub>💡 原生支持 Estonia OÜ 主体搭配 Wise 欧盟 EUR IBAN 结算；开启 Stripe Tax 可自动识别全球买家 IP/账单地并按欧盟 27 国目的地税率代收 VAT。</sub> | `以爱沙尼亚 OÜ 注册号、欧盟 VAT 号（如有）及董事护照在线激活 Stripe 商户，绑定 Wise EUR IBAN 作为提现账户（…` |
| 8 | [**Wise Business (EU Multi-Currency IBAN)**](https://wise.com/) | 欧盟单一市场商业银行与全球收单栈 | `Platform` | 必看核心 | —<br><sub>核心金融基建</sub> | 电子居民开户通过率最高、体验最顺畅的欧盟持牌电子货币机构（EMI），提供专属欧洲 EUR IBAN、USD/GBP 本地收款账号、企业借记卡及中间市场汇率换汇。<br><sub>💡 爱沙尼亚联合创始人创立的全球金融科技巨头，对 e-Residency OÜ 极度友好，无需赴爱沙尼亚面签即可全远程获批欧洲 EUR IBAN 与多币种账户。</sub> | `在 RIK 完成 OÜ 注册入库后，直接在线提交公司注册号、UBO 信息与经营网站/合同证明完成远程 KYB，并将流水 API 一键授权给…` |
| 9 | [**Xolo (Xolo Leap)**](https://www.xolo.io/) | 合规财税托管与法定联络人平台 | `Platform` | 必看核心 | —<br><sub>行业标杆平台</sub> | 爱沙尼亚 e-Residency 生态最具代表性的“公司即服务（Company-as-a-Service）”自动化财税托管平台，专为独立开发者、单人 SaaS 创始人与自由顾问优化。<br><sub>💡 包揽法定注册地址与联络人（Contact Person）、Wise/Stripe/Revolut 账单自动同步、在线开票、费用报销及 EMTA 月度/年度全自动报税。</sub> | `持有 e-Residency 卡后选择 Xolo Leap 套餐（约 €59~€99/月），在线引导完成 OÜ 注册或一键切换现有公司的法…` |
| 10 | [**Web eID Native App**](https://github.com/web-eid/web-eid-app) | 数字身份、电子签名与商业登记开源底座 | `GitHub Repo` | 强烈推荐 | ⭐ 35<br><sub>2026-12-22</sub> | Web eID 体系的跨平台开源原生宿主程序（Native Messaging Host），负责在浏览器扩展与物理 e-Residency 智能卡读卡器之间执行底层密码学认证与签名操作。<br><sub>💡 采用现代安全隔离架构替代老旧 PKCS#11 浏览器插件，保障私钥永不离开智能卡硬件安全芯片。</sub> | `随 Open-eID 安装包自动部署，配合 Chrome/Edge/Firefox/Safari 的 Web eID 浏览器扩展完成 RI…` |
| 11 | [**Companio (formerly Your Company In Estonia)**](https://companio.co/) | 合规财税托管与法定联络人平台 | `Platform` | 强烈推荐 | —<br><sub>成熟商业平台</sub> | 老牌全远程爱沙尼亚企业设立与合规会计平台，在多股东合伙公司、跨境电商及高交易笔数企业的阶梯式财税托管上具备显著优势。<br><sub>💡 支持多股东结构及高频交易层级计费，针对 Shopify、Amazon FBA 及欧盟多国 VAT OSS / IOSS 合规申报具有成熟产品化支持。</sub> | `按月交易笔数与是否涉及电商/VAT 选择分层订阅计划（Pro 套餐约 €89/月起，注意核对年度报告是否单独计费），通过后台上传票据与同步…` |
| 12 | [**e-Residency Official Knowledge Base**](https://learn.e-resident.gov.ee/) | 欧盟与爱沙尼亚政府官方门户 | `Guide` | 强烈推荐 | —<br><sub>2025-2026 持续更新</sub> | 爱沙尼亚电子居民官方百科与实操知识库，提供从领卡激活、OÜ 设立、银行/EMI 开户对比到跨境税务合规的权威分步文档。<br><sub>💡 深度拆解常设机构（PE）、双重征税协定（DTA）、22/78 分红税、董事报酬与员工薪资税负差异等高频合规盲区。</sub> | `在设立公司及跨国提取利润前逐章查阅 Taxes、Banking 与 Accounting 专栏，核对最新法定阈值与合规清单。` |
| 13 | [**Enty Back-Office Platform**](https://enty.io/) | 合规财税托管与法定联络人平台 | `Platform` | 强烈推荐 | —<br><sub>高速增长平台</sub> | 新一代一体化爱沙尼亚企业后台运营 SaaS，将法定地址联络人、专属会计记账、发票管理、标准商业合同生成与薪资/OSS 报税整合于同一工作台。<br><sub>💡 年付基础套餐极具价格竞争力（无 VAT 初创期约 €51/月起，含年报与法定地址），同时覆盖单人公司与多联合创始人股权治理。</sub> | `在官网选择公司新设或迁入套餐，绑定银行 API 数据源并通过内置工单与专属会计师协作完成税务申报与合规合同生成。` |
| 14 | [**EU VIES VAT Number Validation**](https://ec.europa.eu/taxation_customs/vies/) | 欧盟与爱沙尼亚政府官方门户 | `Official Portal` | 强烈推荐 | —<br><sub>欧盟官方基础设施</sub> | 欧盟委员会官方增值税信息交换系统（VIES），用于实时核验欧盟 27 个成员国企业客户的 VAT 税号有效性。<br><sub>💡 欧盟内部 B2B 适用 0% VAT 逆向征税（Reverse Charge）的法定核验凭据，提供网页查询与 SOAP/REST 自动化核验接口。</sub> | `在向欧盟企业客户开具 0% 增值税发票前，输入客户成员国前缀与 VAT 税号验证激活状态并留存校验记录备查。` |
| 15 | [**Smart-ID Mobile Authentication & QES**](https://www.smart-id.com/) | 数字身份、电子签名与商业登记开源底座 | `Tool` | 强烈推荐 | —<br><sub>商业免费工具</sub> | 波罗的海地区主流移动端数字身份认证与合格电子签名（QES）App；电子居民领卡后可凭实体 e-Residency 卡在线自助激活，实现日常手机免插卡登录政务与财税系统。<br><sub>💡 彻底解决外出差旅携带 USB 读卡器的痛点，免费支持欧盟 QES 级别法律签名并兼容 e-MTA、RIK、LHV 与 Xolo 等核心平台。</sub> | `在 iOS/Android 下载 Smart-ID App，使用已激活的 e-Residency 实体卡配合电脑读卡器（或支持 NFC 认…` |
| 16 | [**estonia-ariregister Open Data Toolkit**](https://github.com/Sunyata-OU/estonia-ariregister) | 数字身份、电子签名与商业登记开源底座 | `GitHub Repo` | 前沿追踪 | ⭐ 1<br><sub>2026-05-19</sub> | 专为爱沙尼亚商业登记处（Äriregister）开放数据打造的高性能开源数据拉取、合并与本地 SQLite 商业情报检索分析工具。<br><sub>💡 流式低内存解析 RIK 海量开放数据包并构建本地 SQLite 索引，支持穿透查询股东控制网、注册资本分布与 EMTAK 行业画像。</sub> | `克隆仓库后执行内置 CLI 下载并合并 RIK 开放数据切片，即可在本地执行毫秒级 SQL/CLI 企业尽调与导出 CSV/JSON。` |
| 17 | [**X-Road Data Exchange Layer**](https://github.com/nordic-institute/X-Road) | 数字身份、电子签名与商业登记开源底座 | `GitHub Repo` | 进阶扩展 | ⭐ 887<br><sub>2026-12-29</sub> | 爱沙尼亚与芬兰联合运营的国家级分布式政务与商业数据安全交换层核心开源代码库，是 e-Residency 实现跨部门零纸质协同的底层技术基石。<br><sub>💡 爱沙尼亚“一次录入原则（Once-Only Principle）”的技术灵魂，支撑商业登记处、税务局与警方数据库之间端到端加密签名实时联动。</sub> | `政务架构师与企业集成开发者可参考源码与 `ria-ee/X-Road-EE-docs` 部署安全服务器（Security Server）接…` |
| 18 | [**web-eid.js Browser SDK**](https://github.com/web-eid/web-eid.js) | 数字身份、电子签名与商业登记开源底座 | `GitHub Repo` | 进阶扩展 | ⭐ 52<br><sub>2026-12-25</sub> | 官方开源前端 JavaScript 库，封装了与 Web eID 浏览器扩展的通信协议，使第三方 Web SaaS 应用能够快速集成爱沙尼亚 eID 与 e-Residency 强身份登录及合同电子签署功能。<br><sub>💡 极简 Promise API（authenticate / sign），配套官方 Java/.NET/PHP 后端 Token 验签库，适合构建面向欧盟企业的 B2B 签约平台。</sub> | `通过 `npm install @web-eid/web-eid-library` 引入前端工程，调用 `webeid.authentic…` |
| 19 | [**1Office Estonia Corporate Services**](https://1office.co/) | 合规财税托管与法定联络人平台 | `Platform` | 进阶扩展 | —<br><sub>资深专业机构</sub> | 面向中大型团队与复杂股权架构的传统全功能企业咨询与会计事务所，提供一对一税务顾问、法律咨询、跨国发薪及 VAT 专项合规代理。<br><sub>💡 人工专业顾问深度介入，擅长处理跨国雇员薪资社保（Payroll）、复杂税务筹划、并购重组及多司法管辖区联动。</sub> | `适合已跨越早期验证阶段、月均预算 €135+ 的团队，直接预约税务与法务顾问定制企业架构与专属会计服务合同。` |
| 20 | [**e-Business Register Open Data & REST API**](https://avaandmed.ariregister.rik.ee/) | 数字身份、电子签名与商业登记开源底座 | `Data/API` | 进阶扩展 | —<br><sub>官方免费开放</sub> | 爱沙尼亚商业登记处官方开放数据门户与免费 REST/XML API 服务，面向开发者与商业情报机构开放全量企业工商档案、UBO 及财报结构化数据。<br><sub>💡 罕见的国家级全免费商业登记开放数据接口（CC BY 4.0），支持实时检索爱沙尼亚所有 OÜ 公司的股权、高管、税务欠款与财务年报指标。</sub> | `可直接免密钥下载每日全量 JSON/CSV 开放数据包，或使用 e-Residency 登录后免费在线签约获取 `ar-rest.rik.…` |
| 21 | [**LHV Pank (Estonian Commercial Bank)**](https://www.lhv.ee/en) | 欧盟单一市场商业银行与全球收单栈 | `Platform` | 进阶扩展 | —<br><sub>本土持牌银行</sub> | 对电子居民生态支持度最高的爱沙尼亚本土持牌商业银行，提供全功能欧盟传统企业银行账户、企业信用卡与本土收单服务。<br><sub>💡 享有欧盟 €100,000 法定存款保险保护，与爱沙尼亚税务局（EMTA）及本土 ERP/会计系统具备最高等级的原生网关直连能力。</sub> | `在线预审提交与爱沙尼亚本土的实质商业关联证明（本地客户/供应商/雇员），获批初审后需董事本人预约前往塔林分行完成一次性线下身份面签（需注意…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 爱沙尼亚无卡化电子居民（Cardless e-Residency）纯移动端生物识别核验与发证落地进展，追踪何时彻底告别首次使领馆线下取卡与物理 USB 读卡器。
- [ ] 2027 年 1 月 1 日起 e-Residency 国家申请规费上调（由 €150 调至 €165）及全球使领馆/外包取卡点（Pick-up Locations）覆盖网络变动。
- [ ] 欧盟数字身份钱包（EUDI Wallet / eIDAS 2.0）正式商用与爱沙尼亚 Open eID、Smart-ID 在欧盟 27 国银行 KYC 及政务跨国互认中的无缝衔接。
- [ ] 欧盟“数字时代增值税（ViDA, VAT in the Digital Age）”立法分阶段实施对跨境 SaaS 与电商实时数字报税、强制结构化电子发票（e-Invoicing）及扩展型 OSS 单一登记的影响。
- [ ] 爱沙尼亚 22%（22/78）分红企业所得税率与 24% 标准增值税率的财政周期评估，持续监控是否新增针对未分配利润或特定行业的附加税种。
- [ ] 各国税务机关针对数字游民与全远程一人公司（Solopreneur OÜ）的“实际管理机构（PoEM）”及受控外国企业（CFC）信息交换（CRS/DAC）穿透执法趋势。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
