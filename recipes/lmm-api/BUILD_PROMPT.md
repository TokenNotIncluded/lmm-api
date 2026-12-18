# 重建 LMM API

为个人、团队和运营者构建 Language Model Mesh：统一身份、权限、资金和模型入口，提供 Web 控制台、`lmm` 客户端与业务扩展。保留项目名 `lmm-api` 与品牌语「LMM API · 连接模型与工具，让智能自由流动」。

本入口说明装配；[产品要求](PRODUCT_REQUIREMENTS.md)、[支付矩阵](PAYMENT_PARITY.md)、[问题单合同](ISSUE_MAINTENANCE.md)、[集成验收](ACCEPTANCE.md)和[最终验收](PRODUCTION_ACCEPTANCE.md)均为必读合同。接口细节由递归组件承接，不能用本页摘要缩减范围。动态状态只记入[源码进度列表](https://github.com/TokenNotIncluded/lmm-api-source/blob/main/docs/progress.md)。

## 依赖与装配

| 依赖 | 职责与边界 |
| --- | --- |
| core | Rust 身份、权限、资金、路由、模型请求、离线安装与内部 RPC；无 Go 可独立运行，独占模型授权与计费 |
| extensions | Go 商店、客服、工具、助手、运营与支付外部 IO；独立业务库、窄 RPC，不持有 Core 数据库凭据 |
| web | React/TypeScript 静态控制台；与真实 Core/扩展联合运行，关闭的能力明确不可用 |
| cli | Rust 客户端与授权软件接入；系统凭据库、PKCE、JSON/非交互模式、可审阅动作和准确阻塞原因 |

四组件共用完整 contracts 的类型、权限、单位、版本、幂等与错误合同。按依赖装配并冻结同一最终输入，隔离测试与联合验收分别留证。

仅交付 `lmm-core`、`lmm-extensions`、`lmm` 三个程序及静态 Web。Core 保持单个 Cargo 项目，Go 模块使用同一宿主；语言和职责不变，不新增产品守护进程。第三方库锁定经审阅的兼容版本并核对许可证。

## 产品范围

逐项交付产品要求及其退役、历史保全合同；旧路径消失或能力关闭不缩减范围，客户端不裁定付款方或权限。历史商户、版本、文件、来源和交易须保留，旧导入商品转本地管理；新 Git 商店、兑换码与自动发货独立实现、验收。

支付按支付矩阵分别验收钱包、商店、退款与配置管理。Coinbase Business 另按组件合同交付：USD 报价、同额 USDC、独立验签、一次入账；充值与自动退款默认关闭，不计入旧 provider 恢复矩阵。

真实供应商、历史身份/资金/Key/订阅迁移、全页面浏览器与生产切换分别取证；合成上游、健康检查 200、配方结构或组件通过不能替代业务验收。

## 环境与运行边界

服务器支持 Linux amd64/arm64，CLI 支持 Linux/macOS/Windows amd64/arm64；浏览器最低版本和平台支持以实测界定。PostgreSQL、OS、浏览器、TLS、凭据库、反向代理和外部账号属于运行前提；冻结升级合同的 PostgreSQL 版本与前驱限制保持有效。

工具链读取固定源码声明及锁文件，并核对实际子进程版本。运行配置使用 TOML，owner/runtime 分离；普通启动不建库、不执行 DDL 或迁移。新装、首任 owner 与既有库升级使用显式 Core 子命令；真实来源读取、隔离目标、生产及付费操作遵守用户授权范围。

Web 按 web 配方实现简洁、留白充分、层级清晰的界面及七语言，准确显示时区、单位和错误。Core 独立运行、扩展停机、数据库故障、并发 SSE、慢客户端与大账本分页，按[资源硬门槛及新旧对照](PRODUCTION_ACCEPTANCE.md#资源与新旧性能)验收。

## 交付与反馈

实现保存在独立源码仓库，以可达提交的 gitlink 接入 `generated/lmm-api-source/`；CLI/providers 保持嵌套归属。源码先提交推送并核对远端，再更新父指针；配方不夹带源码。自测、独立复验、候选、安装、发布与部署分别留证。

问题单和旧候选按 ISSUE_MAINTENANCE 合同验收；迁移或关闭旧 PR 不抵扣其行为要求，修复须关联源码、反例和固定输入。

质量快照绑定暂存区模式/blob、工作区字节、未跟踪项及子模块，按基线→暂存区→工作区逐层扫描，不漏部分暂存；测试期间仅索引变化也使证据失效。full 计划保留 Mocklab selftest 原始报告，失败、空集合、skip 和环境阻断不算成功。

## 站点配置合同

Core 使用 TOML 主文件与配置目录，保留单文件兼容及独立密钥；确定加载与校验顺序，说明路径、覆盖和生效时机。获准管理员按身份验证、计费支付、模型路由编辑 TOML，具备高亮、逐项校验、并发冲突检查和原子保存，区分磁盘与运行版本。模型价格保存在独立目录；旧单项、批量选项和扩展代理不得绕过文件管理。

首页、公开页头和窄屏菜单共用有效品牌、公开 API 地址及 HeaderNavModules，保留旧数据、扩展字段、导航默认值、七语言和权限。插件在自己的网页入口校验、保存自有配置，重开后读回持久值。

## 独立 GitStore 交付目标

在独立 `LIghtJUNction/gitstore` 交付库、显式初始化 CLI、文档、测试和发布资产，以固定 Go 模块嵌入现有 Extensions。Core 保持唯一身份和账本权威，Go 不得访问 Core SQL。沿主分支单工作区推进，不创建自动部署分支；公开仓库不提交二进制、真实库存或秘密；普通启动不建库、不迁移、不自动初始化 Git。

完整行为与端到端条件遵循[独立 GitStore 商店](PRODUCT_REQUIREMENTS.md#独立-gitstore-商店)及最终验收中的 GitStore 三项：age 身份托管、商品与一次性兑换、发货、销售余额及其资金来源、卖家收款与手续费、UNKNOWN 恢复、容量预留。Core94 的固定升级路径与历史保全按[Core GitStore 指南](https://github.com/TokenNotIncluded/lmm-api-source/blob/main/docs/core-git-store.md)及最终验收执行：Core92 经 Core93 至 Core94，已有 Core93 仅执行后一步，普通启动不补迁移。

同一最终输入须通过真实 Core/Go/Web/PostgreSQL 端到端验收；供应商签名 fixture、真实支付商、独立项目发布、LMM 集成和生产启用分别记录结果。
