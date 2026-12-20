# 集成配方来源

本包定义整体产品边界、组件装配、历史兼容与最终交付。要求和验收分别在本包 `BUILD_PROMPT.md`、`ACCEPTANCE.md`；当前工作与完成证据统一见[源码进度列表](https://github.com/TokenNotIncluded/lmm-api-source/blob/main/docs/progress.md)，本页只保存来源。

## 固定来源

| 来源 | 用途 |
| --- | --- |
| [旧单体 go-v0.2.118](https://github.com/TokenNotIncluded/lmm-api/releases/tag/go-v0.2.118)，源码 `cc52aa195c6f2a01d703a1a407be73c31b89867d` | 可重现的旧行为比较，不依赖历史分支存在 |
| 原行为观察 `d468affecfd76a5123358732fb9a4e0cc1f63566` | 早期配方的源码观察依据，不表示当前实现 |
| 迁出 `ff01f8456b978089bce08175cbd357c3d22c3983` → 源码仓初始 `06d8b4b7c9630106c6ef47425f9e67d333bd1548` | 仓库拆分来源 |
| [本包历史来源原文](https://github.com/TokenNotIncluded/lmm-api/blob/8f11ef82ac3a20e33406f2cc7478b419e74bfbe6/recipes/lmm-api/SOURCE.md) | 逐轮变更提交、失败/通过范围及当时限制的固定记录 |
| 2026-12-08 用户确认的 Git 商店目标 | 独立项目发布、平台托管 age 身份、文本／文件／卡密、可组合发货、一次性兑换、站内余额分账与卖家自有收款；原交付要求；现仅作历史保全来源 |

2026-12-21 用户确认简化商店：停止 Git 商店新交易、仅保留卡密寄售及自营自动到账，历史权益不得删除；实现提交 [a349faed](https://github.com/TokenNotIncluded/lmm-api-source/commit/a349faed45a65483bf4dae1af1053a9628bb64fe)。

支付另按集成配方 `PAYMENT_PARITY.md` 固定的 `3948a0a1ee1cefdd016a7aa45a11851545bb4b85` 解释，不假定与上述发布提交相同。

## 当前实现与证据

父仓库 `git ls-tree HEAD generated/lmm-api-source` 给出实现提交；再从该源码提交读取 `apps/cli` 和 providers 的 gitlink。实现及其子模块不是隐藏的配方依赖，不进入 Markdown 配方归档。实施指南见[模型与计费指南](https://github.com/TokenNotIncluded/lmm-api-source/blob/main/docs/model-billing.md)、[钱包与历史指南](https://github.com/TokenNotIncluded/lmm-api-source/blob/main/docs/wallet-history.md)、[GitStore 指南](https://github.com/TokenNotIncluded/lmm-api-source/blob/main/docs/gitstore.md)，执行命令以固定源码内的文件为准。

旧记录只证明其绑定输入和明确范围；代码存在、单项自测、合成上游、真实 PG/进程、浏览器、外部服务、发布和生产分别验收。来源文档不记录动态百分比或复制另一份待办。

Git 商店的独立实现来源为 [LIghtJUNction/gitstore v0.1.0](https://github.com/LIghtJUNction/gitstore/releases/tag/v0.1.0)。LMM 实际使用的版本由源码提交中的 `services/extensions/go.mod` 与 `go.sum` 固定；私有运行数据 Git 不属于源码依赖。集成与金融合同见 [GitStore 指南](https://github.com/TokenNotIncluded/lmm-api-source/blob/main/docs/gitstore.md)、[Core 资金指南](https://github.com/TokenNotIncluded/lmm-api-source/blob/main/docs/core-git-store.md) 和 [Core RPC](https://github.com/TokenNotIncluded/lmm-api-source/blob/main/contracts/proto/lmm/core/v1/git_store.proto)。独立库的 CI、发布资产和 LMM 的真实端到端证据须分别绑定对应提交。

保留 QuantumNous/new-api、其他贡献者、AGPL-3.0-or-later、NOTICE 和第三方归属。复用代码/素材/字体须按各自许可，不推断商业授权。
