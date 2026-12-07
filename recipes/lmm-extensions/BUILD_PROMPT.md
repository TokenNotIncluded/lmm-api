# Go 扩展宿主

使用 Go 构建一个 lmm-extensions 程序。contracts 依赖定义 actor/payer/scope、Core RPC 和事件语义，所有资金与身份操作通过 Core provider；不可直接读写核心数据库。PostgreSQL/HTTP/TLS、支付商、MCP 服务和 SMTP 为外部前提；gRPC/Protobuf、TOML 和维护中的 SDK 可作为锁定且许可证允许的库。Go 各模块有自己的记录、权限和窄接口，不共享一个可任意访问全部业务的全局数据库对象。

模块按显式配置启用：商店商品/订单/购物车与完整购买退款，客服消息与归属，助手预设/会话/脱敏历史/归档、工具市场和 MCP 接入、运营和支付适配、公开法律文档快照。模块存在不代表启用。未装配模型执行的助手返回不可用，不伪造对话。扩展不得根据模型输出、浏览器角色或 host token 自行授权付款、管理动作或 sponsored payer。

生产组装忽略旧内置助手聊天与工具配置。保留独立的人工工单服务和商店客服，旧助手历史及其已发生的财务记录留存。

## 支付网关与业务范围

支付适配负责向支付商下单、查询和接收回调，Core 决定这笔钱属于谁、能否入账以及能退多少。恢复旧单体 `3948a0a1ee1cefdd016a7aa45a11851545bb4b85` 的五类 provider：EPay、Stripe、Creem、Waffo Global、Waffo Pancake。EPay 包含支付宝、微信、LINUX DO Credit 和管理员明确配置的自定义 type；这些是同一协议下的支付方式。保留各网关独立的配置、凭据、环境和启用条件，不能以一个 Stripe 用例或一个 provider 枚举代替全部接入。

钱包充值、商店付款和退款分别实现并验收。旧钱包七个预设入口是 EPay 支付宝、EPay 微信、LINUX DO Credit、Stripe、Creem、Waffo、Waffo Pancake；Waffo Global 的卡、Apple Pay、Google Pay 是服务端配置的子方式。商店恢复平台余额、商户自有 EPay、商户自有 Pancake、平台 Pancake、平台 Linux DO；旧钱包有某个网关，不自动授予它商店结算能力。

Linux DO 使用 EPay 协议并以 LDC 结算，保留显式单位与定价。普通支付宝、微信仍为 CNY，不能沿用同名币种标签把 LDC 当现金。商店平台 Linux DO 绑定 `https://credit.linux.do/epay`；任意 EPay 主机不继承 Linux DO 的退款 API。Pancake 的商店退款包含申请、查询、签名通知与实际执行证据，退款申请受理不等于退款成功；Linux DO 仅按其已核实的全额退款合同，任意商户 EPay 保留人工退款状态。

FastPay 已由用户明确淘汰：不实现 adapter、不注册路由或运行配置、不提供 UI 入口，也不把历史配置迁成启用网关。历史账目和拒绝未知 provider 的负向 fixtures 可保留；保留记录不授予新付款能力。

Core 保持支付订单资金权威。原始回调先由 Core 验证签名、商户、环境、金额、币种、事件与订单归属，持久接纳后再按唯一证明消费；Go 只持有外部 IO 所需凭据、独立业务记录和窄 RPC 权限，不接触 Core 数据库。网络未知、幂等消费、退款和扣款恢复保持原 operation，不换 key、付款方或金额重新执行。关闭新下单后，已存在订单的查询、合法回调和退款继续按原凭据/配置快照处理。配置不完整或缺少必要身份、Commerce、支付权限时明确拒绝。

Web 用户入口先取得服务端渠道和精确报价，明确确认后才创建外部 checkout，再按原订单读取结果。固定商品金额不可由客户端修改；金额和 credits 使用精确十进制整数及明确单位。401、响应丢失、刷新页面不能自动重放金融写请求；支付商已收款和 Core 已入账分别展示，只有后者表示钱包到账。capability 与实际装配一致，通过三者联合验收核实。

