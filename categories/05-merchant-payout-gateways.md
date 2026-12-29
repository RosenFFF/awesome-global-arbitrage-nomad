# 05. 全球收单网关、MoR 免税号平台与合规结汇路径

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-global-arbitrage-nomad/#cat=merchant-payout-gateways) · [📥 待补充留空区](../BACKLOG.md)

> 系统梳理全球信用卡与本地支付直连收单网关（Stripe 美/港/英主体、Adyen、Checkout.com）、代缴全球数字税 VAT/GST 的 MoR 免税号平台（Paddle、Polar.sh、Creem、Dodo Payments 及 Lemon Squeezy 2027 停服迁移方案）、开源支付编排与计量计费底座（Hyperswitch、Lago、MCP），以及中国软件出口与外贸 B2B 阳光合规外汇结算通道（SAFE 数字外管申报、Airwallex、万里汇、XTransfer 等）。

**本专题统计**：收录 **18** 条精选资源 ｜ GitHub 累计 **76,941** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、 收单网关与 MoR 费率架构对比
- **MoR 免税号平台（零海外主体冷启动）**：平台作为名义卖方代缴全球 VAT/GST 与美国销售税。**关键预警**：Lemon Squeezy 已被 Stripe 整合停收新户，将于 **2027-03-31 停服**；欧美主体可转 `Stripe Managed Payments`，国内团队应迁往 **Paddle**（5%+$0.50，0%国际卡费，强于B2B发票）、**Polar.sh**（开源AI计量，最低 3.4%+$0.30，非美卡+1.5%）或 **Creem**（3.9%+$0.40 无月费、0%国际卡费）。
- **直连收单网关（自担税务，低成本高控权）**：**Stripe** 美区（2.9%+$0.30，国际卡+1.5%）生态最全且支持 ACH 免费提现；英区刷英国卡低至 1.5%+20p；港区（3.4%+HK$2.35）跨币种提现易遭 2% 强转汇损。月流水超 **$30 万** 时，应升级 **Adyen** / **Checkout.com** 的 **Interchange++**（交换费+卡组费+~0.5%），并用开源 `Hyperswitch` 做多网关防封路由与原币种结算。

### 二、 软件出口与外贸合规结汇避坑
1. **收结分离防冻卡**：将收单款原币归集至 **Airwallex**、**万里汇** 或 **XTransfer** 的海外本地虚拟账户省去电汇费；严禁走非持牌场外换汇，杜绝黑资司法冻卡。
2. **突破个人5万美元限额**：以国内服务贸易/软件企业主体，凭平台结算单与合同走外汇局（SAFE）**服务贸易软件出口**通道阳光结汇，不占个人额度且享出口免税；并开启 3DS2 将拒付率严控在 **0.65%** 以下。

## ⚡ 实操落地路线

