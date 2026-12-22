# LMM API recipes

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1317888287.gif)![README views (estimated)](https://img.shields.io/github/downloads/LIghtJUNction/gh-readmeter/portfolio-readmeters/repo-1317888287.gif.svg?label=README+%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70&displayAssetName=false)
<!-- /readmeter:views -->

[简体中文](README.md) · [Application source](https://github.com/TokenNotIncluded/lmm-api-source)

This repository contains the Recipkg recipes and pinned implementation for LMM API, a model gateway with AI assistants and MCP tool access.

**LMM API brings a tool marketplace, AI assistants, and team workspaces together.** Discover MCP tools, grant an assistant access, and set a budget for its calls. Team members share identity, permissions, and usage records.

```sh
recipkg check recipes/lmm-api
recipkg build recipes/lmm-api --lang en
git submodule update --init --recursive -- generated/lmm-api-source
```

## Arch Linux (AUR)

The published component packages are pre-release binaries:

```sh
# Rust Core
yay -S lmm-api-core-bin

# Go Extensions
yay -S lmm-api-extensions-bin
```

You can use `paru` instead of `yay`. See the official package pages: [lmm-api-core-bin](https://aur.archlinux.org/packages/lmm-api-core-bin) · [lmm-api-extensions-bin](https://aur.archlinux.org/packages/lmm-api-extensions-bin). The AUR recipes specify the versions, dependencies, and supported architectures. The older Go/Web packages belong to a separate release series and are not substitutes for the current Core or Extensions.

- [Product requirements](recipes/lmm-api/PRODUCT_REQUIREMENTS.md) · [Production acceptance](recipes/lmm-api/PRODUCTION_ACCEPTANCE.md)
- [Recipe releases](.agents/RECIPKG.md) · [Implementation progress](https://github.com/TokenNotIncluded/lmm-api-source/blob/main/docs/progress.md)

Derived from [QuantumNous/new-api](https://github.com/QuantumNous/new-api). [AGPL-3.0](LICENSE) · [NOTICE](NOTICE) · [Third-party licenses](THIRD-PARTY-LICENSES.md)