完整产品矩阵与固定源码证据由集成配方 `lmm-api/PAYMENT_PARITY.md` 维护；本包自身保留上述全部目标，不以该集成文档作为隐藏依赖。钱包充值通过不抵扣商店外部付款、退款闭环或真实支付商验收。

## Coinbase Business Checkout

新增 `coinbase` 作为个人钱包充值方式，默认关闭，启用前配置 Coinbase Business 的 CDP API key、P-256 PEM 私钥和独立 test/live 渠道。以 ES256 JWT 调用固定官方 `business.coinbase.com/api/v1/checkouts`，sandbox 使用 `/sandbox/api/v1/checkouts`；JWT 绑定请求 method、host、path，短期有效并使用随机 nonce。按 Core 固定 USD 报价创建同数额 USDC checkout，十进制字符串最多两位小数，实际付款页使用 USDC。自动退款关闭。

外部创建前持久保存 UUIDv4 `X-Idempotency-Key`、原请求内容和原订单；保存返回的 checkout ID、合法 HTTPS 付款 URL 及状态。未知创建结果保持原单，已知 checkout 通过同环境 GET 查询；缺少可证明的幂等保留期时不自动重发不明 POST，也不换键生成第二单。合法新订单和既有订单恢复分别处理，禁用新下单仍保留原单查询和回调能力。

保留原始回调 body 和签名头交给 Core 独立验证，当前头为 `X-Webhook-Signature`，旧 `X-Hook0-Signature` 只作兼容。sandbox 与正式订阅、secret、渠道和订单环境分别绑定；sandbox 订阅带 `labels.sandbox="true"`，不能假定业务 body 含 sandbox 字段。body 的 `id` 是 checkout ID，处理不同事件时保留事件类型；仅成功付款可请求消费原 accepted proof，付款页回跳继续等待 Core 入账。