1. 阶段一（零海外主体冷启动，0→$10k MRR）：直接接入 Paddle、Polar.sh 或 Creem 等 MoR 免税号平台，由平台全自动代收代缴全球 100+ 国数字税（VAT/GST），出金绑定 Payoneer 或万里汇（WorldFirst）快速跑通全球首单闭环。
2. 阶段二（海外主体与成本优化，$10k→$100k MRR）：设立美国（Delaware/Wyoming LLC）或英国/香港主体开通 Stripe（或启用 Stripe Managed Payments），配合开源 Lago 构建 AI Token/按量混合计费系统，将综合通道费率从 5%+ 压降至 2.9%~3.5%。
3. 阶段三（企业级多网关路由，>$300k/月）：部署开源支付编排引擎 Juspay Hyperswitch，聚合 Adyen、Checkout.com 与 Stripe，切入 Interchange++ 透明费率，启用动态 3DS2 风控（严控拒付率 <0.65%）与通道故障秒级切换。
4. 阶段四（原币种归集消除强转汇损）：在 Airwallex（空中云汇）开立美（ACH）、欧（SEPA）、英（FPS）、港等本地多币种虚拟银行账户，承接上游收单网关 Like-for-Like 原币种无损结算，并用外币企业卡直接支付海外云算力与 API 供应商成本。
5. 阶段五（SAFE 服务贸易/外贸阳光结汇闭环）：以具备“技术进出口/软件服务”经营范围的国内公司为主体，凭平台结算单（Settlement Report）、订单流水或 B2B 合同，通过 Airwallex / XTransfer / 万里汇走国家外汇管理局（SAFE）服务贸易或货物贸易通道阳光结汇至国内对公账户，突破个人年度 5 万美元限额并享受软件出口免税政策。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    Buyer["全球买家 (信用卡 / Apple Pay / 本地支付)"] --> Stage{"业务阶段与主体架构"}
    Stage -->|"零海外主体 / 冷启动SaaS"| MoR["MoR免税号平台 (Paddle / Polar.sh / Creem)"]
    Stage -->|"美港英主体 / 成长期"| PSP["聚合收单网关 (Stripe US/UK/HK + Lago计费)"]
    Stage -->|"月流水超30万美元 / 企业级"| Orch["开源支付编排 (Juspay Hyperswitch)"]
    Orch --> Acq["直连收单行 Interchange++ (Adyen / Checkout.com)"]
    MoR -->|"自动代缴全球 VAT/GST"| Pool["多币种本地虚拟账户归集 (Airwallex / 万里汇 / Payoneer)"]
    PSP -->|"Stripe Tax / 自报税 + 原币提现"| Pool
    Acq -->|"Like-for-Like 原币种无损清算"| Pool
    Pool -->|"SaaS软件出口 / 平台结算单"| FX1["服务贸易阳光结汇 (SAFE申报 / 不占个人5万额度)"]
    Pool -->|"外贸B2B / 定制软件合同"| FX2["B2B外贸合规结汇 (XTransfer / 连连国际)"]
    FX1 --> Bank["国内企业对公账户 / 完税免税入账 (CNY)"]
    FX2 --> Bank
