# 06. 实时汇率 API、跨境汇款费率比价与开源多币种财务工具

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-global-arbitrage-nomad/#cat=fx-remittance-comparison) · [📥 待补充留空区](../BACKLOG.md)

> 涵盖央行权威实时汇率 API（Frankfurter、ECB、exchange-api、ExchangeRate-API）、跨境汇款隐性汇率点差实时比价引擎（World Bank RPW、Wise Comparison API、Monito）、高精度货币计算与 AI MCP 工具，以及面向全球化个人与出海企业的开源多币种复式记账与总账会计系统（Firefly III、Sure/Maybe、Beancount+Fava、Bigcapital、Akaunting）。

**本专题统计**：收录 **22** 条精选资源 ｜ GitHub 累计 **151,272** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、打破跨境资金流动的核心信息差：识破“零手续费”陷阱
跨境汇款与外贸结算中最大的隐性损耗并非柜台明面手续费，而是**隐性汇率加点（FX Markup）与 SWIFT 代理行中转暗扣**。传统银行常以“0 手续费”获客，实则在银行间市场中间价（Mid-Market Rate）基础上暗加 **1.5%～4.5% 的买卖点差**；若采用 `SHA` 电汇模式，资金途经 1～3 家中转行时每笔还会被随机扣减 \$15～\$35。据世界银行 **RPW** 官方监测，全球跨境汇款综合成本均值仍高达约 6%。实操避坑铁律是：先通过 **Frankfurter / ECB** 获取纯净央行中间价作为基准锚点，再利用 **Monito** 与 **Wise Comparison API** 统一按“收款人实际到手金额（Recipient Gets）”横向比价，优先选择依托各国本地清算网络（如 ACH、SEPA、FPS）点对点兑付的持牌通道，可将总损耗压降至 **0.1%～0.7%**。

### 二、实时汇率 API 架构分层与工程精度避坑
1. **央行合规源与全球长尾源主备互补**：欧洲央行驱动的 **Frankfurter**（支持 Docker 自托管）与 Python **CurrencyConverter** 具备极高财务审计公信力，但仅在欧洲交易日 16:00 CET 日更且仅覆盖约 30 种主流货币；涉及新兴市场小币种或纯前端无后端架构时，应搭配 **fawazahmed0/exchange-api**（200+ 币种静态 CDN 零限流）与 **ExchangeRate-API** 构建高可用双源回退。
2. **严禁浮点数算钱**：跨币种折算、分账与税费舍入严禁使用原生 `float/Number`，必须通过 **Dinero.js** 等基于最小货币整数单位（Minor Units）的不可变计算库彻底消除 IEEE 754 精度漂移。

### 三、开源多币种财务系统选型与最新动态避坑
- **个人与多资产家庭净值管理**：图形化自托管首选 **Firefly III**；**关键动态避坑**：高人气项目 **Maybe Finance (`maybe-finance/maybe`) 已于 2025 年 7 月正式归档停更**，生产自托管请选用社区活跃继任分支 **Sure (`we-promise/sure`)**；若需严苛追踪分批换汇历史成本基准（Cost Basis）与跨国税务损益，**Beancount + Fava** 纯文本复式记账仍是黄金标准。
- **出海企业总账与跨境结算**：多币种开票收单推荐 **Invoice Ninja** 或 **Akaunting**；若需严格满足会计准则下的**已实现/未实现汇兑损益（Realized/Unrealized FX Gain & Loss）**期末重估与三大财务报表，应部署 **Bigcapital** 或桌面版 **Frappe Books**。

## ⚡ 实操落地路线

