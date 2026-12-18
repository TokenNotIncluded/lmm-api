# 产品要求

本文件规定 LMM API 的行为、拒绝与恢复条件；组件配方补充接口和验收向量，完成证据见 [PRODUCTION_ACCEPTANCE.md](PRODUCTION_ACCEPTANCE.md)。任务状态、分工和测试计数只维护在源码仓库 [docs/progress.md](https://github.com/TokenNotIncluded/lmm-api-source/blob/main/docs/progress.md)。

## 范围与来源

迁移允许重建旧商店商品、库存及工具市场内容；不以旧内容及其凭据的完整恢复为上线门槛。商店继续运营，工具市场由 ssmcpd 中继取代。已有订单、付款、退款、账本及持续权益仍须核对与恢复。

旧架构参考 [go-v0.2.118](https://github.com/TokenNotIncluded/lmm-api/releases/tag/go-v0.2.118) 与源码提交 `cc52aa195c6f2a01d703a1a407be73c31b89867d`；支付来源由 [PAYMENT_PARITY.md](PAYMENT_PARITY.md) 单独固定。按实际路由、页面、权限和资金行为对齐，不因路径迁移、暂时关闭或新目录缺失删除需求。新增 CLI 目标与旧服务端兼容范围分别验收。

开发者资格审批与付费激活、平台信任等级、LMM/Pi 内置远控已退役，旧版对齐和历史快照不要求恢复。普通有效账户登录后可使用已配置并启用的用户功能；管理权限、资源归属、账号安全和资金边界继续生效。远控属于独立 ssmcp，不计入 LMM 部署程序或自动桥接范围；历史资金、权限和审计记录保全。

实现位于 `TokenNotIncluded/lmm-api-source`，版本由父仓库 `git ls-tree HEAD generated/lmm-api-source` 读取；CLI/providers 按该源码提交的嵌套 gitlink 固定。历史来源、实现、安装制品和生产运行分别留证。

## 架构与数据权威

- 产品仅有 Rust `lmm-core`、Go `lmm-extensions` 和 Rust 客户端 `lmm` 三个程序。Web 为 React/TypeScript 静态产物；Core 是单个 Cargo 项目，扩展模块同属一个 Go 宿主。不新增部署守护进程或通用调度平台。
- Core 独占身份、权限、渠道模型秘密、价格、付款方、预算、账本和模型请求权威。Go 使用独立模块数据库、必要外部 IO 凭据和窄 RPC；不得取得 Core DSN、用 root Key 代用户调用模型，或依据浏览器、模型输出、host token 授予资金权限。
- 分别建模用户、操作人、Key owner、账户、团队、付款方和资源所有者。合同固定类型、单位、版本、scope、幂等键、UNKNOWN 与错误语义，provider/consumer 不得用任意 JSON 透传绕过。contracts 保护 Protobuf 字段号、enum 值及 wire 兼容。
- 运行配置为 TOML，默认 `/etc/lmm.conf.d/core.toml`、`/etc/lmm.conf.d/extensions.toml`；秘密独立私有存放。HTTP、合同和证据 JSON 不属于运行配置。配置不得执行 shell 或隐式展开环境变量；秘密、原始用户数据和敏感付款材料不得进入参数、日志、Git、截图或公开输出。
- 核心业务分身份验证、计费支付、模型路由。Core 使用 TOML 主文件和配置目录，模型价格可独立分文件。系统设置提供配置文件编辑器，支持语法高亮、校验、受限保存，并显示运行状态；主机秘密仍用独立凭据文件。其他设置归所属插件，由获准管理员在插件页面管理。
- Go 停止时，Core 身份、模型服务及已接纳流仍可运行。事件持久投递、按事件 ID 去重；能力、readiness、worker、准入和排空必须对应同一实际装配结果。

## 模型协议转换依赖

Core 使用 [zconv](https://crates.io/crates/zconv)，版本由 Cargo.lock 固定。小步接入并实际生成目标协议请求，核对文本、图片、工具调用和提供商专属字段；增加依赖或恒等转换不算完成。转换不取得凭据、价格或资金权限，准入、传输、用量证据和结算仍归 Core。请求、完整响应、流式事件及未完成范围分别记录、验收。

路由目标可显式限制客户端协议；未配置时保持既有行为。限制在选路和外发前生效，不能只隐藏目录或影响同渠道其他目标。明确列出首发暂缓的协议组合，不静默换模型或丢字段。

## 身份与权限

### OAuth 客户端注册与管理

- 登录用户可创建、查看、停用本人应用；管理员可创建平台应用并查看、停用任意自助登记应用。Core 验证当前会话、角色、归属、请求来源并审计；注册不授予角色、钱包预算或模型权限。
- Client ID 唯一、持久且不可重用。OpenCode、Pi、VS Code、Magpie、DSH、CodeWhale、Zed、CC Switch、CLI 独立登记，保留已有 ID、授权族、刷新规则、计费来源。列表与同意页显示应用身份及归属。
- 首次授权、同意、换码、刷新和资源访问均核客户端状态及 scope。停用后拒绝新授权、刷新、资源访问，仍允许撤销和停用前合法结算。回调固定于客户端记录；更换时可新登记并停用旧客户端，历史授权保留原归属。
- 授权码采用 PKCE S256，绑定发行者、客户端、资源和回调。Web 使用预登记精确 HTTPS 回调；原生客户端仅对已登记 loopback 地址和路径允许端口例外。第三方身份绑定 OIDC issuer/subject；原生公共客户端无共享秘密。模型调用另需用户同意、合法分组和有限预算。
- 指南覆盖客户端创建、回调、发现、换码、身份验证、权限升级、刷新、撤销和错误。隔离环境真实授权流程验证普通用户/管理员、跨所有者与重定向拒绝、停用及既有插件兼容。

### 动作授权与历史管理特权恢复

动作矩阵覆盖 root/admin/普通用户、显式 allow/deny、团队 owner/admin/member，以及渠道、采购、用户、团队、密钥、账本、订单、工具和财务读取。普通用户无开发者审批、付费激活或等级门槛；root/admin 仅授予实际管理权，团队角色限对应资源。deny 优先；每次操作核 action/resource/tenant，拒绝未知动作、空资源、跨账户/团队及自报角色或付款方。菜单和 DTO 不授权。

旧 root/admin 特权账号逐个离线批准，材料绑定同一 source archive、原用户与身份事实、权限合同版本、策略摘要和目标实例。来源或策略不完整则保持停用；完整核验后同事务最后激活、审计、提升 auth_version、CAS 并撤销原凭据。runtime 不得批准或导入；不得置 active、另建 root、关闭 MFA 或伪造 setup 成功绕过审批。

验证全部角色、资源及撤权组合；并发批准只成功一次，COMMIT 回执丢失按原批准 ID 恢复。冲突/拒绝不改无关表和序列；旧会话与 Key 按冻结合同失效，管理入口不扩大财务或目录可见范围。

能力由当前会话、有效账号、资源/团队权限、abuse、预算/余额和 readiness 判定。无显式模型组分配时可使用可用的 default 组；有分配时仅用获准且启用的组，不能用默认回退绕过禁用。目录仅含已发布且启用模型，旧 developer/等级/客户端缓存不改变规则。签到使用统一基础奖励、独立日上限，默认只需 Turnstile；站点可显式加 Passkey。历史报价、折扣、等级字段和结算回执按原操作保留。

定价以完整模型 ID 保存一份官方 API 基价，或明确跟随已有官方基价的模型；保存须验证跟随链终达基价且无环。管理员分别维护基价与各分组单一倍率；渠道负责上游协议、凭据、代理、请求响应兼容、模型映射和路由。新请求按官方计量、阶梯和费率算原价，再乘所选分组倍率；1× 的全部计量项须与同等服务条件官方原价一致。生产迁移逐模型核费率、上游回执并回读历史结算。

获准管理员可用 USD、CNY 或整数 Core credits 增减、覆盖普通用户个人可用余额，先预览调整与预计账本结果。覆盖须复验预览的余额和欠款，冲突重做预览。密码重置仅限已有密码的普通用户，绑定当前身份代际和审计原因，并撤销原会话及 API 凭据。

### 认证、会话与客户端

保留注册、bcrypt/Argon2 密码、邮箱绑定/验证/重置、验证码/Turnstile/条款、登录/刷新/注销、会话列表/定向撤销、旧个人 token 轮换、个人/团队 API Key 创建/完整更新/显示/撤销及组/IP/别名/预算限制。高权限动作和旧 token 轮换要求当前真实 Session，API Key/host token 不代替；密码重置撤销旧会话。

MFA 在密码通过后只发短期 challenge，绑定 purpose/user/auth_version/期限/尝试次数；验证 TOTP 窗口、backup code 单次消费、恢复、启停代际撤销及并发。Passkey 核 RP ID、origin、challenge、签名计数、用户验证和会话绑定；拒绝过期、重放、错误用途。

注册、改密、重置统一按 Unicode 码点校验 8–20 字符，原密码登录不套新长度限制。关闭密码登录仍保留 Passkey 可选用户名，支持不能发现账号的安全密钥；Passkey 表单不触发已关闭的密码登录。登录/注册/找回密码在验证过期时清除人机令牌，每次提交后重取以支持重试。第三方注册开关只限新账号，已有账号仍可登录；已被原生联合认证替代的旧入口不算可用注册方式。

分别覆盖 OAuth 登录、OAuth2 授权服务器和 OIDC；CLI/Pi 授权按自身模型与账户 scope 验证。保留 provider 登录/绑定/解绑、catalog/authorize/token/revoke、discovery/JWKS/userinfo、consent/scope、state/nonce/PKCE、精确 redirect 白名单、授权码单次使用、refresh family 轮换/撤销。检查 issuer/audience、密钥轮换、链接冲突/接管、内网 discovery/SSRF；public client 不冒充 confidential client，各 provider 分别验收。

Cookie 按 SameSite/Secure/HttpOnly/CSRF/origin/受信代理合同隔离并实测限流、审计。Key secret 仅存 hash 或获准可恢复密文；主密钥轮换和重加密保留版本，不泄露或清库。邮件出箱接纳、SMTP 接受、收件箱送达分别记录；缺配置、身份代际变化或验证码过期不得放行。

### HumanGrant

保留人工 consent、Ed25519 请求签名/nonce、原 AI 单次 claim、持久授权/撤销、策略 revision 和原人类 Session 代际绑定。`account.profile.read` 仅返回批准者本人数字 account ID，不换取 Session/API Key，不授权模型、余额、团队资金或管理动作。

Web 保留“Continue with human beings”、enabled/ready 规则、root 真实 Cookie 设置、独立审批页和本人撤销。purpose 按不可信文本展示，权限默认不勾选，重开开关不复活旧 grant。验收真实 Cookie 登录→consent→claim→profile→revoke，以及 PG 并发、进程重启和撤销；测试登录 seam 不抵扣真实主机流程。

## 资金与历史迁移

账本使用有界整数，`credit_500k_usd` 为 500000 单位/1 USD；历史单位由冻结来源与转换证明确定。分别保留 wallet、debt、affiliate、预留、收入和持续托管权益。未知金额保留原整数、原因、来源，不按零或当前汇率、目录、时间推算。

来源包括余额/欠款/返佣、已用计数、Key 剩余额度/历史使用、订阅额度/周期/无限/never、充值/退款、bounty escrow、历史净付费/激活记录、原价基准/rebase。离线材料按“只读 plan→mapping→原 SQL→完整 manifest”形成，绑定归档/观测点、完整 ID map、逐行摘要、目标 system-id/OID/boot/nonce、NOLOGIN owner、全 schema/catalog、空库或预置种子合同。

独立 owner 在明确授权的隔离目标内原子导入；服务/worker 停止、无并发 client，runtime/Go 不导入或改来源。同 ID 同材料精确重放，同 ID 异 mapping 或异 ID 冲突拒绝；目标 CAS、无关表/序列不变及账本守恒必须成立。COMMIT 未知先结束原连接、取得 advisory fence，再查原 ID，不换 ID 或盲重试。进入后续导入阶段或应用写入后，不重跑早期严格回放。

同一账本为模型、商店、支付、工具提供有来源、授权及幂等的预留/结算/退款、转账/礼品、affiliate 收益/追偿、bounty escrow/释放。Go 不得通过通用 post-json 任选账户；历史开账不伪造模型请求、新充值或旧回调重放。Key hash 不能还原明文，无法等价恢复时明确轮换或撤销。

旧站普通钱包预扣须保留固定来源的可用性：分别冻结估计预扣和完整授权费用上界，不因整段上下文最坏费用拒绝原本付得起短请求的账户。估计不代表 token 上界或实际用量；只按权威用量、原价、原付款方结算。兼容路径同事务补预留并结算；现金不足时仅按已核来源的普通模型消费规则建立该请求的受限欠款，不绕过 Key/共享预算、订阅权益或技术上界，不开放通用欠费。重复、并发、撤权后已发生消费、提交未知、退款现金/欠款拆分均绑定原操作；未知用量待对账，不按估计或零结算。特定旧站策略不全局改变原生预留默认值。

原生签到使用已确认整数 credits，奖励和回执不随 USD/CNY 展示偏好改写；外部付款仍需真实渠道和明确报价。

退役订阅/重置、旧充值兑换码、优惠码（含助手每周充值及商店商品优惠码）、红包、邀请/推荐返佣、io.net 部署；Web、CLI、助手、工具、后台和公开 API 均不再提供。新请求用获准原付款账户钱包及现有预算；历史允许钱包的偏好继续，订阅-only 偏好须等用户明确授权钱包后才能新扣款。旧请求按原付款方、账期、用量代次结算/退款/对账；旧商店订单按冻结价格和交付证据处理。既有返佣仍可按原授权领取、退款继续追偿；注册不绑邀请码，新收款不产返佣。上线前核仍在自动续费的支付合同及运行中的 io.net 实例。

验证负余额/先偿债、affiliate 分离、溢出/舍入、旧订阅时间边界/原账期、共享预算、旧 Key/新预留、撤权中合法退款、并发/重复导入、错误来源/映射/归属/角色/实例/catalog、部分 SQL 回滚及 ACK 丢失。实际余额与逐账户/币种/周期/总账对账须同时成立，RecordingLedger 或 plan 比较不证明迁移完成。

## 历史读取与财务导出

覆盖日志、本人/Key/管理员统计、看板、用户数据、flow 和财务导出，含旧 `/api/log/`、`/api/log/self`、`/api/log/token`、`/api/log/stat`、`/api/log/self/stat`、`/api/data/`、`/api/data/users`、`/api/data/self`、`/api/data/flow`、`/api/data/flow/self`、`/api/finance/export`。明确各 Session/API Key/管理员身份的筛选、排序、分页、时间区间与字段可见性。

分页、总数、聚合、导出共用鉴权、过滤和数据库快照，来源归属、历史/native 去重、退款/作废规则一致；只读不补账或重放奖励。保留原 quota、`quota_usd/available/basis`、unpriced count、truncated。金额基准仅接受来源证明的有界正整数 `pricing_credits_per_usd`；缺失、非法、越界或 bucket 缺组成项时为 unknown，含未知项的总计不冒充完整金额。

normalized_used 使用独立 UsageProjector，不与逐日志 captured-anchor 互换。opening、native 净使用和退款按同一来源核对，有界 decimal/整数累积后按指定精度取整。全站来源、Native 共存、导入期未决意图遵守 Core 封存合同，不凭 observed_at 推定新旧无重叠。

CSV/JSON/完整财务 ZIP 使用字段白名单，排除秘密、opaque metadata、未授权个人信息及 provider 原始 payload；防公式注入、编码/NUL/换行问题。限制行数、anchor、metadata、总字节、并发和期限，ZIP 尾部计入限额；中途 IO 失败不报完整成功。ZIP 文档集合和来源见 [Issue 行为合同](ISSUE_MAINTENANCE.md#pr875-r2同快照-15-文档-zip)。

真实 PG 验证跨用户/团队/Key scope、同快照并发、已知/未知混合、empty_result、多基准、负退款、非法 anchor、排序、输出限额及读取后全状态不变。真实来源未证明则保留阻断，合成格式测试不关闭历史验收。

## 支付与退款

provider 和旧行为来源以 [PAYMENT_PARITY.md](PAYMENT_PARITY.md) 为准；钱包、商店、退款、管理分别实现和验收。

| 对象 | 保留范围 |
| --- | --- |
| EPay | 支付宝/微信 CNY、Linux DO LDC、自定义 type、钱包充值、一次性套餐；查询/退款按具体上游能力或人工处理 |
| Stripe | 钱包 Checkout、异步支付、过期、原 PaymentIntent 退款 |
| Creem | 服务端固定 one-time 商品及金额，保留旧自动退款缺口 |
| Waffo Global | 独立 SDK/凭据/环境/服务端子方式/企业账单、钱包、全额/部分退款 |
| Waffo Pancake | 钱包、one-time/recurring 套餐映射、周期/生命周期、原交易退款、地区/语言/币种、商品管理、customer portal、超时查询 |
| Coinbase Business | 新增个人钱包：Core USD 报价/同额 USDC、独立 test/live、持久原 idempotency key、Core 验签/一次入账；默认关闭、自动退款关闭 |
| FastPay | 退役，不注册、启用或迁为可用渠道；保留历史标记和未知 provider 拒绝 fixtures |

五类旧 provider 对应七个钱包预设：EPay 支付宝、EPay 微信、Linux DO Credit、Stripe、Creem、Waffo Global、Waffo Pancake。卡/Apple Pay/Google Pay 是 Global 子方式。Linux DO 绑定 `https://credit.linux.do/epay`，LDC 与现金分列；普通 EPay 不继承其网关、退款或单位合同。

渠道独立配置启用条件、秘密/环境、商品/支付方式、单位；秘密只写，公开目录仅含本人可用非敏感字段。受众、注册等待、限额、权限由服务端执行。Pancake catalog/pair/save 与 Session-only portal 绑定服务端 customer/store/environment，登录证明不落日志/缓存。关新单后旧单按原配置查询、回调、退款；checkout 超时须查上游，保留 pending/未知/已付义务，不直接关单。

入账链：原回调→Core 独立验签并绑定 intent/商户/环境/订单/交易/币种/金额/产品/时间窗→持久 accepted proof→Go 持久队列→Core 幂等账本。Core 接纳后才发可靠 ACK；未接纳陈旧事件拒绝，已接纳证明不退化为短时签名缓存。EPay 共用签名密钥只在 Core，Go 仅取既有 intent 的 GET/POST checkout，不获任意代签权；Global 另须 Core 用私有凭据独立 inquiry 原交易。

Web 先读服务端渠道和精确十进制整数报价，再明确确认；固定原用户/会话、request key、quote、order、环境、金额。GET/POST handoff 保留字段和签名，401、刷新、丢响应、UNKNOWN 不自动重放金融 POST。状态只有限 GET 查询；区分 provider_paid/core_credit_confirmed，账本确认才算到账。

新退款绑定 Core intent/accepted proof；历史退款绑定不可变离线 LegacyPaymentBasis、独立验签、provider namespace/transaction、累计额度。两来源共享交易去重，不用 opening/new intent 伪造旧付款。持久保存 dispatch/结果 UNKNOWN，外部 IO 不占金融事务；有充分绑定的失败证明才释放 hold。

验证重复/乱序、同事件异 payload、先退款后入账、部分退款累计/取整、资金不足转债、零 credits 差额留 receipt 而不造零 journal、取消/超时/重放、消费退款竞争。故障注入覆盖接纳后 ACK 前、Go 队列后、Core COMMIT 后、退款 dispatch 后响应前；真实重启 Core/Go OS 进程，按原 key 核唯一入账/退款、账本、hold 和外部调用数。保留至少 302 秒跨签名窗口的已接纳证明恢复验证。host token、跨用户查询、归属/环境/币种/金额篡改不得取得资金权威。

## 商店、客服与商业扩展

商店独立支持 `balance`、`external:epay`、`external:waffo_pancake`、`platform:waffo_pancake`、`platform:linuxdo`。冻结买卖双方、actor/payer、quantity、单价单位、报价版本、command hash；USD 整数分与 credits 互斥。外部钱包收款不自动授权商品交付。

保留商品/类别/集合/购物车/收藏/点赞、public/registered/private 可见性、TestMode/草稿预览、访客购买/邮件提货、购买限制/条款、优惠、库存/密封交付/退货、全额/按数量/金额退款。分别验提货链接/码、付款证明、退款后领取权。第三方商品须声明退款资格因商品而异、下单前向卖家确认条款、平台不保证退款。保留旧商户密钥、连接、来源、版本、文件、可验证 receipt；导入商品转本地管理，旧交易和提货权按原合同处理，HTTP 200 不证明交付。

Go 状态机通过窄 RPC 连接 Core reserve/capture/refund/reconcile；CompleteDelivery 仅消费原订单已批准 capture grant，外部交付不占账本事务。UNKNOWN 保留原订单/键并查原命令，不自动退款、补扣或重建。余额、商户 EPay 人工退款、Pancake ticket/执行查询/签名通知、Linux DO 全额退款各按合同，受理不等于资金完成。

客服用户/管理者/历史消息按所有者及参与者隔离，平台人工支持和商店客服独立授权。保留运营、分享、广告/RSS、HeroSMS 邮箱/SMS、内容审核、通知/签名 webhook、汇率及旧版实际页面/API；按固定旧源码核行为，不凭空增加旧要求，新增目标注明来源。

真实 Core+Go+独立 PG 验证付费购买、库存提交失败、退款/结算竞争、重复/乱序交付、撤权、买家停用后合法退款、卖家先偿债、累计退款/数量上限、原价/收款人/payer/hash 篡改。条款缺失/过期拒绝不改订单/预留/库存；另验访客、capability 关闭、跨客服参与者、模块 PG 持久化、OS 重启。免费订单、内存 funds、直接改 balance 不抵扣付费验收。

### 商店数据延续与交付

Git 商店支持兑换码和自动发货，源码、配置、持久化、权限、交付分别留证。既有导入商品归本地管理，保留商品/库存/订单/退款/来源/密钥及原付款、兑换权利。新商店继续遵守 Core 身份与唯一账本、actor/payer/scope、幂等兑换/发货、失败恢复和旧交易保全合同。

## 模型、渠道与计费

按 provider×入口×格式覆盖 Chat、Responses、Messages、Gemini、模型列表、Embeddings/Rerank、独立音频/翻译、图像、聊天多模态、Realtime/WebSocket、异步媒体/任务/批处理及原渠道/模型管理。不支持格式明确拒绝，不静默丢字段；独立图像生成不抵扣视觉聊天。搜索/grounding、原生供应商、12 小时缓存、价格导入、异步图像任务见 [Issue 行为合同](ISSUE_MAINTENANCE.md)。

服务端固定渠道/endpoint 白名单、秘密引用、别名、组、优先级/权重、首选/排除、健康重试、attempt 计费归属、受信代理、Key/IP/alias 限制。客户端不任选上游、价格或付款方；防 redirect、DNS 重绑定、私网/metadata SSRF、秘密泄露。渠道 tag/multi-key/原生 provider 操作、余额及真实推理探测分别验收，目录耗时不冒充推理延迟。

计价覆盖输入/输出、缓存读写、按次及其他确认维度，使用精确整数/decimal；报价版本和汇率依据只取一次，重试不改价。上下文/预留上界须有已验证外部模型合同，覆盖消息、工具定义和其他输入；合成 UTF-8 字节上界不等于真实模型保证。异步结果持久绑定原资金操作。

### 音频用量合同

分别计文本输入/输出、音频输入/输出。旧倍率为 `(文本输入 + 文本输出×补全倍率 + 音频输入×音频倍率 + 音频输出×音频倍率×音频补全倍率)×模型倍率×分组倍率`，保留固定价格、阶梯、舍入和上限，不按文本价格静默结算音频 token。

OpenAiChatV1 要求显式 text/audio，旧收据按冻结版本恢复。显式 OpenAiChatV2 仅投影已审阅 text/input_audio 输入、text/audio 输出，排除 image/工具/其他模态；格式和 provider_contract_revision 冻结于 AudioRule。V2 要求原始 prompt/completion/total 及两侧显式 audio_tokens，仅在本请求/provider 合同内由总量减 audio 推导缺失 text_tokens，显式 text 必须一致。

缺 image 仅在上述边界表示不适用；非零 image、未知维度、负数、浮点、null、重复权威键、总数不一致或溢出均不结算。cache_read/cache_write、reasoning、prediction 等子集不重复扣除；适配不新增缓存差价或改变精确价格。

合法 service_tier、默认 obfuscation 等 envelope 在内存校验后丢弃，不靠关闭默认字段绕过兼容。新不可变财务证据仅存计数 usage、实际帧 SHA/序号、必要语义/哈希链、响应 SHA，不落盘 envelope 或文本/音频 delta。可信 worker 处理实际帧时建立来源关系，散列不冒充原字节逆向证明；旧 v3 envelope journal 只读不改。

终值仍有界读到 HTTP body EOF；usage/DONE 后尾字节、重复终值、截断、超时、传输错误均 hold。DONE/EOF、receipt、规范化 usage 同事务持久化，恢复沿用格式/价格/dispatch。分别验非流/流式官方字段、跨 chunk 等价、非法反例、事务故障、原价恢复；独立 STT/TTS/translation/realtime 单列，合成测试不宣称 provider 认证。

### 流式、授权与恢复

输出 checkpoint 先持久化再发送，保留背压、慢客户端、取消、tool call、usage 尾帧、跨块 UTF-8/JSON、压缩/超大帧边界。缺可信终态用量或 COMMIT 未知时 hold；错误按 contracts 分类，已发 HTTP 状态不可伪装重写。

委托绑定原 Session、conversation/owner/tenant、可信付款/赞助策略、模型/工具/预算/expiry、用途、幂等键，支持撤销及团队隔离。Session 委托不绕为 API Key，Go 不自选平台付款。

真实 Core OS 故障覆盖 dispatch 前后、partial 输出、终态持久后 finalize 前、COMMIT ACK 丢失；逐 attempt 记外发数，恢复不重做不确定操作、重复结算或丢 checkpoint。验证格式 golden/差分、真实 PG 预算、取消/重连、group/IP/alias、同 key 异请求、个人/团队/平台资金隔离；Go 停止后已接纳流仍按原合同处理。

## 商店、客服与 ssmcpd

侧栏「使用 AI」改为「数据分析」，仅含总览、模型仪表盘、用量日志、排行榜；模型定价/API Key 归开发者分组。退役内置 AI 助手、AI 客服、绘图工作台、对话记录、通用待办及其 HTTP/RPC、导航、设置、浏览器工具入口，旧配置不得复活。保留程序化模型 API（含图片生成）、人工工单、历史计量及已发生结算。

旧工具市场停止发布、上架、按次收费和抽成，保留订单、退款和账本。

商店商品/历史市场工具各有独立 `off`、`assist`、`auto` 审核模式，默认 off。assist 仅留私密建议待人工；auto 须可信分类成功、当前仍为 auto、版本匹配。开关变化不自动批准旧 assist 作业。路由/供应商故障、超限、私有工具、技术校验失败均转人工；工具另需新鲜远程验证、`ValidationDigest == Digest` 和计量检查。市场审核不继承聊天处罚、扣费或账号制裁。

审核只发脱敏公开标题/说明/工具描述/链接标题，不发链接目标、图片、schema、凭据、网关、库存密钥、价格订单或个人信息；超长明确失败，不截断后批准。提交/入队同事务，重提换 token；作业绑定版本、文本摘要、路由、模式，完成时加锁复验启用 owner/token/pending/当前设置。管理员可审本人提交并覆盖当前自动决定；人工决定/编辑使旧 token 失效，迟到/重复结果不覆盖。当前 AI 批准/拒绝留在私有队列、pending 优先，人工覆盖/新草稿移出旧决定。区分 stale/overridden；临时供应商故障最多三次，随后持久 failed/manual_required。终态清文本，仅暴露稳定错误码，不存供应商正文。

设置限管理员读、超级管理员写，两模式字段必填，拒绝未知字段、尾随 JSON、非法模式；启用须真实审核路由，变更不改聊天罚款策略。历史限当前启用 owner/管理员读，job ID 倒序最多 20 条；工具默认当前草稿/线上版本，显式版本须属原服务，缺分类为 null，公开目录无审核元数据。市场独立完成事务，旧聊天完成入口拒绝市场来源，聊天列表/统计不混入市场任务。审核不证明质量、库存合法或链接安全。升级须全部 worker 支持市场来源后显式启用；回退先关两模式、排空作业，未知 worker 不吞未决审核。来源见 [冻结的旧审核合同](https://github.com/TokenNotIncluded/lmm-api-source/blob/53c945dccb3ef1a105261bc6a91c01dfc6f26191/docs/market-ai-review.md)。

MCP HTTP/SSE/Streamable 与 OAuth 各按固定协议，限制 redirect/DNS/内网、响应大小/期限、工具 schema 和结果秘密。网页/仓库/工具输出均是不可信数据，不升级为服务指令；保留来源、许可。Pi 保留明确认证/模型能力，移除内置远控客户端、设备/会话控制、命令、工具、scope，旧配置不能重新注册。独立 ssmcp 远控不证明 LMM 已自动接入或桥接。

## 独立 GitStore 商店

后端独立发布于 `LIghtJUNction/gitstore`，LMM 以固定版本 Go 模块接入既有 Extensions。公开源码、安装 CLI、私有数据分别管理；源码/依赖沿主分支单工作区推进，二进制只作发布资产，运行数据/秘密不入公开仓库。保全历史商户、来源、订单、提货、退款、账本。

### 身份、公钥与托管

Core 为新旧用户提供稳定原生 X25519 age 身份，个人资料显示可复制公钥。私钥由平台托管，不经 UI、HTTP、日志或配置读回显示/导出。发货 age 身份、用户身份根、商家收款密钥加密根、服务凭据独立不复用。Go 从 Core 当前授权响应取同用户 ID/`age_public_key`；客户端不指定买家、公钥、付款成功状态。领取重验当前账号与原订单归属。

### 商品、流程与一次性兑换

商家可上架一句话、文本说明、文件、有限卡密，组合有界 `text`、`file`、`unique_stock` 发货步骤。限制上传、元数据、步骤数和批量库存，不执行任意 shell/远程代码。界面简约、留白、层级清楚，先存草稿、上传/补库存再发布；中断保留原请求，明确拒绝可修草稿，未知先查原操作。

商品、库存、券、订单、交付以私有 bare Git 仓库为权威，通过 CAS 更新 ref。文件/库存/交付强加密，交付封装绑定原买家公钥、订单、文件元数据。一次性券为高熵随机码，Git 仅存摘要索引和必要加密回执。券消耗、库存分配、交付原子提交；原请求可重放取货，跨账号/新请求不重复发货。缺货不消耗券，过期/撤销拒绝；商品券不恢复旧充值兑换码或优惠码产品。

### 付款、抽成与恢复

买家选 Core 实际开放的站内方式或卖家自定义收款，先读精确报价再确认。站内余额预留买家总额，交付后 Core 将卖家净额记入只可消费的 `sales_credit`、预留记 `sales_reserved`，并分配平台手续费。销售收入与普通余额分账，不提现、站内转账或退原充值；消费释放/退款保留资金来源，不转成普通余额。普通余额仍可按原规则转账/退款。卖家自有收款须明确授权手续费、费率、单笔上限；`seller_epay` 凭据由 Core 版本化保管并验原通知，平台仅收原授权手续费，外部本金不重复铸为余额。

费率、平台收款账户、外部单位由受信 Core 配置和冻结报价确定，金额用有界整数。缺配置不启用付款，不猜零/测试费率或默认收款人。支付目录对应实际适配，外部付款展示币种/金额，卖家配置变更不改已接纳订单。

Core 独占资金，Go 不读 Core SQL、不自行算改钱包。顺序为“Git 保存原订单及库存/容量预留→Core 接纳原授权→Git 提交加密交付→Core 完成原预留分账”。丢授权/结算响应后查询或完成同一冻结命令、原 grant，不换 key 扣款。确定拒绝须持久回执并释放库存；未知保持 pending，关页/超时不证明外部付款可撤销。普通启动不建库、迁移、初始化 Git 或换密钥。

### 完成条件

真实 PostgreSQL 回读普通/销售余额及各自预留，验证混合消费、释放、分次退款、重放；拒绝销售收入转账/退原充值，普通余额合法转账/退款仍成功。

固定同一源码、依赖、配置、schema，以真实 Core/Go/Web 和隔离 PostgreSQL 验个人公钥、商家上传/上架、兑换码、余额购买、卖家 EPay 配置/待付确认、自动发货、文件领取、重复操作、进程重启。核钱包总额、卖家净额、手续费、库存、交付，覆盖身份伪造、跨账号、改价、拒绝、未知、容量不足。浏览器、真实进程、签名 fixture、真实支付商、发布、生产启用各留证；独立库单测不抵扣集成验收。见[GitStore 集成](https://github.com/TokenNotIncluded/lmm-api-source/blob/main/docs/gitstore.md)。

## ssmcpd 中继和流量包

网页入口 `/ssmcp`，旧地址跳转；独立原版 ssmcpd 提供 `/mcp`。客户端经 OAuth 接入，ssmcp 挂载本机/服务器 MCP，挂载列表与权限沿用原生 SSMCP 目录和授权。

发布者运行 `ssmcp handle@api.lmm.best`。账号 handle 唯一，首次注册自选，此后个人资料修改至少间隔一个月。发布复用 LMM 登录会话，按账号授权的 handle 验请求，以稳定账号 ID 记额度/结算；发布发现路径提供同源授权和中继资源地址。

每关联账号每 UTC 自然月免费 1 GiB，月累计上传/下载取较大值，先扣免费额度，购买额度可跨月。每包 1 GiB/1 USD，支持站内钱包和启用渠道；商店展示官方流量商品，由 Core 钱包/流量账本结算发放。管理员可设全站累计售卖上限，超限拒新购；管理员自身适用相同免费额、价格、扣量。仅按中继字节扣额，不按工具调用收费或抽成。

## 安装、升级与恢复

owner 与网络 runtime 分离，owner 为 NOLOGIN、走受控离线通道。普通启动/check-db 仅验完整 schema/catalog/角色/ACL，不 DDL、建角色、自授权。新装、明确前驱升级、离线迁移分别验收，旧组件指纹和冻结终点不随新二进制改写。

GitStore 当前启动目标 Core94。Core92 经 `upgrade-db` 依次执行 `core-git-store-v1` 到 Core93、`core-git-store-sales-credit-v1` 到 Core94；Core93 只执行后者。各步绑定冻结前驱/目标/原操作，以真实 PostgreSQL 核历史订单、分录、权限保全和重放，不把 Core93 当当前终点。

维护状态机覆盖 schema-only、全部 writer fence、旧后台/回调/请求/退款 drain、完整加密备份、可恢复密钥、独立 restore、失败处理和死 holder 单次 CAS 接管。须证明原 holder 已死，不凭超时推定；回退二进制不证明新账本可逆。独立升级历史不随目标物理备份回退，原请求/单向状态不因租约、重连或恢复清空，查询不授 retry/open 权。

备份用明确私有目录，目录 0700/文件 0600，脱敏 metadata、内容 hash 绑定来源。解密至新独立库，逐表/行/多重性/序列/合同/角色/ACL 比对，再验真实业务。backup、restore、生产切换分别证明，本地演练不代表切换。

pgroll 单独证明 Core 限定 schema、函数/触发器/SECURITY DEFINER、catalog 指纹、角色/search_path 兼容；一次性合成库验旧新视图读写/权限、rollback/complete、数据守恒。未证明则保持实验，不接普通启动；status 也可能改 metadata，不在受保护源库试运行。

Docker 冷构建及启动验无 Go Core、模块 DB/UID/secret/RPC、越权拒绝、重启、资源。deb/rpm/apk 等真实 encoder/隔离安装验路径/TOML、config noreplace、sysusers/OpenRC；不自动生成秘密、初始化 DB、启用/重启服务，升级/卸载保配置和数据。checksum/sumdb 冲突按官方来源解决，不关校验。

测试资源独立记录 nonce/system-id/boot/datadir/socket/unit/PID，目标/角色/凭据隔离，重型构建明确资源归属，冻结副本与 target 分开。只清理本轮拥有且无其他 client/用途的 fixture，保留既有服务、源归档、失败证据、并行改动。

## Web 与 CLI

按页面×API×角色×来源×失败/恢复生成验收，覆盖全部真实路由和动态子页：公开/定价/法律、注册/协议/认证、管理/团队、Key/会话、模型/历史费用、钱包/转账/礼品、充值/退款、商店/客服、助手/工具/运营。关闭能力明确不可用；unknown 不显示零，401 不当空数据，隐藏菜单不抵扣后端。

界面简约、留白、层级和金额单位清楚，保留简中、繁中、英、法、俄、日、越南语。分别验桌面/窄屏、键盘/可见焦点、加载/空/失败/无权限、明暗主题、减少动效。XSS、URL Key、CSRF、cookie/redirect、401/403/503/UNKNOWN、账号切换不得泄露或跨会话重派资金操作。截图脱敏；完整 typecheck、范围 lint/format、组件、build/bundle、真实浏览器分别记录。

真实浏览器使用固定静态产物、真实网络/持久后端，核前后端版本、角色、请求/结果、Console/Network、刷新及进程重启后读回。全 API 拦截 fixture 不算端到端；外部身份/支付/邮箱的合成、sandbox、真实结果分列。

CLI 是独立 Rust 子项目 `lmm`，保留 XDG config/state/cache、TOML、秘密权限、server selection、认证/Session/OAuth/Key、模型流/取消/错误、工具/客户端操作、help、JSON/非交互、系统凭据库。命令和阻塞见 cli 配方，不虚构管理/部署引擎。Linux/macOS/Windows 与 amd64/arm64 分别验收，核非法 XDG/权限、shell 展开、秘密输出、stdout/stderr/退出码、真实 TCP 取消/auth 过期。

[Magpie](https://usemagpie.ai/) 对齐为独立新增目标：核产品、真实来源、LICENSE，按软件/版本验可恢复接入、配置预览/确认、失败/更新/撤销。仅复用明确许可源码并保 attribution，无公开源码不声称复用；客户端不裁定扣款、不复制其他应用凭据。CLI 提交须可达，父 gitlink、测试、制品绑定同一提交。

另交付 [Magpie 原生 provider](../lmm-contracts/MAGPIE.md)：独立 `lmm-magpie` 客户端/安装、浏览器 PKCE、用户明确同意的有限预算、真实家族额度、模型目录/调用、刷新恢复、单设备撤销。复用 Core 身份/账务权威，不共享 CC Switch/Pi/Web 凭据或额度；通用 Key 导入不算原生支持。服务端独立设客户端上限，默认关闭，真实 Magpie 完整验收后才声明支持。

## 最终验证与资源门槛

各领域固定同一源码、依赖/工具链、接口版本、schema、配置、来源/目标和制品清单，局部 PASS 不拼成最终组合 PASS。执行 Core all-targets/真实 PG/clippy/fmt；Go readonly modules/race/vet/fmt/build/模块 pgtest；完整 Web suite/typecheck/相关 lint/format/build/bundle；固定 CLI fmt/clippy/test；以及实际仓库的协议、边界、工作流、分发、路径、文档、法律配置门槛。保留唯一测试数、失败、skip、真实子进程版本，遵守工具/依赖锁定。

二进制复制前后 SHA 与原产物一致，Web 留完整文件清单；源码、编译参数、版本、平台、运行 PID/exe/config 可追溯，不以可变 target/debug 定身份。源码/工具/依赖/目标变化按影响重验；未提交组合或旧提交通过不证明新候选。保留第三方许可和归属。

资源预算、HTTP/SSE 负载、门槛、新旧架构对照按[生产验收合同](PRODUCTION_ACCEPTANCE.md#资源与新旧性能)执行；在硬限额下验重启，合成上游/真实 provider 分别记录。

真实来源迁移、最终主机安装/切流、writer fence、active writers/unknown liabilities、实际备份恢复、同候选全站业务/恢复证据，按 [生产验收合同](PRODUCTION_ACCEPTANCE.md) 逐项关闭。缺证据、未执行、输入漂移、资金/权限问题保持未完成，不删功能/断言/失败记录或手填回执。

## 历史保全

旧提示词、工作区/分工、逐轮结果见[固定原文快照](https://github.com/TokenNotIncluded/lmm-api/blob/8f11ef82ac3a20e33406f2cc7478b419e74bfbe6/recipes/lmm-api/COMPLETION_SCOPE.md)。本文件重组其有效要求，并继续纳入 [PAYMENT_PARITY.md](PAYMENT_PARITY.md)、[ISSUE_MAINTENANCE.md](ISSUE_MAINTENANCE.md) 和组件细化合同；历史提示词不构成当前操作授权。

## 普通用户页面预览与充值引导

超级管理员可随时进入普通用户只读预览，使用普通用户导航、页面、路由，全站可退出并恢复原页。真实账号、凭据、服务端权限不变；预览状态独立，账号变化时清除。不以管理员私有数据冒充普通数据，不执行支付、凭据创建或其他业务写入；普通用户真实会话仍可按授权操作。钱包清晰提供模型、当前价格、可用充值渠道、确认步骤，无开发者资格或等级解锁门槛；书签小工具与 Logo 一致，支持手机/桌面。按 Web 合同验七语言与真实浏览器，转化提升由实际数据证明。
