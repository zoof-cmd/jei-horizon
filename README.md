# JEI-Horizon — Horizon Core API port

An experimental native Horizon port of [JEI-Horizon](https://github.com/Tameem-Zargar/JEI-Horizon),
based on Just Enough Items by mezz. See [NOTICE.md](NOTICE.md) and [LICENSE](LICENSE).

## Installation

Install the `.hmod` from this repository's releases alongside
[Horizon Core API 0.1.0](https://github.com/zoof-cmd/horizon-core-api/releases/tag/v0.1.0).
This version targets Horizon `nightly-2026-12-18-90b0715` (Minecraft 26.3,
commit `90b0715334369c29a0ce3ad94cbcfaa97a7435f5`).

Settings and core recipe-viewer labels are available in English and Russian;
some dynamic or upstream text may remain in English.

## Status

This is an experimental port. The native mod builder compiled this version on
Linux against the pinned nightly; Windows and in-game functional and translation
verification are still needed. The older version passed an isolated game smoke
test, which did not prove JEI rendering or recipe behaviour.

The mod uses Horizon Core API where available and the Horizon SDK directly for
capabilities not yet wrapped. The upstream revision and licensing details are
recorded in [NOTICE.md](NOTICE.md).