1. 步骤 1 — 锚定纯净中间价基准：自托管部署 Frankfurter 或接入 ECB / fawazahmed0/exchange-api 双源汇率流，获取不含任何商业点差加成的实时与历史中间价（Mid-Market Rate）。
2. 步骤 2 — 跨境走廊损耗拆解与路由寻优：大额换汇或发薪前，对照 World Bank RPW 走廊均值，调用 Wise Comparison API 并检索 Monito，以“收款端最终净到手金额”倒推各通道隐性汇率加点与 SWIFT 中转扣费，锁定最优本地清算通道。
3. 步骤 3 — 最小整数单位精度折算：在业务定价、跨境分账与账单结算代码层引入 Dinero.js（前端/Node）或 CurrencyConverter（Python），按各币种法定小数尺度（Scale）执行不可变舍入运算。
4. 步骤 4 — 多币种复式入账与历史成本锁定：个人跨境资产通过 Firefly III、Sure 或 Beancount+Fava 记录双边原始币种金额与成交汇率成本基准（Cost Basis）；出海企业通过 Invoice Ninja / Akaunting 自动化核销多币种客户回款。
5. 步骤 5 — 期末汇率重估与汇兑损益审计：月末/季末在 Bigcapital 或 Beancount 中拉取 ECB 期末参考汇率对未结清外币资产负债进行重估，分离核算已实现（Realized）与未实现（Unrealized）汇兑损益并输出本位币合规财务报表。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph L1["1. 权威汇率基准与开源 API 层"]
        ECB["ECB / 全球央行官方汇率"] --> FK["Frankfurter (自托管免 Key API)"]
        ECB --> CC["CurrencyConverter (Python 离线回测)"]
        CDN["fawazahmed0/exchange-api (200+ 币种静态 CDN)"]
        ERA["ExchangeRate-API (160+ 法币主备接口)"]
        FK --> MCP["汇率 MCP Servers (AI 智能体接入)"]
        ERA --> MCP
    end
    subgraph L2["2. 跨境汇款损耗比价与路由寻优层"]
        RPW["World Bank RPW (全球走廊损耗基准)"]
        WAPI["Wise Comparison API / Compare 工具"]
        MON["Monito (数十家持牌机构实时比价)"]
        RPW --> AUDIT["拆解隐性汇率加点 (FX Markup) 与 SWIFT 中转暗扣"]
        WAPI --> AUDIT
        MON --> AUDIT
        AUDIT --> ROUTE["优选本地清算网路由 (0.1%~0.7% 低损耗到账)"]
    end
    subgraph L3["3. 高精度货币运算层"]
        DIN["Dinero.js (最小整数单位 / 消除浮点误差)"]
    end
    subgraph L4["4. 开源多币种记账与汇兑损益核算层"]
        PF["个人多币种净值: Firefly III / Sure / Beancount+Fava"]
        BF["企业多币种总账: Bigcapital / Akaunting / Invoice Ninja"]
        BF --> FXGL["本位币报表重估 & 已实现/未实现汇兑损益"]
    end
    FK --> AUDIT
    CDN --> DIN
    ERA --> DIN
    ROUTE --> DIN
    DIN --> PF
    DIN --> BF
