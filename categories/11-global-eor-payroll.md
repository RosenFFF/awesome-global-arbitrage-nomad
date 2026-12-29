# 11. 全球远程雇佣 (EOR)、跨国薪酬发放与合规承包商协议

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-global-arbitrage-nomad/#cat=global-eor-payroll) · [📥 待补充留空区](../BACKLOG.md)

> 系统梳理跨国远程团队构建中的名义雇主（EOR）五大核心平台（Deel、Remote、Oyster、Multiplier、Plane）、薪酬与 HRIS 自动化 API/MCP 生态、开源独立承包商签约与结构化电子发票工具链（Flexile、GOBL、Invoify、Documenso），以及联合国 ILO 劳动法库、IRS W-8BEN 跨境税务门户与全球法定节假日计算引擎。

**本专题统计**：收录 **19** 条精选资源 ｜ GitHub 累计 **27,072** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、模式分野与核心信息差
- **独立承包商 (IC)**：成本 \$0~\$49/人/月，适合早期弹性协作。最大雷区是**错误分类 (Misclassification)**：若受固定坐班控制或单一收入依赖，在欧美（美国 FLSA、英国 IR35、德国假自雇法）极易被追缴数年雇主社保与重罚。
- **名义雇主 (EOR)**：由平台当地法人代签合规合同并缴税。关键信息差在于优选**自营直管实体（Deel、Remote）**而非转包中介，避免发薪延迟及跨国知识产权（IP）确权链条断裂。
- **自建主体**：单国全职满 15~20 人时，EOR 年费超当地公司维护成本，应迁回自营 Global Payroll。

### 二、费用对比与三大隐性吞金兽
- **明面月费**：Deel、Remote、Oyster 的 EOR 年付均为 \$599/人，Plane 为 \$499，亚太强项 Multiplier 低至 \$459（批量席位有 15%~25% 折扣空间）；IC 管理 \$29~\$49/月，或用 Flexile + Documenso + Invoify 开源栈免月费。
- **隐形成本**：① **FX 汇损（1.5%~3.5%）**：美元转本币点差常超月服务费；② **总雇佣成本（TEC）**：欧拉美雇主社保及强制 13/14 薪达基薪 35%~70%；③ **解雇与押金**：非美地区多禁随意解雇，需冻资 1~2 月押金及遣散费。

### 三、实操避坑铁律
美企向海外 IC 首付前须留存 **IRS W-8BEN/W-8BEN-E** 以豁免 30% 预扣税；研发合同须签双步 IP 转让；承包商发票须按里程碑/工时开具，严禁出现“底薪、带薪年假”等假雇佣敏感词。

## ⚡ 实操落地路线

1. 步骤 1：用工属性判定与全口径成本（TEC）测算 — 依据美国 DOL 经济现实测试及目标国成文法（ILO NATLEX / Deel Hiring Guides）排查假自雇风险，测算含雇主社保、强制 13/14 薪与法定假期的真实总成本。
2. 步骤 2：架构选型与平台商务谈判 — 非受控弹性岗位采用独立承包商（IC）方案；单国 15 人以下核心全职岗优先选择自营实体 EOR（Deel/Remote/Multiplier/Plane），重点谈判席位阶梯折扣、押金减免与 FX 汇率点差上限。
3. 步骤 3：双层知识产权确权与跨境税表留档 — 通过 EOR 或自托管 Documenso 签署含双步 IP 转让条款（IPAA）的本地化协议，并在首笔款项划付前强制采集海外承包商的 IRS W-8BEN（个人）或 W-8BEN-E（公司）表单留存备查。
4. 步骤 4：法定假期同步与结构化合规开票 — 在计薪与排班流中接入 Nager.Date 或 vacanza/holidays 动态剔除各国法定节假日；指导承包商通过 Invoify / GOBL 标准按项目里程碑或工时开具无雇佣敏感词的合规 Invoice。
5. 步骤 5：错误分类周期审计与实体毕业迁移 — 每半年审计长期全职承包商的持续服务期（超 12~18 个月高危地区及时转入 EOR），当单一国家 EOR 规模突破 15~20 人经济平衡点时注册本地子公司并平滑切换至 Global Payroll。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    A["跨国远程用工需求评估"] --> B{"工作性质与受控程度?"}
    B -->|"自主排期/项目交付/非排他"| C["独立承包商模式 (IC)"]
    B -->|"全职核心岗/强受控/需当地社保工签"| D{"单一国家团队规模?"}
    D -->|"1-15人 敏捷试水扩编"| E["名义雇主模式 (EOR)"]
    D -->|"15-20人+ 长期深耕"| F["自建海外子公司 + Global Payroll"]
    C --> C1["合规签约: Documenso + ICA与双步IP转让"]
    C1 --> C2["税务豁免留档: IRS W-8BEN / W-8BEN-E"]
    C2 --> C3["标准开票与结算: Invoify / GOBL / Flexile"]
    E --> E1{"区域布局与预算策略"}
    E1 -->|"全球自营实体/强IP保护"| E2["Deel / Remote ($599/月)"]
    E1 -->|"分布式福利测算/美企扁平计费"| E3["Oyster ($599) / Plane ($499)"]
    E1 -->|"亚太东南亚高性价比与ESOP"| E4["Multiplier ($459-$499/月)"]
    F --> F1["算薪与法定假引擎: PayrollEngine + Nager.Date"]
    C3 --> G["持续风控: ILO NATLEX & 错误分类定期审计"]
    E2 --> G
    E3 --> G
    E4 --> G
    F1 --> G
