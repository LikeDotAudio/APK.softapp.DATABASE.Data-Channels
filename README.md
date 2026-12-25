# DATABASE.Data-Channels — retired

**Retired 2026-10-30 (LOOSE-data-channels-router, owner's decision).** This repository is kept as a pointer; it holds no manifest and no code. The GitHub repository is kept, never deleted.

Its `display.json` ('Data Channels Router', id `Scanalyzer_DataChannels`) opened the very screen the OS display `Scanalyzer_Devices` opens (`#/devices` of the Scanalyzer), under a router's name; no code anywhere builds a data-channel router, and nothing publishes or subscribes to `apkos/scanalyzer/channels`.

## Where it lives now

- **The screen it opened:** `PODS/POD.THIN/OS/Scanalyzer Devices/display.json` (display `Scanalyzer_Devices`), the DEVICES tab of `SCANALYZER.Like.audio/Web_Front`.
- **The Scanalyzer's real cross-window hand-off:** `postMessage` of `{ apkos: 'scanalyzer', … }` (`Web_Front/src/soloWindow.ts`), answered by `PODS/POD.THIN/OS/Scanalyzer/hand-off/scanalyzer-hand-off.js`.
- A router, if ever wanted, is a new plan — a card in the monorepo's roadmap — not this manifest.

The last `display.json` and README are at commit `2ee3e07` of this repository.

**Wiki:** [Documentation/README.md](Documentation/README.md)

---

*MIT Licence, as the rest of APK.audio.*

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->

## Manual, contracts, character, ideas

- [Manual](Documentation/🧩Manual%20and%20Artifacts/MANUAL.md) (Simplified Technical English)
- [Contracts](Documentation/🤝Standards%20and%20Protocols/CONTRACTS.md)
- [Character](Documentation/🏛Philosophy/CHARACTER.md)
- [Development ideas](Documentation/💡Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)