```

## 📚 精选索引表（共 18 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Juspay Hyperswitch（Rust 企业级开源支付编排与多网关路由引擎）**](https://github.com/juspay/hyperswitch) | 开源支付编排与计费架构 | `GitHub Repo` | 必看核心 | ⭐ 47.1k<br><sub>2026-12-29</sub> | 高性能开源模块化支付交换机（Payment Switch），用单一标准化 API 同时连接 Stripe、Adyen、Checkout.com、Paddle、Airwallex 等数十家全球收单与出金通道。<br><sub>💡 Rust 编写带来极低延迟与内存安全，支持 PCI 合规自托管或云端部署；内置智能成本与成功率路由、通道故障秒级自动切换（Failover）、统一退款对账及卡信息保险库（Vault），彻底…</sub> | `支持通过 Docker Compose / Helm Chart 一键私有化部署（`docker compose up`），统一配置各家收…` |
| 2 | [**Polar.sh（开源开发者与 AI Token 计量原生 MoR 平台）**](https://github.com/polarsource/polar) | MoR 免税号与全球代税平台 | `GitHub Repo` | 必看核心 | ⭐ 10.6k<br><sub>2026-12-29</sub> | 完全开源的开发者优先金融计费与 MoR 平台，专为现代 AI 应用（按 Token、Agent 运行次数、GPU 秒数计量）及开源商业化构建，兼顾全球代缴 VAT/GST 与极致开发体验。<br><sub>💡 独创阶梯降费机制：Starter 免月费档 5% + $0.50，升级至 Pro（$20/月）降至 3.8% + $0.40，Growth（$100/月）3.6% + $0.35，Scal…</sub> | `可直接使用 Polar.sh 云端 MoR 服务（通过 Stripe Connect 通道出金），或参考 GitHub 仓库与 TypeS…` |
| 3 | [**Adyen（全栈直连收单行与 Interchange++ 企业网关）**](https://www.adyen.com) | 全球直连收单网关 | `Platform` | 必看核心 | —<br><sub>Active</sub> | 持有欧美英及亚太直接收单银行牌照的企业级全栈收单平台，提供线上线下统一商业（Unified Commerce）、直接本地收单路由与极高授权通过率。<br><sub>💡 透明 Interchange++ 计费模型（通常为卡组真实成本 + 0.40%~0.60% Markup + ~$0.13 固定费），相比聚合网关的混合固定费率可显著降低本地借记卡收单成本…</sub> | `面向规模化企业准入（通常设有每月 $2,000~$5,000 最低账单门槛，建议月卡交易额 >$250k~$500k 的企业申请企业级 K…` |
| 4 | [**Paddle（B2B 与全球 SaaS 旗舰 MoR 免税号平台）**](https://www.paddle.com) | MoR 免税号与全球代税平台 | `Platform` | 必看核心 | —<br><sub>Active</sub> | 最成熟的软件与 SaaS 专属 Merchant of Record（名义卖方）平台，全自动代收代缴全球 100+ 国家/地区数字税（欧盟/英国 VAT、澳加 GST、美国各州销售税）并承担税务合规与拒付申诉。<br><sub>💡 基础费率 5% + $0.50，最大优势在于 0% 国际卡附加费与 0% 订阅附加费，海外非美买家占比高时实际成本显著低于同类平台；内置 ProfitWell Retain 自动挽留与 B…</sub> | `无需注册海外公司即可凭个人或国内企业身份完成域名产品审核与 KYC，支持通过 Payoneer、本地 ACH/SEPA（$0 手续费）或…` |
| 5 | [**国家外汇管理局门户与数字外管平台（SAFE 服务贸易/外贸合规申报基石）**](https://www.safe.gov.cn) | 官方监管与外汇申报门户 | `Official Portal` | 必看核心 | —<br><sub>Official Active</sub> | 中国跨境外汇收支的最高法定监管门户与政务办理入口，提供经常项目（服务贸易/软件出口、货物贸易）外汇管理法规、国际收支网上申报及对外支付税务备案核验规范。<br><sub>💡 包含“数字外管平台”（`https://zwfw.safe.gov.cn/asone/`）法定政务申报入口；软件出海与外贸企业通过持牌机构或银行按“服务贸易（计算机和信息服务）”或“货物贸…</sub> | `国内出海企业应在银行完成基本信息登记并开通数字外管平台（ASOne）账号，妥善留存海外平台结算单（Settlement Report）、商…` |
| 6 | [**Lago（开源实时用量计量与 AI/SaaS 混合计费引擎）**](https://github.com/getlago/lago) | 开源支付编排与计费架构 | `GitHub Repo` | 强烈推荐 | ⭐ 11.0k<br><sub>2026-12-29</sub> | 对标 Stripe Billing 的企业级开源计量与订阅计费基础设施，专为 AI Token 消耗、API 调用计费、预充值 Credits 实时扣减与复杂企业合同设计。<br><sub>💡 支持每秒高并发事件流摄取、预付费钱包（Prepaid Credits）、混合阶梯订阅及自动税费计算发票，可与 Stripe、Adyen、Checkout.com 等纯收单网关无缝解耦，省去…</sub> | `可通过 Docker 自托管部署开源版或使用 Lago Cloud，将业务端用量事件（Event Metering）推送至 Lago 后自…` |
| 7 | [**Paddle Node.js SDK（Paddle Billing 官方服务端 TypeScript/Node 开发包）**](https://github.com/PaddleHQ/paddle-node-sdk) | MoR 免税号与全球代税平台 | `GitHub Repo` | 强烈推荐 | ⭐ 103<br><sub>2026-12-21</sub> | Paddle 官方维护的 Node.js / TypeScript 服务端 SDK，用于在现代全栈应用中安全处理 MoR 商品目录、订阅生命周期、客户门户与 Webhook 验签。<br><sub>💡 全面适配新一代 Paddle Billing API（camelCase 现代 TypeScript 类型提示），原生封装 Webhook 签名验签防伪（Webhook Signature…</sub> | `通过 `npm install @paddle/paddle-node-sdk` 安装，配合前端 `Paddle.js` Overlay…` |
| 8 | [**Checkout.com（高并发数字原生企业直连收单平台）**](https://www.checkout.com) | 全球直连收单网关 | `Platform` | 强烈推荐 | —<br><sub>Active</sub> | 专为跨境电商、AI SaaS、游戏与金融科技等高增长数字原生企业打造的全球直连收单网关，以细粒度交易透明度、拒付风控与本地收单深度著称。<br><sub>💡 支持 Interchange++ 定制费率与多币种原币清算，减少跨主体外汇折算损耗；内置智能验收优化（Intelligent Acceptance）与动态 3DS2 级联路由，在英国、欧洲…</sub> | `通过企业商务通道完成多主体 KYB 审核，可通过 REST API、托管收银台或接入 Hyperswitch 编排层统一调用。` |
| 9 | [**Creem（低费率独立开发者与 AI SaaS 新锐 MoR）**](https://www.creem.io) | MoR 免税号与全球代税平台 | `Platform` | 强烈推荐 | —<br><sub>Active</sub> | 面向独立开发者（Indie Hackers）与 AI 工具团队的高性价比 Merchant of Record 平台，提供全托管全球数字税 VAT/GST 代缴与极简结账体验。<br><sub>💡 无月费且基础费率低至 3.9% + $0.40，同时免收国际卡附加费（0%）与订阅附加费（0%）；内置软件激活码（License Keys）、Affiliate 分销联盟与多方收益自动分账…</sub> | `个人或初创团队均可在线自助快速入驻，支持 REST API、Next.js SDK 及 MCP 工具接入，支持全球银行账户及 USDC（P…` |
| 10 | [**WorldFirst 万里汇（蚂蚁国际旗下开发者、应用商店与跨境电商阳光结汇平台）**](https://www.worldfirst.com.cn) | 合规跨境收款与外汇结算 | `Platform` | 强烈推荐 | —<br><sub>Active</sub> | 蚂蚁国际旗下老牌全球持牌跨境收付平台，深度打通海外应用市场、收单网关与国内合规银行清算链路，是独立开发者与中小出海企业的高性价比结汇通道。<br><sub>💡 针对开发者（App Store / Google Play / Steam / Unity）及跨境独立站提供专属合规收结汇通道，费率透明封顶低；凭真实平台销售流水与订单背景走合规贸易项下结…</sub> | `支持中国内地个体工商户、企业或海外主体在线免费注册开立美、欧、英、港、日等本地收款账户，绑定上游平台收款并上传订单结算凭证即可合规结汇。` |
| 11 | [**XTransfer（外贸 B2B 与大额软件定制出口阳光结汇及防冻卡标杆）**](https://www.xtransfer.cn) | 合规跨境收款与外汇结算 | `Platform` | 强烈推荐 | —<br><sub>Active</sub> | 中国 B2B 跨境贸易金融服务领军平台，专注解决中小外贸及 B2B 软件技术服务出口企业的全球对公收款、反洗钱风控防冻与阳光结汇退税难题。<br><sub>💡 联合摩根大通、星展、花旗、德意志银行等开设全球与本地收款账户；独创前置大数据反洗钱（AML）风控审核，彻底隔绝地下钱庄涉诈资金污染与国内冻卡风险，其“易企结”服务可直接对接国内企业对公账户…</sub> | `适合具备真实合同与交付凭证的 B2B 外贸企业、定制软件开发与技术服务出口公司注册企业账户，收款后上传 PI/合同与交付单据即可 7×24…` |
| 12 | [**Stripe Agent Toolkit & Remote MCP（Stripe 官方 AI 智能体支付工具栈）**](https://github.com/stripe/ai) | AI 支付与 MCP 基础设施 | `MCP Server` | 前沿追踪 | ⭐ 2.17k<br><sub>2026-12-24</sub> | Stripe 官方维护的 AI 智能体支付接入仓库与 Model Context Protocol（MCP）生态枢纽，打通大模型 Agent 与全球支付收单、账单管理的自动化交互。<br><sub>💡 现已全面演进支持 Stripe 官方托管远程 MCP 服务（`https://mcp.stripe.com`）与标准化 Agent Skills，允许 Claude、Cursor 及自主业…</sub> | `推荐直接接入远程 MCP 端点 `https://mcp.stripe.com`（支持 OAuth 或受限 API Key 鉴权），或在…` |
| 13 | [**Dodo Agent Plugin & MCP（Dodo Payments 官方智能体与 MCP 插件）**](https://github.com/dodopayments/dodo-agent-plugin) | AI 支付与 MCP 基础设施 | `MCP Server` | 前沿追踪 | ⭐ 11<br><sub>2026-12-28</sub> | Dodo Payments 官方开源的 MCP Server 与编码智能体插件，为 AI 应用集成全球 MoR 收单提供文档上下文检索与实时 API 操作能力。<br><sub>💡 将实时 MoR 文档向量检索与线上支付 API 工具集二合一，支持在 AI 编码助手内一键完成结账链接生成、订阅改配、License 校验与退款风控操作。</sub> | `可通过 `npx dodopayments-mcp` 或按照仓库 Agent Skill 指引挂载至 Claude Code、Cursor…` |
| 14 | [**Dodo Payments（新兴市场友好型全球 AI/SaaS MoR 平台）**](https://dodopayments.com) | MoR 免税号与全球代税平台 | `Platform` | 前沿追踪 | —<br><sub>Active</sub> | 专为亚太及全球新兴市场 AI 与数字产品开发者打造的现代 MoR 收单平台，解决跨境开户受限、跨区授权率低及全球数字税申报难题。<br><sub>💡 全自动处理全球销售税与 VAT 合规，聚合 30+ 本地支付方式（含新兴市场钱包、UPI、Apple/Google Pay），对无欧美公司主体的亚洲与全球独立开发者审核响应快、准入友好。</sub> | `官网注册后通过 TypeScript/Python/Go SDK 或 Webhook 接入一次性付费、订阅及按量计费产品，支持跨国银行电汇…` |
| 15 | [**Paddle Remote MCP Instructions（Paddle 官方远程 MCP 接入指南）**](https://github.com/PaddleHQ/paddle-remote-mcp-instructions) | AI 支付与 MCP 基础设施 | `MCP Server` | 前沿追踪 | ⭐ 0<br><sub>2026-11-03</sub> | Paddle 官方发布的远程托管 MCP 服务器配置规范，赋能研发与运营智能体直接与 Paddle Billing API 进行安全、带环境隔离的交互。<br><sub>💡 支持生产（`mcp.paddle.com`）与沙盒（`sandbox-mcp.paddle.com`）双环境隔离，开发者与财务运营可直接用自然语言创建全球含税价格目录、排查订阅扣款失败原因…</sub> | `按照仓库文档在 Claude Desktop、Cursor 或支持远程 MCP 的客户端中配置 Paddle 远程端点与细粒度 API K…` |
| 16 | [**Kill Bill（企业级开源订阅计费与多网关财务分类账底座）**](https://github.com/killbill/killbill) | 开源支付编排与计费架构 | `GitHub Repo` | 进阶扩展 | ⭐ 5.92k<br><sub>2026-12-29</sub> | 历经大规模生产验证的 Java 开源订阅计费与支付处理平台，适合需要完全掌握财务总账数据主权与深度定制催收逻辑的跨国软件企业。<br><sub>💡 内置极其严谨的双式记账财务子账本（Sub-ledger）、多时区多币种产品目录、逾期自动催收状态机（Dunning）以及 OSGi/Java 插件体系，支持挂载任意国际直连收单网关。</sub> | `支持 AWS AMI、Docker 镜像及 Kubernetes 部署，适合中大型 SaaS 与电信/金融级复杂订阅业务自建独立财务计费中…` |
| 17 | [**Lemon Squeezy（数字商品 MoR 标杆与 2027 停服迁移预警）**](https://www.lemonsqueezy.com) | MoR 免税号与全球代税平台 | `Platform` | 进阶扩展 | —<br><sub>Winding Down (2027-…</sub> | 早期独立开发者广泛采用的数字商品与 SaaS MoR 平台；因被 Stripe 收购整合进入关停倒计时，现作为存量商户紧急迁移对照与架构重构关键参考。<br><sub>💡 【核心避坑情报】曾采用 5%+$0.50（国际卡+1.5%、订阅+0.5%）费率；被 Stripe 收购整合后已于 2026-11-16 停止新店铺注册，并定于 2027-03-31 停止…</sub> | `新项目请勿再接入；存量商户务必在 2027 年 3 月 31 日大限前，根据自身是否有欧美合规主体完成向 Stripe Managed P…` |
| 18 | [**连连国际 LianLian Global（境内外双持牌跨境收单、结汇与欧洲 VAT 直缴平台）**](https://global.lianlianpay.com) | 合规跨境收款与外汇结算 | `Platform` | 进阶扩展 | —<br><sub>Active</sub> | 港股上市企业连连数字旗下的境内外双持牌跨境支付平台，提供覆盖跨境电商、独立站收单、B2B 外贸与服务贸易的全链路收结汇及海外直接缴税方案。<br><sub>💡 持有中国境内支付牌照及美国各州 MTL、英国 EMI、新加坡 MPI 等全球 65+ 张支付牌照；不仅支持独立站收单、应用商店与服务贸易阳光结汇，更支持直接用原币外币向欧洲各国税局缴付 V…</sub> | `出海企业在线完成商户实名认证后，可一站式开通多币种收款账号、独立站卡收单插件及欧洲 VAT 原币直缴服务。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 后 Lemon Squeezy 时代的 MoR 格局洗牌：追踪 2027-03-31 全面停服窗口期前，存量数字商品与独立开发者向 Stripe Managed Payments、Polar.sh、Creem 与 Paddle 迁移后的费率博弈及交付工具链补齐。
- [ ] Agentic Commerce 与支付 MCP 标准化：持续关注 Stripe Remote MCP (mcp.stripe.com)、Paddle MCP 及 Polar.sh 按次 Agent 调用微计量（Micro-metering）在自主智能体商业闭环中的规模化落地。
- [ ] 企业级稳定币合规清算轨（USDC / PYUSD B2B Rails）：追踪 Stripe Bridge 稳定币网络及主流 MoR/跨境平台将链上稳定币实时清算与持牌法币出入金（On/Off-Ramp）合规融合的低汇损路径。
- [ ] 欧盟 ViDA 改革与全球数字服务税（DST）实时化：关注欧盟“数字时代增值税”（ViDA）强制实时电子发票及东南亚/印度非居民数字税严管对直连收单商户自报税合规成本的冲击。
- [ ] 开源支付编排层（Payment Orchestration）下沉：追踪 Juspay Hyperswitch 等 Rust 开源支付路由网关在中小型 AI SaaS 出海团队中的普及，以对冲单一收单行风控误杀并提升跨区授权率。
- [ ] 中国数字服务出口外汇便利化新政：关注国家外汇管理局（SAFE）数字外管平台针对高频碎片化 AI SaaS 订阅收入的电子结算单自动核验与跨境人民币直结试点扩展。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
