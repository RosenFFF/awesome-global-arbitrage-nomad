# 📥 未来更新留空区与定时发现池 — Awesome Global Business Setup, Cross-Border Payments, Tax & Digital Nomad

[← 返回 README](README.md) · [📋 全量索引表](INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-global-arbitrage-nomad/)

> 最后同步时间：`2026-12-29`。本文件用于集中管理后续新增条目、各方向追踪清单以及每周 GitHub Actions 自动发现的新项目候选。

## 1. 顶层预留主题槽位（Reserved Slots）

| 槽位 ID | 目标分类 | 预留扩展方向 | 当前状态 | 说明 |
| :--- | :--- | :--- | :-: | :--- |
| `GLB-01` | `digital-nomad-visas-official` | 2026–2027 各国数字游民签证收入门槛与免税期最新变动表 | 🟡 待补充 | 对照日本、西班牙、葡萄牙、泰国 DTV、阿联酋最新政策 |
| `GLB-02` | `international-tax-compliance` | 非美国居民 Single-Member LLC Form 5472 + 1120 年度申报核对清单 | 🟡 待补充 | 避免漏报引发高额罚款的合规提醒 |

## 2. 定时巡检自动发现候选池（Auto-Discovered Inbox）

> 🟢 当前候选池为空。每周一定时工作流（或手动运行 `scheduled-update.yml`）会自动将新发现的高星项目填充到此处与 `data/pending_inbox.json`。

## 3. 手动快速录入模板（复制到 `data/catalog.json` 对应分类后运行 `python scripts/render_docs.py`）

```json
{
  "id": "custom-01",
  "name": "待补充项目或文章名称",
  "url": "https://github.com/owner/repo",
  "github_repo": "owner/repo",
  "category_id": "us-llc-incorporation",
  "category_title": "美国公司 (Wyoming/Delaware LLC) 官方自助注册与 EIN 指南",
  "subcategory": "子分类名",
  "resource_type": "GitHub Repo",
  "summary": "一句话清晰说明核心价值与适用场景",
  "highlights": "关键亮点或实测指标",
  "tags": [
    "Tag1",
    "Tag2"
  ],
  "author_or_org": "作者或机构",
  "year_or_status": "2026",
  "install_or_usage": "可选安装命令或入口",
  "recommended_level": "强烈推荐"
}
```

## 4. 12 大分类细分追踪清单（Watchlist）

### 01. 美国公司 (Wyoming/Delaware LLC) 官方自助注册与 EIN 指南

- [ ] FinCEN BOI 豁免新规落地后美国商业银行（Mercury / Relay）自身 KYC/CDD 受益所有人穿透审查标准的联动收紧趋势
- [ ] IRS 现代化电子申报系统（MeF）对非居民外资独资 LLC 在线电子提交 Form 5472 + Pro-Forma Form 1120 的官方开放进展
- [ ] Delaware 州议会上调 LLC 年度固定税（$300 涨至 $400）后其他热门免税州（Wyoming / New Mexico）的规费与隐私法案动态
- [ ] Mercury、Relay 与 Wise Business 对非美国居民控股 LLC 的居住国白名单、实际办公地址证明（Proof of Address）风控演进
- [ ] Stripe 与美国各州税务局针对非居民美国 LLC 的 1099-K 交叉核验及各州销售税经济联结（Economic Nexus）自动代扣门槛变化
- [ ] 开源跨境合规工具链与自动化记账 Agent 对外资穿透实体（Disregarded Entity）关联交易台账的自动生成支持

### 02. 香港、新加坡、英国与迪拜自由区公司架构及官方入口

