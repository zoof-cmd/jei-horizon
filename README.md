# JEI-Horizon — Horizon Core API port

An experimental native Horizon port of [JEI-Horizon](https://github.com/Tameem-Zargar/JEI-Horizon),
based on Just Enough Items by mezz. See [NOTICE.md](NOTICE.md) and [LICENSE](LICENSE).

## Installation

Install the `.hmod` from this repository's releases alongside
[Horizon Core API 0.1.0](https://github.com/zoof-cmd/horizon-core-api/releases/tag/v0.1.0).
The tested engine is Horizon `nightly-2026-12-13-83fb8bb` (Minecraft 26.3,
commit `83fb8bb8165b996689d031a7b962da7b6cabf180`).

Settings and core recipe-viewer labels are available in English and Russian;
some dynamic or upstream text may remain in English.

## Status

This is an experimental port. CI built the mod and an isolated game smoke test
opened an inventory and survived `/reload`; those checks do not prove JEI
rendering or recipe behaviour. In-game functional and translation verification
is still needed.

The mod uses Horizon Core API where available and the Horizon SDK directly for
capabilities not yet wrapped. The upstream revision and licensing details are
recorded in [NOTICE.md](NOTICE.md).
