# DATABASE.Data-Channels contracts

The repository keeps no running contract: no manifest, no code, no topic, no port (`README.md`, `Documentation/🧩Manual and Artifacts/INTERFACES.md`).

| What remains | Where it is now |
|---|---|
| The screen (`Scanalyzer_Devices`) | `PODS/POD.THIN/OS/Scanalyzer Devices/display.json`, the `#/devices` tab of SCANALYZER.Like.audio |
| Cross-window hand-off `postMessage({apkos:'scanalyzer', ...})` | `SCANALYZER.Like.audio/Web_Front/src/soloWindow.ts:41` (sends `action: "open"` with `tab`, `name`; receives `action: "pick"`, `:61`) |
| Last manifest and README | commit `2ee3e07` of this repository |

The retired manifest had the id `Scanalyzer_DataChannels` (`README.md`). Do not reuse that id for a different screen.

## Audit coverage

This repository holds no source, config or script file: only `README.md` and `Documentation/`. The paths above were checked in their repositories. `README.md` and the other documentation pages were not audited.