- [ ] OECD 支柱二（Pillar Two）15% 全球最低企业税率在香港、新加坡及阿联酋针对大型跨国集团（营收 ≥7.5 亿欧元）的本土最低补足税（DMTT）扩围动向
- [ ] 英国《经济犯罪与企业透明度法案》（ECCTA）后续阶段：全面收紧授权企业服务提供商（ACSP）备案与纯软件数字化财报强制提交（iXBRL）
- [ ] 阿联酋联邦企业税小型企业税收减免（Small Business Relief，营收 ≤300 万迪拉姆免税政策窗口至 2026 年底）到期后的自由区轻量主体切换策略
- [ ] 香港特区政府引入外地公司迁册来港机制（Company Re-domiciliation Regime）及公司注册处唯一业务识别码（UBI）跨部门开放 API 进展
- [ ] 加密资产申报框架（CARF）与 CRS 2.0 在香港、新加坡及阿联酋（2027-2028 首批交换周期）对离岸控股及数字资产账户透明度的穿透影响
- [ ] 基于 MCP 协议的多法域工商查册智能体与全球实益所有权数据标准（BODS）自动化合规审计工作流演进

### 03. 爱沙尼亚电子居民 (e-Residency) 与欧盟全远程数字公司

- [ ] 爱沙尼亚无卡化电子居民（Cardless e-Residency）纯移动端生物识别核验与发证落地进展，追踪何时彻底告别首次使领馆线下取卡与物理 USB 读卡器。
- [ ] 2027 年 1 月 1 日起 e-Residency 国家申请规费上调（由 €150 调至 €165）及全球使领馆/外包取卡点（Pick-up Locations）覆盖网络变动。
- [ ] 欧盟数字身份钱包（EUDI Wallet / eIDAS 2.0）正式商用与爱沙尼亚 Open eID、Smart-ID 在欧盟 27 国银行 KYC 及政务跨国互认中的无缝衔接。
- [ ] 欧盟“数字时代增值税（ViDA, VAT in the Digital Age）”立法分阶段实施对跨境 SaaS 与电商实时数字报税、强制结构化电子发票（e-Invoicing）及扩展型 OSS 单一登记的影响。
- [ ] 爱沙尼亚 22%（22/78）分红企业所得税率与 24% 标准增值税率的财政周期评估，持续监控是否新增针对未分配利润或特定行业的附加税种。
- [ ] 各国税务机关针对数字游民与全远程一人公司（Solopreneur OÜ）的“实际管理机构（PoEM）”及受控外国企业（CFC）信息交换（CRS/DAC）穿透执法趋势。

### 04. 跨境商业银行、多币种 Fintech 账户与企业虚拟卡矩阵

- [ ] AI Agent 专属可编程虚拟卡与机器支付协议（Agentic Payments）：追踪 Mercury AI Agent 预算卡、Stripe Machine Payments 与 Lithic 实时授权流（ASA）在智能体自主算力采购中的单次动态授信（JIT Funding）演进。
- [ ] 美国 BaaS（银行即服务）穿透式合规与非居民 LLC 审核风向：持续关注美联储与 FDIC 对底层持牌合作银行（Column N.A.、Choice Financial Group、Thread Bank）的 KYC/AML 穿透监管及实际经营地址核验标准升级。
- [ ] 合规稳定币企业司库轨道（USDC/PYUSD）与多币种本地 IBAN 融合：追踪 Stripe（Bridge）、Airwallex、Revolut 与 Payoneer 在 B2B 稳定币秒级跨境清算与法币本地账户自动双向兑付上的牌照落地。
- [ ] 企业级银行 MCP Server 与 AI 司库自动化权限标准：关注 Airwallex AgentOS、Mercury CLI/MCP 等工具在只读审计令牌、字段白名单脱敏与财务 ERP 自动对账上的标准化进展。
- [ ] 全球跨境税务透明化与美企离岸申报联动：跟踪 CRS 2.0 覆盖扩展、美国外资独资 LLC 强制税务申报（IRS Form 5472）以及 FinCEN 实益所有权（BOI）针对外国注册实体的最新豁免与申报细则。
- [ ] 新兴市场实时支付网络零中间行直连（FedNow / SEPA Instant / PIX）：关注多币种 Fintech 平台对全天候秒级本地清算网络的覆盖深度与外币直扣虚拟卡返现政策变动。