协议依据：[创建 Checkout](https://docs.cdp.coinbase.com/api-reference/business-api/rest-api/checkouts/create-checkout)、[JWT 认证](https://docs.cdp.coinbase.com/coinbase-business/authentication-authorization/api-key-authentication)、[签名验证](https://docs.cdp.coinbase.com/webhooks/verify-signatures)、[Checkout 事件](https://docs.cdp.coinbase.com/coinbase-business/checkout-apis/webhooks)与 [Sandbox](https://docs.cdp.coinbase.com/coinbase-business/checkout-apis/sandbox)。

## 宿主与运行边界

停用 io.net 模型部署入口和凭据装配，保留已有远端实例、历史操作与凭据记录供核对。套餐下单和续费回调退役，Pancake 钱包和旧钱包回调的证据队列继续接收原始付款及退款事实。

脚本仓库提供 `GET/PUT /api/scripts/repository` 和 `POST /api/scripts/repository/pull`，每次管理请求重新向 Core 验证管理员权限。配置读回只含仓库 URL、分支、版本和快照来源，不泄露秘密；保存携带读取时的 `revision`，冲突拒绝。公开 GitHub 仓库可先形成独立切片：仅从固定 GitHub archive 服务读取有界 ZIP，不运行 git、解压到文件系统或执行脚本；复用公共网络地址校验与超时，检查文件名、重复项、文件类型、数量及解压后总大小。私有仓库凭据接入须另行完成；未支持时明确拒绝非空密钥，不能静默丢弃后宣称保存成功。

拉取期间不持有数据库事务；全部内容检查通过后按原配置版本原子替换完整快照，并推进版本。配置改变、并发旧拉取、无效/空归档或网络失败不能覆盖最近成功内容。快照记录自己的来源、分支和拉取时间，不能把改后的配置冒充已发布来源；公共列表与 raw 路由读取同一持久快照，重启后可读。配置与快照只写运营独立数据库，runtime 仅有精确 SELECT/UPDATE；新表由离线 owner 安装或升级，普通启动不执行 DDL。已有安装时审阅的文件系统快照保持自身合同。

Core 事件经持久投递，consumer 按事件 ID 去重；重启或 Go 停机后恢复，不阻塞 Core 的模型链路。支持明确准入/排空与停止，已接纳记录保持可恢复；不声称模块内内存限制具有进程隔离能力。

默认配置 /etc/lmm.conf.d/extensions.toml，秘密 /etc/lmm.conf.d/secrets/extensions/，状态 /var/lib/lmm/extensions/，临时 /run/lmm/extensions/。installer/owner 和 runtime 分离；普通启动不改结构，不创建数据库角色。公开法律文档只读快照不带服务凭证、不调用 Core。Web compat 仅显式装配，不能成为绕过 Core 的身份或资金捷径。

Extore 活动授权、同步和原生插件已归档，保留商品来源和旧交易记录，导入商品转本地管理；不自动推送其 main 或触发部署。新的 Git 商店后端承担兑换码与自动兑换发货目标，实际实现和验收独立留证。未启用模块、超限、失败和依赖不可用要反馈准确错误，不返回空操作成功。

## 独立 GitStore 模块

以固定版本依赖独立 `github.com/LIghtJUNction/gitstore`，在同一 Go 宿主显式装配。商店目录、库存、券、订单与加密交付以私有 bare Git 为权威；所有服务实例使用同一仓库，CAS 提交保障一次兑换与一次库存归属。数据路径只来自受信配置，不接受 HTTP 指定任意目录或远端。显式 CLI 初始化私有仓库与独立发货 age 身份，启动拒绝缺失或不安全的状态，不自动生成密钥或迁移结构。

Core 当前授权响应提供账号 ID 与 `age_public_key`，Go 不接受浏览器自行指定 recipient。用户私钥由 Core 托管，个人资料只显示可复制的公钥。库存、文本和上传文件加密持久化，交付封装同时绑定平台与原买家，领取按当前账号与订单归属校验。文本、文件及唯一库存通过有界 `text`、`file`、`unique_stock` 步骤组合，不执行任意代码；文件、元数据、步骤和批次均有限额。

商家可保存草稿、上传文件、补库存、选择真实可用支付方式后发布。发行高熵一次性商品兑换券，原始码只在授权签发回执中出现，Git 保存摘要索引及密文。兑换消耗、库存分配和交付须原子提交；原请求可恢复原交付，跨账号或新请求不能再次消费。缺货、过期和撤销保持明确结果。重复库存导入以原 request key 恢复，换 body 冲突，已售内容不能重新入库。

资金桥只调用专用 Core RPC：当前用户报价／授权，后台原命令查询／完成，以及 Core 验证原始供应商通知。余额购买预留买家总额，交付后按冻结费率给卖家站内可消费净额与平台手续费，不提供提现。卖家自有收款要求卖家当前 Session 对费率和单笔上限明确授权；Core 保管版本化 EPay 密钥、冻结实际 CNY 报价并核验回调，平台只捕获手续费，外部本金不重复充值。Go 不读 Core SQL，不选择任意账本条目，不以 host token 代替用户或卖家授权。

费率、平台账户、支付方式与金额必须来自完整受信配置和报价。缺配置不得启用付款，500 基点等 fixture 值不成为生产默认。客户端先展示准确金额及手续费，再明确确认；原订单保留原商家版本、支付引用、命令哈希与交付引用。ACK 丢失、查询无结果或网络故障保持 pending 并按原授权恢复；Core 持久 rejected 才释放库存。付款前同时持久预留交付容量，通用 Git 写入不能占用已承诺空间。关页或超时不撤销未知外部付款。

公开入口为 `/store/git`、商店 `/api/gitstore` 与商家收款／通知 `/api/git-store`。能力目录、插件启停、来源检查和恢复 worker 按实际装配一致；停用新下单不删除历史或遗失已经接纳的资金操作。独立源码与 LMM 均在主分支单工作区交付，二进制只进发布资产；测试在 sandbox 或云端执行，完整真实 Core／Go／Web／PostgreSQL E2E 与真实支付商证据分别保留。
