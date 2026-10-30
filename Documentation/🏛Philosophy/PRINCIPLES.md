# Principles — DATABASE.Data-Channels

A launcher manifest with no code. Ecosystem rules: the APK.audio root's `Documentation/🏛Philosophy/` — in particular `Doctrine/readme.Refusal over fabrication.md`.

| Principle | Kept by |
|---|---|
| **A folder says what it is by dropping a `display.json` in.** | `display.json`; `walk_project()` in `PODS/POD.THIN/WEB.OsApi/SRC/server.py` |
| **Declared is not built — say so.** The router, its topics and data arrays are intent in the manifest; the README records that instead of describing a running feature. | `README.md` "What the route actually opens" |

## Where it breaks its own rules
- **The route lies.** `app` ends `#/devices`, but `devices` is not in the Scanalyzer's `TAB_IDS` (`SCANALYZER.Like.audio/Web_Front/src/App.tsx:33`), so `tabFromHash()` falls back to **Scanalyze**. `Web_Front/src/devices.ts` and `components/DevicesTab/DevicesTab.tsx` exist but App.tsx does not import them.
- **The name lies.** No code routes "data channels"; nothing publishes or subscribes to `apkos/scanalyzer/channels`.
- **No OS display.** No `OS/*/display.json` has id `Scanalyzer_DataChannels`. The OS's own `OS/Scanalyzer Devices/display.json` (id `Scanalyzer_Devices`) names the same `#/devices` route.