### 05. 全球收单网关、MoR 免税号平台与合规结汇路径

- [ ] 后 Lemon Squeezy 时代的 MoR 格局洗牌：追踪 2027-03-31 全面停服窗口期前，存量数字商品与独立开发者向 Stripe Managed Payments、Polar.sh、Creem 与 Paddle 迁移后的费率博弈及交付工具链补齐。
- [ ] Agentic Commerce 与支付 MCP 标准化：持续关注 Stripe Remote MCP (mcp.stripe.com)、Paddle MCP 及 Polar.sh 按次 Agent 调用微计量（Micro-metering）在自主智能体商业闭环中的规模化落地。
- [ ] 企业级稳定币合规清算轨（USDC / PYUSD B2B Rails）：追踪 Stripe Bridge 稳定币网络及主流 MoR/跨境平台将链上稳定币实时清算与持牌法币出入金（On/Off-Ramp）合规融合的低汇损路径。
- [ ] 欧盟 ViDA 改革与全球数字服务税（DST）实时化：关注欧盟“数字时代增值税”（ViDA）强制实时电子发票及东南亚/印度非居民数字税严管对直连收单商户自报税合规成本的冲击。
- [ ] 开源支付编排层（Payment Orchestration）下沉：追踪 Juspay Hyperswitch 等 Rust 开源支付路由网关在中小型 AI SaaS 出海团队中的普及，以对冲单一收单行风控误杀并提升跨区授权率。
- [ ] 中国数字服务出口外汇便利化新政：关注国家外汇管理局（SAFE）数字外管平台针对高频碎片化 AI SaaS 订阅收入的电子结算单自动核验与跨境人民币直结试点扩展。

### 06. 实时汇率 API、跨境汇款费率比价与开源多币种财务工具

- [ ] G20 跨境支付路线图与世界银行 SDG 2030 目标（将全球汇款综合成本压降至 3% 以内并消除 >5% 高损耗走廊）的监管落地进展
- [ ] 各国央行快速支付系统直连互通（如国际清算银行 BIS 主导的 Project Nexus 多边即时跨境结算网络）对传统 SWIFT 代理行模式的替代
- [ ] 合规法币锚定稳定币（USDC / EURC / PYUSD）在 B2B 跨境贸易结算与链上外汇流动性池（On-chain FX AMM）中的低点差清算走廊演进
- [ ] 基于 Model Context Protocol (MCP) 的 AI CFO 智能体：结合实时汇率流、远期锁汇报价与企业应付账款账期的自动化择时换汇执行
- [ ] 开源多币种财务软件与开放银行标准（欧盟 PSD3 / 北美 FDX）及跨境多币种账户（Wise / Revolut / Airwallex Webhook）的原生实时对账集成
- [ ] 嵌入式外汇基础设施（Embedded FX API）提供的锁汇（Guaranteed FX Rate）与微型自动化外汇风险对冲能力向中小出海 SaaS 普及

### 07. 全球 40+ 国官方数字游民签证与远程居留申请直通车

- [ ] 亚太数字游民签证持续扩容与审查动态：追踪菲律宾 Digital Nomad Visa 落地实施细则、日本特定活动游民签是否放宽非免签国与续签限制，以及泰国 DTV 各领区对存款持有期与软实力证明的核验收紧趋势。
- [ ] 欧盟法定最低工资（SMI）年度上调连锁反应：西班牙数字游民签（挂钩 200% SMI）与葡萄牙 D8 签（挂钩 4 倍最低工资）的月收入流水门槛每年 Q1 自动上浮，需按递签当年最新官方公报复核欧元流水基线。
- [ ] 申根区 EES 生物识别系统与 ETIAS 电子旅行授权落地影响：关注数字化边境停留天数自动核算对“免签或持申根签入境后在西班牙 UGE-CE 或克罗地亚境内直转数字游民居留”时间窗口的实操冲击。
- [ ] 跨境远程税务套利收口与 CRS 2.0 / 加密资产穿透监管：持续跟踪西班牙贝克汉姆法案（Beckham Law 24% 固定税率）对自由职业者的适用边界、葡萄牙 IFICI（原 NHR 升级版）科研创新税惠细则及各国 183 天税务居民稽查动态。
- [ ] 跨国名义雇主（EOR）合同在移民局审批中的合规穿透：关注西、葡、意、阿联酋等国领事馆与移民局对 Deel、Remote 等第三方 EOR 平台雇佣合同背后真实境外业务实体的穿透核验标准。
- [ ] 开源全球移民政策实时监测 API 与 AI DIY 预审工具：追踪 GitHub 社区基于各国 .gov 移民局公报构建的多语种签证政策变更爬虫、海牙认证时效排期计算器与自动化材料合规校验 Agent。