```

## 📚 精选索引表（共 22 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Firefly III**](https://github.com/firefly-iii/firefly-iii) | 开源多币种财务与复式记账系统 | `GitHub Repo` | 必看核心 | ⭐ 25.6k<br><sub>2026-12-29</sub> | 功能完备的自托管开源个人多币种复式财务管理系统，支持多外币账户流水对账、预算控制与完整 REST API。<br><sub>💡 开源自托管个人多币种财务管理领域的常青树；基于严格的复式记账架构，支持多币种银行账户并存、跨币种转账双边原始金额与实际成交金额独立记录、强大的自动化规则引擎、预算追踪，以及配套官方 Dat…</sub> | `使用官方 Docker Compose 一键部署 fireflyiii/core 与数据库及 fireflyiii/data-import…` |
| 2 | [**Akaunting**](https://github.com/akaunting/akaunting) | 开源多币种企业会计与跨境结算 | `GitHub Repo` | 必看核心 | ⭐ 10.4k<br><sub>2026-12-29</sub> | 模块化开源在线多币种企业会计软件，覆盖跨境开票、外币费用追踪、多银行账户对账与财务报表。<br><sub>💡 面向全球出海中小企业、跨境电商工作室与自由职业者的开源在线会计平台；原生支持多币种账户、按客户/供应商设定结算外币、动态汇率同步折算、外币账单核销、现金流可视化以及丰富的插件市场（复式总账…</sub> | `支持通过 Docker 或 PHP/Laravel + MySQL 环境私有化自托管，亦可使用官方云服务，在设置中添加多币种并配置汇率自动…` |
| 3 | [**Beancount**](https://github.com/beancount/beancount) | 开源多币种财务与复式记账系统 | `GitHub Repo` | 必看核心 | ⭐ 6.35k<br><sub>2026-12-25</sub> | 纯文本复式记账标杆引擎，以多商品（Multi-Commodity）与严格历史成本基准模型精准解决复杂多币种换汇与税务核算。<br><sub>💡 全球软件工程师与跨国多资产持有者推崇的纯文本复式记账（Plain Text Accounting）核心引擎；将全球所有法币、股票、基金与稳定币一视同仁抽象为 Commodity，通过 @（…</sub> | `执行 pip install beancount beanprice，使用纯文本 .bean 账本记录跨币种流水，并通过 bean-pri…` |
| 4 | [**Bigcapital**](https://github.com/bigcapitalhq/bigcapital) | 开源多币种企业会计与跨境结算 | `GitHub Repo` | 必看核心 | ⭐ 4.36k<br><sub>2026-12-28</sub> | 现代开源多币种企业总账会计与库存财务系统，原生支持严谨的已实现与未实现汇兑损益核算。<br><sub>💡 对标 QuickBooks 与 Xero 的现代开源企业级多币种财务会计与进销存系统（Node.js/NestJS + React）；不仅支持多外币应收应付开票与银行对账，更在总账底层严谨…</sub> | `使用官方 docker-compose.yml 一键拉起微服务与数据库栈，初始化公司本位币（Base Currency）后即可录入多币种凭…` |
| 5 | [**Free Currency Exchange Rates API (exchange-api)**](https://github.com/fawazahmed0/exchange-api) | 实时汇率 API 与央行数据源 | `Data/API` | 必看核心 | ⭐ 2.80k<br><sub>2026-12-26</sub> | 依托全球静态 CDN 分发、覆盖 200+ 法币与加密币的免费无限制开源汇率接口。<br><sub>💡 原知名 fawazahmed0/currency-api 的官方新仓库；覆盖 200+ 全球法币、贵金属与主流加密资产，利用 GitHub Actions 每日构建并通过 jsDelivr…</sub> | `前端或后端直接请求 https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@late…` |
| 6 | [**Frankfurter**](https://github.com/lineofflight/frankfurter) | 实时汇率 API 与央行数据源 | `GitHub Repo` | 必看核心 | ⭐ 2.24k<br><sub>2026-12-28</sub> | 追踪欧洲央行等官方参考汇率的免费开源汇率与货币转换 REST API，支持免密钥公网调用与 Docker 私有化部署。<br><sub>💡 基于欧洲央行（ECB）及全球官方货币机构基准数据的开源实时与历史汇率 API；免 API Key 即可调用公共端点（api.frankfurter.dev），支持最早回溯至 1999/19…</sub> | `直接调用 GET https://api.frankfurter.dev/v1/latest?base=USD&symbols=EUR,G…` |
| 7 | [**ECB Euro Foreign Exchange Reference Rates**](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html) | 实时汇率 API 与央行数据源 | `Official Portal` | 必看核心 | —<br><sub>官方长期权威运行 (工作日日更)</sub> | 欧洲央行官方每日外汇参考汇率门户与历史数据库，提供权威合规的跨国财务审计与折算基准。<br><sub>💡 欧元区中央银行每个交易日约 16:00 CET 发布的权威外汇参考中间价，覆盖约 30 种核心国际流通货币；提供免费 XML 日更流、SDMX 统计 REST API 及完整历史归档压缩包…</sub> | `可直接下载官方每日 XML/CSV 数据流，或通过 ECB Data Portal API (https://data-api.ecb.e…` |
| 8 | [**Monito**](https://www.monito.com/) | 跨境汇款实时损耗比价与官方监测 | `Platform` | 必看核心 | —<br><sub>全球持续运营</sub> | 独立第三方跨境汇款实时比价与通道评测平台，聚合全球数十家持牌汇款商实时到手金额、促销免佣与速度排行。<br><sub>💡 全球极具公信力的瑞士独立跨境汇款实时比价搜索引擎；横向实时抓取并评测 Wise、Remitly、Revolut、Atlantic Money、OFX、WorldRemit、Western…</sub> | `访问平台选择汇出地、目的地与金额，开启实时费率提醒（Rate Alerts），在大额换汇前对比固定费率通道（如 Atlantic Mone…` |
| 9 | [**Wise Comparison API**](https://docs.wise.com/api-docs/api-reference/comparison) | 跨境汇款实时损耗比价与官方监测 | `Data/API` | 必看核心 | —<br><sub>官方生产级 API</sub> | Wise 官方开放的跨境汇款实时比价 REST API，支持按汇款走廊编程获取多机构汇率点差、总费用与到账时效。<br><sub>💡 Wise Platform 开放给开发者与金融合作伙伴的编程化汇款比价接口；传入源币种、目标币种及汇出金额（sendAmount）或期望到账金额（recipientGetsAmount），…</sub> | `申请 Wise API Token 后调用 GET https://api.wise.com/v4/comparisons/?source…` |
| 10 | [**World Bank Remittance Prices Worldwide (RPW)**](https://remittanceprices.worldbank.org/) | 跨境汇款实时损耗比价与官方监测 | `Official Portal` | 必看核心 | —<br><sub>国际组织官方持续更新</sub> | 世界银行官方全球跨境汇款价格监测数据库，量化追踪各国银行与汇款机构的真实总损耗率与汇率隐性加点。<br><sub>💡 世界银行于 2008 年设立并持续季度更新的全球跨境汇款真实成本官方监测数据库（底层数据由 FXC Intelligence 协助采集）；覆盖全球数百条汇款国家走廊，精确拆解商业银行、MT…</sub> | `访问门户按汇出国家与收款国家筛选走廊，或免费下载完整的季度历史 CSV/Excel 面板数据集用于跨境支付宏观研究与费率基准核验。` |
| 11 | [**Sure (Active Fork of Maybe Finance)**](https://github.com/we-promise/sure) | 开源多币种财务与复式记账系统 | `GitHub Repo` | 强烈推荐 | ⭐ 19.8k<br><sub>2026-12-29</sub> | Maybe Finance 归档后的活跃社区继任分支，提供现代高颜值的自托管多币种个人净资产、投资组合与收支追踪平台。<br><sub>💡 在原网红开源项目 Maybe Finance 官方于 2025 年 7 月归档停更后，由开源社区接棒积极维护的现代自托管个人财富与多币种家庭财务系统；完整延续高颜值 UI、多币种净资产（N…</sub> | `克隆仓库或使用官方提供的 Docker Compose 配置启动 PostgreSQL、Redis 与 Sure Web 容器，配置汇率服…` |
| 12 | [**Invoice Ninja**](https://github.com/invoiceninja/invoiceninja) | 开源多币种企业会计与跨境结算 | `GitHub Repo` | 强烈推荐 | ⭐ 10.8k<br><sub>2026-12-29</sub> | 专为跨境服务与远程团队打造的开源多币种发票开具、工时计费与全球多网关收款对账平台。<br><sub>💡 跨境独立咨询师、外包开发团队与出海 SaaS 常用的开源多币种开票、报价与客户收款门户（v5 采用 Laravel 后端 + Flutter 全平台客户端）；支持为不同国家客户单独绑定结算…</sub> | `通过官方 Docker 镜像 invoiceninja/invoiceninja 自托管部署，配置汇率更新计划任务后即可向全球客户自动发送…` |
| 13 | [**Dinero.js**](https://github.com/dinerojs/dinero.js) | 多币种精度计算与 AI MCP 工具 | `GitHub Repo` | 强烈推荐 | ⭐ 6.82k<br><sub>2026-12-26</sub> | 不可变、类型安全的 JavaScript/TypeScript 多币种货币精度计算、格式化与汇率转换基础库。<br><sub>💡 JavaScript/TypeScript 生态处理多币种金额运算的工业级标准库；采用不可变对象与最小货币整数单位（Minor Units + Scale）表达金额，原生兼容非十进制或三位…</sub> | `执行 npm install dinero.js @dinero.js/currencies，结合外部实时汇率数据调用 convert(d…` |
| 14 | [**Fava (Web UI for Beancount)**](https://github.com/beancount/fava) | 开源多币种财务与复式记账系统 | `GitHub Repo` | 强烈推荐 | ⭐ 2.66k<br><sub>2026-12-23</sub> | Beancount 纯文本账本的可视化 Web 财务分析工作台，支持多运营本位币动态汇率折算与净值损益透视。<br><sub>💡 Beancount 官方配套的现代化交互式财务分析 Web 前端；支持一键将全球多币种账户资产按交易日历史汇率或最新市场汇率实时动态折算为指定运营本位币（operating_currenc…</sub> | `执行 pip install fava 后运行 fava main.bean，在浏览器打开 http://localhost:5000 即…` |
| 15 | [**CurrencyConverter (Python ECB Engine)**](https://github.com/alexprengere/currencyconverter) | 实时汇率 API 与央行数据源 | `GitHub Repo` | 强烈推荐 | ⭐ 245<br><sub>2026-12-21</sub> | 基于欧洲央行历史数据集的离线优先 Python 货币换算库，专为金融数据分析与批量历史账单回测设计。<br><sub>💡 离线优先（Offline-First）的 Python 历史与实时汇率换算引擎，安装包内置自 1999 年以来的欧洲央行历史汇率数据集，无需每次换算发起 HTTP 请求，支持周末/节假日缺…</sub> | `执行 pip install CurrencyConverter 后，在 Python 中调用 CurrencyConverter(fal…` |
| 16 | [**ExchangeRate-API**](https://www.exchangerate-api.com/) | 实时汇率 API 与央行数据源 | `Data/API` | 强烈推荐 | —<br><sub>v6 稳定运营 (免费开放层 + 商业…</sub> | 支持 160+ 全球法币的生产级汇率 API，同时提供免密钥 Open Access 开放端点与高频商业汇率接口。<br><sub>💡 覆盖 160+ 国家与地区流通法币的高可用汇率数据服务，除提供高频更新、历史回溯与币种富数据的商业级密钥端点外，还长期维护无需注册即可直接调用的 Open Access 免密钥公共端点，非…</sub> | `免密钥快速调用 GET https://open.er-api.com/v6/latest/USD（须保留归属说明），或注册免费 API…` |
| 17 | [**Wise Money Transfer Comparison Tool**](https://wise.com/compare/) | 跨境汇款实时损耗比价与官方监测 | `Tool` | 强烈推荐 | —<br><sub>在线实时服务</sub> | 直观拆解传统银行与跨境汇款机构隐性汇率加点（Markup）及实际到手金额差异的在线实时比价工具。<br><sub>💡 无需注册即可使用的可视化跨境汇款隐性损耗照妖镜；将各家银行与汇款平台采集到的实时牌价与路透/央行实时中间价（Mid-Market Rate）同屏对齐，直观揭示部分机构“0 手续费”口号背后…</sub> | `在网页输入汇出币种、收款币种与金额，实时查看按“收款人实际到手金额最高”排序的多机构损耗对比明细表。` |
| 18 | [**Frankfurter Exchange Rates MCP Server**](https://github.com/cyanheads/exchange-rates-mcp-server) | 多币种精度计算与 AI MCP 工具 | `MCP Server` | 前沿追踪 | ⭐ 1<br><sub>2026-12-25</sub> | 基于 Frankfurter 央行汇率源构建的 MCP 服务端，赋予 AI 智能体实时换汇与历史汇率时间序列分析能力。<br><sub>💡 遵循 Model Context Protocol (MCP) 规范构建的企业级汇率智能体服务端，底层封装 Frankfurter 官方央行汇率接口，支持最新汇率获取、历史日期折算、时间序…</sub> | `在 MCP 客户端配置中通过 npx 或 Node 启动该服务，即可让大模型在财务分析与跨境比价对话中实时调用真实央行汇率。` |
| 19 | [**ExchangeRate-API MCP Server**](https://github.com/sin4ch/exchange-rate-mcp) | 多币种精度计算与 AI MCP 工具 | `MCP Server` | 前沿追踪 | ⭐ 0<br><sub>2025-09-29</sub> | 对接 ExchangeRate-API 覆盖 160+ 全球币种的 MCP 协议服务器，面向新兴市场跨境定价与 AI 财务助手。<br><sub>💡 基于 ExchangeRate-API 构建的轻量级汇率 MCP Server，覆盖全球 160+ 种主权与新兴市场货币对，补齐纯 ECB 数据源在东南亚、拉美、中东与非洲本地法币上的实时…</sub> | `配置环境变量 EXCHANGERATE_API_KEY 后挂载至支持 MCP 协议的客户端，即可执行多国小币种实时报价与金额换算。` |
| 20 | [**Maybe Finance (Archived Reference Core)**](https://github.com/maybe-finance/maybe) | 开源多币种财务与复式记账系统 | `GitHub Repo` | 进阶扩展 | ⭐ 54.1k<br><sub>2025-07-24</sub> | 知名开源现代个人多币种财富管理系统的原始官方仓库（2025 年 7 月归档只读，适合架构参考或平滑迁移至社区分支）。<br><sub>💡 曾轰动 GitHub 的全栈开源个人财务与多币种财富管理应用（Ruby on Rails + Hotwire 构建）；原商业团队于 2025 年 7 月转型并正式将该仓库设为 Archiv…</sub> | `代码仅供架构学习与只读快照部署参考；若需长期生产自托管与安全更新，建议优先选用活跃社区分支 we-promise/sure。` |
| 21 | [**Frappe Books**](https://github.com/frappe/books) | 开源多币种企业会计与跨境结算 | `GitHub Repo` | 进阶扩展 | ⭐ 5.02k<br><sub>2026-10-02</sub> | ERPNext 团队出品的离线优先开源桌面复式会计软件，轻量实现多币种账务折算与本地隐私总账管理。<br><sub>💡 由知名开源 ERP 系统 ERPNext 团队打造的轻量级、离线优先桌面端复式记账软件；免除复杂的云服务器运维，本地 SQLite 存储保障财务隐私，同时继承了专业企业级总账、多币种外币交…</sub> | `直接下载 Windows / macOS / Linux 原生安装包开箱即用，创建账套并指定公司本位币后即可录入外币发票与付款汇率。` |
| 22 | [**Plain Text Accounting (Multi-Currency Guide Portal)**](https://plaintextaccounting.org/) | 开源多币种财务与复式记账系统 | `Guide` | 进阶扩展 | —<br><sub>社区持续更新</sub> | 纯文本复式记账权威知识门户，深入详解跨币种换汇分录规范、历史市场汇率估值与汇兑损益核算方法论。<br><sub>💡 由 hledger 作者 Simon Michael 维护的纯文本复式记账生态总门户；系统梳理了 Ledger、hledger、Beancount 三大流派在多币种换汇记账（隐式折算 vs…</sub> | `查阅网站 Multiple Currencies 与 Valuation 专题指南，配合 hledger / Beancount 构建防错…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] G20 跨境支付路线图与世界银行 SDG 2030 目标（将全球汇款综合成本压降至 3% 以内并消除 >5% 高损耗走廊）的监管落地进展
- [ ] 各国央行快速支付系统直连互通（如国际清算银行 BIS 主导的 Project Nexus 多边即时跨境结算网络）对传统 SWIFT 代理行模式的替代
- [ ] 合规法币锚定稳定币（USDC / EURC / PYUSD）在 B2B 跨境贸易结算与链上外汇流动性池（On-chain FX AMM）中的低点差清算走廊演进
- [ ] 基于 Model Context Protocol (MCP) 的 AI CFO 智能体：结合实时汇率流、远期锁汇报价与企业应付账款账期的自动化择时换汇执行
- [ ] 开源多币种财务软件与开放银行标准（欧盟 PSD3 / 北美 FDX）及跨境多币种账户（Wise / Revolut / Airwallex Webhook）的原生实时对账集成
- [ ] 嵌入式外汇基础设施（Embedded FX API）提供的锁汇（Guaranteed FX Rate）与微型自动化外汇风险对冲能力向中小出海 SaaS 普及

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