```

## 📚 精选索引表（共 19 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Nager.Date (Global Public Holidays Engine & Docker REST API)**](https://github.com/nager/Nager.Date) | 全球假期与劳动法规速查库 | `GitHub Repo` | 必看核心 | ⭐ 1.46k<br><sub>2026-12-28</sub> | 覆盖全球 200+ 国家与地区的顶级开源法定公共假期计算引擎与容器化 REST API，广泛用于跨国薪酬工作日核算、跨时区团队排班与自动化考勤系统。<br><sub>💡 支持全球 200+ 国家及州/省（ISO-3166-2 Subdivision）法定节假日、银行假与复活节/历法浮动假期的精确推算，既可作为 NuGet 离线库嵌入，也可通过官方 Dock…</sub> | `执行 docker run -e "EnableCors=true" -e "EnableIpRateLimiting=false" -p…` |
| 2 | [**GOBL — Go Business Language (Global E-Invoicing Standard)**](https://github.com/invopop/gobl) | 独立承包商协议与合规发票工具 | `GitHub Repo` | 必看核心 | ⭐ 327<br><sub>2026-12-23</sub> | 开源全球电子商业文档与跨境电子发票标准（Go 核心库 + JSON Schema），自动化处理多国税率计算、跨境反向征税与法定电子发票合规校验。<br><sub>💡 内置全球数十个司法辖区的增值税（VAT/GST）、跨境反向征税（Reverse Charge）、预扣税（Withholding Tax）与税号校验逻辑，支持一键转换为 Peppol、Fac…</sub> | `在 Go 项目中 go get github.com/invopop/gobl，使用命令行 gobl build / validate 对…` |
| 3 | [**Deel (Global EOR, Contractor & Payroll Platform)**](https://www.deel.com) | 全球 EOR 与跨国薪酬平台 | `Platform` | 必看核心 | —<br><sub>Active / Commercial…</sub> | 全球市场份额领先的一站式跨国名义雇主（EOR）、独立承包商合规签约与多币种薪酬发放平台，覆盖 150+ 国家/地区的自动化税务代扣、法定福利管理与工签支持。<br><sub>💡 拥有 130+ 国家自营法人实体（Owned Entities），集成 EOR（$599/人/月起）、承包商发薪（$49/人/月起，支持 150+ 货币与多元出金）、Global Payr…</sub> | `通过 https://www.deel.com 在线注册企业账户，按目标雇佣国实时生成本地化双语合同并绑定 ACH/电汇/多币种充值出金。` |
| 4 | [**ILO NATLEX (UN Global Labour & Social Security Law Database)**](https://natlex.ilo.org) | 全球假期与劳动法规速查库 | `Official Portal` | 必看核心 | —<br><sub>Active / UN Officia…</sub> | 联合国国际劳工组织（ILO）官方维护的全球劳动法与社会保障立法权威数据库，是核查各国真实法定权益、解雇限制与社保义务的最高级别一手官方信源。<br><sub>💡 收录全球 190+ 国家和地区官方颁布的劳动法典、解雇保护法、集体谈判、工时休假与社会保障法规原文及多语种摘要，按国家与法律主题精细索引。</sub> | `访问 https://natlex.ilo.org 按国家（Country Profiles）或主题（如 Termination of e…` |
| 5 | [**Remote (Remote.com Global HR & EOR)**](https://www.remote.com) | 全球 EOR 与跨国薪酬平台 | `Platform` | 必看核心 | —<br><sub>Active / Commercial…</sub> | 主打直营法人实体与铁壁级知识产权保护（IP Guard）的全球 EOR、承包商发薪及全球薪酬管理平台，以费率透明、无隐藏第三方分包加价著称。<br><sub>💡 坚持核心司法辖区 100% 自建直营实体而非转包第三方，独创 Remote IP Guard 双层知识产权转让机制确保跨国研发资产安全；EOR $599/人/月起，承包商管理 $29/人/…</sub> | `访问 https://www.remote.com 创建雇主工作区，利用内置成本计算器核算各国社保税费并发起自动化入职签约。` |
| 6 | [**Documenso (Open-Source E-Signature for Contractor Agreements)**](https://github.com/documenso/documenso) | 独立承包商协议与合规发票工具 | `GitHub Repo` | 强烈推荐 | ⭐ 16.2k<br><sub>2026-12-24</sub> | DocuSign 的头号开源替代方案，支持自托管数字证书电子签名工作流与 REST API，是远程企业低成本批量签署跨国承包商协议（ICA/NDA/IPAA/SOW）的核心基建。<br><sub>💡 提供具有加密数字证书与完整审计轨迹（Audit Trail）的合规电子签章，支持可复用合同模板（Templates）、批量发送 API 与 Webhook 回调，完美衔接承包商入职签约与发…</sub> | `通过 Docker 一键自托管部署（github.com/documenso/documenso），上传标准独立承包商协议（ICA）、保密…` |
| 7 | [**Invoify (Open-Source Contractor Invoice Generator)**](https://github.com/al1abb/invoify) | 独立承包商协议与合规发票工具 | `GitHub Repo` | 强烈推荐 | ⭐ 6.42k<br><sub>2026-08-24</sub> | 轻量级 MIT 开源 Web 端独立承包商发票生成器，无需重型数据库即可快速制作并导出符合跨境财务审计规范的多币种商业发票（PDF/JSON/CSV）。<br><sub>💡 基于 Next.js、TypeScript 与 Shadcn UI 构建，纯浏览器端本地持久化的隐私优先设计，内置多币种、税费/折扣行项、付款银行/SWIFT 信息栏及多套现代商业 PDF…</sub> | `克隆 https://github.com/al1abb/invoify 后执行 npm install && npm run dev 本…` |
| 8 | [**Vacanza Python Holidays (Global Statutory Holidays Library)**](https://github.com/vacanza/holidays) | 全球假期与劳动法规速查库 | `GitHub Repo` | 强烈推荐 | ⭐ 2.06k<br><sub>2026-12-29</sub> | Python 生态事实标准的全球国家及州/省法定节假日高速离线计算库，支撑跨国薪酬批处理、带薪休假（PTO）自动扣减与 AI Agent 跨国日程调度。<br><sub>💡 覆盖 140+ 国家及细分省/州政府法定假日、金融交易所休市日与多语言本地化假日名称，纯本地字典式即时动态推算，零外部 API 网络延迟与断网风险。</sub> | `执行 pip install holidays 后在算薪或排班脚本中调用 import holidays; country_holiday…` |
| 9 | [**Payroll Engine (Multi-Country Open-Source Payroll Framework)**](https://github.com/Payroll-Engine/PayrollEngine) | 薪酬自动化 API 与 MCP 生态 | `GitHub Repo` | 强烈推荐 | ⭐ 143<br><sub>2026-12-01</sub> | 开源多租户、多国法规驱动型薪酬计算底层框架，专为构建跨国算薪 SaaS、自研本地化薪酬规则引擎与可审计工资单流水线而设计。<br><sub>💡 采用核心算薪引擎与国家税法规则层（JSON Regulation Layers）解耦的 API-First 架构，内置低代码规则脚本与自动化薪酬回归测试套件，避免硬编码多国复杂个税社保逻辑。</sub> | `克隆仓库后基于 .NET SDK 与 SQL Server / Docker 启动后端引擎服务，通过 REST API 或 CLI 导入各…` |
| 10 | [**Deel Global Hiring Guides (150+ Countries Labor & Tax Reference)**](https://www.deel.com/global-hiring-guides) | 全球假期与劳动法规速查库 | `Guide` | 强烈推荐 | —<br><sub>Active / Continuous…</sub> | 覆盖全球 150+ 国家/地区的免费结构化跨国雇佣实操百科全书，逐国拆解雇主社保税负、法定带薪假期、13/14 薪惯例及解雇遣散合规红线。<br><sub>💡 免费公开全球 150+ 国家/地区的结构化劳动合规卡片，涵盖雇主法定社保税率区间、最低工资、标准工时与加班倍率、试用期上限、13/14 薪强制惯例、产假/年假天数及法定解雇通知期与遣散费规…</sub> | `访问 https://www.deel.com/global-hiring-guides 按目标国家检索并横向对比不同人才市场的真实税负溢…` |
| 11 | [**Multiplier (APAC-Strong Global EOR & ESOP)**](https://www.usemultiplier.com) | 全球 EOR 与跨国薪酬平台 | `Platform` | 强烈推荐 | —<br><sub>Active / Commercial…</sub> | 总部位于新加坡的高性价比全球 EOR、跨国承包商发薪与全球员工期权（ESOP）合规平台，在亚太（APAC）与新兴市场拥有深厚本地实体与价格优势。<br><sub>💡 EOR 年付 $459/人/月起（月付 $499 起）、承包商 $40/人/月起，在新加坡、印度、东南亚、日韩及欧洲具备极快入职时效，并原生提供跨国员工期权（Global ESOP）合规授…</sub> | `在 https://www.usemultiplier.com 预约或开通企业控制台，配置多国发薪实体、跨境承包商批量结算与 ESOP 计…` |
| 12 | [**Oyster HR (Distributed Hiring & EOR Platform)**](https://www.oysterhr.com) | 全球 EOR 与跨国薪酬平台 | `Platform` | 强烈推荐 | —<br><sub>Active / Commercial…</sub> | 专为分布式与远程优先（Remote-First）团队打造的全球雇佣与福利合规平台，提供直观的跨国总雇佣成本测算、本地化福利包定制与全球薪酬发放。<br><sub>💡 覆盖 180+ 国家/地区（EOR $599/人/月起，承包商 $29/人/月起），内置高口碑 Country Explorer 总雇佣成本（TEC）模拟器与区域竞争力福利包（本地商业医保…</sub> | `通过 https://www.oysterhr.com 使用免费跨国雇佣成本测算器，在线编排跨国 Offer、法定福利与月度统一账单。` |
| 13 | [**Plane (Formerly Pilot — Flat-Rate Global Payroll & EOR)**](https://plane.com) | 全球 EOR 与跨国薪酬平台 | `Platform` | 强烈推荐 | —<br><sub>Active / Commercial…</sub> | 由原 Pilot 品牌升级而来的全球薪酬与 EOR 平台，专为美国母公司管理本土员工及海外远程团队设计，采用按月按需、无隐藏绑定费的扁平化计价。<br><sub>💡 扁平透明定价且无强制长期锁定期：基础 HRIS $0、美国本土 W-2 多州发薪 $19/人/月、240+ 国家承包商仅按实际发薪月计费（$39/人/月，自动处理 W-8/W-9 与 10…</sub> | `通过 https://plane.com 接入企业银行账户，统一在单一仪表盘运行美国本土员工 W-2 工资单与海外承包商/EOR 结算。` |
| 14 | [**U.S. DOL Independent Contractor Misclassification Portal (FLSA)**](https://www.dol.gov/agencies/whd) | 全球假期与劳动法规速查库 | `Official Portal` | 强烈推荐 | —<br><sub>Active / US Governm…</sub> | 美国劳工部工资与工时司（WHD）关于“独立承包商与雇员错误分类”的官方执法标准门户，为跨国远程团队隔离假雇佣（Misclassification）法律风险提供权威标尺。<br><sub>💡 系统解析《公平劳动标准法》（FLSA）项下判定真独立承包商与假自雇雇员的“经济现实测试（Economic Reality Test）”六大维度（工作控制度、自主盈亏机会、技能独立性、关系永…</sub> | `查阅 https://www.dol.gov/agencies/whd 中的 Misclassification 合规指引，在拟定跨国承包…` |
| 15 | [**Apideck Unified HRIS & Payroll API / MCP**](https://www.apideck.com) | 薪酬自动化 API 与 MCP 生态 | `MCP Server` | 前沿追踪 | —<br><sub>Active / Commercial…</sub> | 聚合全球 60+ 主流 HRIS 与薪酬系统的统一数据 API 及官方 MCP Server，消除跨国集团多供应商算薪系统异构对接的维护负担。<br><sub>💡 一次对接即可标准化读写 Deel、Gusto、BambooHR、Workday、HiBob 等 60+ 系统的员工、工资单与休假对象，并提供 https://mcp.apideck.dev…</sub> | `在 https://www.apideck.com 配置目标 HRIS/Payroll 连接器，通过统一 REST SDK 或 MCP S…` |
| 16 | [**Deel Official CLI & MCP Server Ecosystem**](https://github.com/letsdeel/deel-cli) | 薪酬自动化 API 与 MCP 生态 | `MCP Server` | 前沿追踪 | ⭐ 0<br><sub>2026-12-29</sub> | Deel 官方开源命令行客户端及远程 Model Context Protocol (MCP) 服务生态，将全球 EOR 合同、承包商账单、休假与合规接口原生暴露给 AI Agent 与自动化脚本。<br><sub>💡 开源官方 CLI 并配套官方远程 MCP Server 端点（https://api.letsdeel.com/mcp），允许 Claude/Cursor/Antigravity 等 AI…</sub> | `从 GitHub 安装 letsdeel/deel-cli 或在 MCP 客户端配置 https://api.letsdeel.com/m…` |
| 17 | [**Cure53 Open-Source Consultant & Contractor Contracts (MSA/NDA)**](https://github.com/cure53/Contracts) | 独立承包商协议与合规发票工具 | `GitHub Repo` | 进阶扩展 | ⭐ 449<br><sub>2026-01-05</sub> | 著名技术研究机构 Cure53 开源的跨国技术顾问与独立承包商英文合同模板集（含 MSA 与 NDA），为远程软件研发与安全咨询外包提供务实的协议范本。<br><sub>💡 由德国知名技术安全咨询机构在真实跨国 B2B 项目中打磨并公开的英文主服务协议（MSA）与双向/单向保密协议（NDA）模板，语言直白清晰，无冗余法务陷阱。</sub> | `直接查阅或 Fork 仓库中的合同文本模板，结合目标司法辖区管辖法与双步知识产权转让条款裁剪为跨国技术承包商签约底稿。` |
| 18 | [**Oyster Public API**](https://docs.oysterhr.com) | 薪酬自动化 API 与 MCP 生态 | `Data/API` | 进阶扩展 | —<br><sub>Active / Official A…</sub> | Oyster HR 官方开放 API 文档中心，提供跨国花名册、薪酬批次、账单明细与假期数据的编程化读取与工作流集成能力。<br><sub>💡 支持通过 OAuth2 安全拉取全球受雇人员与承包商档案（Engagements）、历史与待发薪资批次（Payrolls）、费用报销及休假审批流状态。</sub> | `访问 https://docs.oysterhr.com 创建开发者应用获取 Client ID/Secret，对接企业内部 BI、财务总…` |
| 19 | [**Remote Public API & Webhooks**](https://developers.remote.com) | 薪酬自动化 API 与 MCP 生态 | `Data/API` | 进阶扩展 | —<br><sub>Active / Official A…</sub> | Remote 官方开发者门户与开放 REST API，支持企业将全球雇佣入职、考勤休假、报销审批及各国用工成本估算深度嵌入自有内部系统。<br><sub>💡 提供标准化 RESTful 端点、OAuth 2.0 合作方鉴权及实时事件 Webhooks，支持自动化触发跨国 EOR 入职、同步假期余额、提交费用报销单与对账 ERP 系统。</sub> | `在 Remote 控制台生成 API Token，参照 https://developers.remote.com 调用 /v1/empl…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] AI Agent 原生薪酬与合规编排（MCP 化）：追踪 Deel MCP Server 与 Apideck Unified HRIS MCP 在自动核验跨境发票、触发里程碑算薪及汇率异常巡检中的生产落地。
- [ ] 欧盟《平台工作指令》(EU Platform Work Directive) 全面执行：雇佣关系“法律推定”与举证责任倒置将加速欧洲远程独立承包商向合规 EOR 或伞形公司迁移。
- [ ] 全球强制实时电子发票（CTC /欧盟 ViDA / Peppol）合流：跨国 B2B 承包商结算正从静态 PDF 转向以 GOBL 等开源标准为底座的可编程税务合规结构化文档。
- [ ] 受监管稳定币（USDC/PYUSD）与本地法币清算网融合：在高通胀与外汇管制新兴市场，稳定币即时出金正大幅压缩传统 SWIFT 电汇时延与 1.5%~3.5% 的汇率加点损耗。
- [ ] EOR 市场费率解构与“直营实体”洗牌：$599 传统锚定月费受扁平化新锐平台与模块化按需计费冲击，直营法人实体（Owned-Entity）覆盖率成为企业采购首要风控指标。
- [ ] 全球远程员工期权与虚拟股权（Global ESOP / Phantom Equity）自动化：追踪 Multiplier ESOP 与 Antiwork Flexile 等将跨境发薪与动态分红/行权税务合规合一的新范式。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