### 08. 地理购买力套利 (Geoarbitrage)、全球生活成本与宜居指数

- [ ] 全球数字游民签证（Digital Nomad Visa）与属地免税政策动态演进：重点追踪西班牙、葡萄牙、泰国（DTV 签证）、马来西亚（DE Rantau）、日本等国居留门槛与 183 天税务居民全球征税豁免细则的变化。
- [ ] 低轨卫星互联网（Starlink Roam / Direct-to-Cell）对偏远高宜居地带的套利解锁：打破传统固网光纤覆盖限制，使海岛、高山及超低生活成本乡村地区具备稳定低延迟跨国音视频办公能力。
- [ ] AI 驱动的多维动态候鸟迁徙引擎：融合实时汇率波动、机票价格、季节性 AQI 历史预测、短租月度折扣与免签停留天数限制的自动化跨国生活组合优化 Agent。
- [ ] 新兴城市“数字游民绅士化（Nomad Gentrification）”监管反噬：持续监测里斯本、墨西哥城、巴厘岛、清迈等热门套利地因外籍高薪远程人群涌入引发的本地房租暴涨与短租限令。
- [ ] 跨境多币种金融基建与链上稳定币合规化：追踪多币种账户（如 Wise / Revolut）结汇损耗压缩、USDC/USDT 消费卡合规演进以及 CRS 税务信息交换对跨国资金流转成本的影响。
- [ ] 气候变化下的全球宜居度重定价：在极端热浪与跨境季节性烟霾常态化背景下，高海拔温带低成本城市（如拉美高原城市、外高加索及巴尔干半岛）的长期宜居溢价上升趋势。

### 09. 全球漫游 eSIM 比价、海外实体号保号、全球医保与差旅工具

- [ ] GSMA SGP.32 新一代远程 eSIM 规范落地：打破消费级扫码限制，实现多国运营商 Profile 自动化远程静默下发与切换
- [ ] 手机直连低轨卫星漫游商业化（Starlink Direct to Cell / AST SpaceMobile）：消除跨洋航行、无人区与极端灾害场景下的通信盲区
- [ ] 海外金融机构反欺诈升级与 Passkeys 普及：从传统 SMS 2FA 向硬件密钥及运营商 SIM Swap 实时风控 API 迁移的合规演进
- [ ] AI Agent 原生差旅自动化协议（MCP 航班/酒店/里程搜索网关）：如 AirTrail MCP 与实时余票聚合接口驱动的自然语言动态改签与套利
- [ ] 欧盟 ETIAS 电子旅行授权系统与全球数字化电子边境（e-Gates / Digital Travel Credentials）全面启用后的免签合规新规
- [ ] 跨境多币种虚拟卡/稳定币支付与全球 eSIM API 的深度耦合：面向出海团队与隐私旅行者的免 KYC/轻量化即时通信分发网络

### 10. 跨境税务合规基石：W-8BEN、Form 5472、欧盟 VAT 与税务居民规则

