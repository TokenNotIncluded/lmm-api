# LMM API 配方

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1317888287.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872069975&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

[English](README_EN.md) · [应用源码](https://github.com/TokenNotIncluded/lmm-api-source)

这里维护 LMM API 的 Recipkg 配方和固定源码版本。LMM API 提供模型网关、AI 助手和 MCP 工具授权。

**LMM API 把工具市场、AI 助手和团队工作区连接在一起。** 你可以在市场发现 MCP 工具，为助手授权，并设置调用预算。团队成员共用一套身份、权限和用量记录。

```sh
recipkg check recipes/lmm-api
recipkg build recipes/lmm-api --lang zh-CN
git submodule update --init --recursive -- generated/lmm-api-source
```

- [产品要求](recipes/lmm-api/PRODUCT_REQUIREMENTS.md) · [生产验收](recipes/lmm-api/PRODUCTION_ACCEPTANCE.md)
- [配方发布](.agents/RECIPKG.md) · [源码进度](https://github.com/TokenNotIncluded/lmm-api-source/blob/main/docs/progress.md)

源自 [QuantumNous/new-api](https://github.com/QuantumNous/new-api)。[AGPL-3.0](LICENSE) · [NOTICE](NOTICE) · [第三方许可证](THIRD-PARTY-LICENSES.md)