- [ ] 欧盟 ViDA (VAT in the Digital Age) 数字化增值税改革分阶段落地：单点 VAT 注册扩围与跨境 B2B 强制实时电子发票（e-Invoicing）时间表。
- [ ] OECD CARF（加密资产报告框架）与 CRS 2.0 修订版在全球离岸与在岸金融中心的生效进展，涵盖电子货币、跨境金融科技账户与 Web3 收款自动情报交换。
- [ ] 美国 IRS 对外资穿透实体（Foreign-Owned US Disregarded Entities）Form 5472 现代电子化申报（MeF）接口开放进展及跨境关联资金流自动化稽查。
- [ ] 新兴市场对非居民跨境 SaaS 与 AI API 订阅的数字服务税/增值税（Digital Services VAT/GST）零门槛征税扩围趋势（东南亚、拉美与印度 OIDAR 新规）。
- [ ] OECD 全球反税基侵蚀规则（支柱二 15% 全球最低企业税与 QDMTT）对香港、新加坡、爱尔兰及阿联酋等跨国轻资产控股架构的影响。
- [ ] 结合 Stripe Tax API、欧盟 VIES 接口与 Peppol 电子发票网络的 AI 原生跨境财税合规 Agent 与开源自动对账工作流演进。

### 11. 全球远程雇佣 (EOR)、跨国薪酬发放与合规承包商协议

- [ ] AI Agent 原生薪酬与合规编排（MCP 化）：追踪 Deel MCP Server 与 Apideck Unified HRIS MCP 在自动核验跨境发票、触发里程碑算薪及汇率异常巡检中的生产落地。
- [ ] 欧盟《平台工作指令》(EU Platform Work Directive) 全面执行：雇佣关系“法律推定”与举证责任倒置将加速欧洲远程独立承包商向合规 EOR 或伞形公司迁移。
- [ ] 全球强制实时电子发票（CTC /欧盟 ViDA / Peppol）合流：跨国 B2B 承包商结算正从静态 PDF 转向以 GOBL 等开源标准为底座的可编程税务合规结构化文档。
- [ ] 受监管稳定币（USDC/PYUSD）与本地法币清算网融合：在高通胀与外汇管制新兴市场，稳定币即时出金正大幅压缩传统 SWIFT 电汇时延与 1.5%~3.5% 的汇率加点损耗。
- [ ] EOR 市场费率解构与“直营实体”洗牌：$599 传统锚定月费受扁平化新锐平台与模块化按需计费冲击，直营法人实体（Owned-Entity）覆盖率成为企业采购首要风控指标。
- [ ] 全球远程员工期权与虚拟股权（Global ESOP / Phantom Equity）自动化：追踪 Multiplier ESOP 与 Antiwork Flexile 等将跨境发薪与动态分红/行权税务合规合一的新范式。

### 12. 全球数字游民社区、跨境套利经典案例与开源合集

- [ ] AI Agent 驱动的签证与旅居合规自动化（基于 Model Context Protocol 的全球数字游民签证门槛、申根/税务居留滚动天数与认证共居房源实时查询 MCP Server 生态）
- [ ] 亚洲数字游民签证新一轮竞争（泰国 DTV 5年多次签落地后引发的周边政策跟进，包括日本特定活动数字游民签配套优化、印尼 E33G 续签简化及马来西亚 DE Rantau 扩容）
- [ ] 一人公司（Solopreneur）+ AI Agent 工作流对传统跨境远程雇佣的替代（从应聘欧美全远程岗位转向独立构建全球微 SaaS 与自动化内容现金流）
- [ ] 中国乡村数字游民基地 2.0 产业化演进（从大理野生聚落与安吉 DNA 空间运营，升级为地方算力补贴、出海创投孵化器与共居公社深度绑定的产业社区）
- [ ] 全球税务透明化（CRS 2.0）与非定居者免税红利退潮（如葡萄牙旧版 NHR 转向严苛的 IFICI 后，高收入数字游民的离岸架构与 183 天税务居民合规重构）
- [ ] 快闪城市（Pop-up Cities）与网络州（Network State）线下实验常态化（如 Zuzalu 衍生聚落、清迈 4Seas/山海坞等融合 AI、Web3 与开源硬件极客的周期性共创营地）
