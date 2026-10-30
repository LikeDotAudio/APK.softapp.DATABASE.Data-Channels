# Data Channels Router (`DATABASE.Data-Channels`)

> **Type**: `web` Softapp Launcher Manifest Entry — a `display.json` and this README, no code
> **Target App Route**: `APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/devices`

---

## 🧩 Architectural Role
* **Family**: Softapps · `DATABASE`
* **Category**: `Scanalyzer` group, sub-group `0 · The Application` (`display.json`)
* **Pipeline Stage**: `10` — Device Under Test (`display.json` `"stage": "10"`)

---

## 📌 What this folder is

A manifest that points at one screen of the Scanalyzer web app (`PODS/POD.THIN/Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front`). There is no source here.

### What the route actually opens
The Scanalyzer picks its tab from the URL hash, and only these ids are tabs (`Web_Front/src/App.tsx`, `TAB_IDS`): `scanalyze`, `cloud`, `faceball`, `stats`, `groups`, `examiner`, `favorites`, `extractor`, `rename`. **`devices` is not one of them**, so `tabFromHash()` falls back and this route opens the **Scanalyze** tab. `?solo=1` hides the Scanalyzer's own header and tab strip (`Web_Front/src/soloWindow.ts`).

`Web_Front/src/devices.ts` — a reader of the OS's `GET /api/devices` with a fallback to the committed `system/trees/Discovered.json` — exists, but nothing imports it.

### How the OS sees this folder
* The OS display list (`PODS/POD.THIN/OS/system/displays.json`) has no `Scanalyzer_DataChannels` entry; the displays it lists come from `PODS/POD.THIN/OS/*/display.json`, and there is none for this id.
* The Softapps walker (`PODS/POD.THIN/WEB.OsApi/SRC/server.py`, `walk_project()`) reads `entry`, `tech`, `name`, `icon`, `description`, `stage`, `role`, `feeds` from a Softapp's `display.json`. This one has no `entry` and the folder has no page, so it would be listed as a **folder** app; `app`, `kind`, `arraysIn`, `dataOut` and `dataChannels` are not read by either reader. The generated `OS/system/project-apps.json` (2026-10-26) does not list it.

---

## ⚙️ Manifest Metadata (as declared, not as implemented)

- **Description**: EXECUTION: DEVICE UNDER TEST — Inter-softapp data channel router and postMessage / MQTT topic pipeline bus.
- **Arrays In**: `['inbound_topic_messages', 'mqtt_payload_stream']`
- **Data Out**: `['outbound_topic_messages', 'hand_off_events']`
- **Data Channels**: `['APK.audio/Gui/Display/DataChannels', 'apkos/scanalyzer/channels']`

No code in the APK.audio tree routes data channels under this name, and nothing publishes or subscribes to `apkos/scanalyzer/channels` (searched `.ts .tsx .js .py .rs`, 2026-10-30). The Scanalyzer's real cross-window hand-off is `postMessage` of `{ apkos: 'scanalyzer', … }` objects to the parent frame (`Web_Front/src/soloWindow.ts`), answered by `PODS/POD.THIN/OS/Scanalyzer/hand-off/scanalyzer-hand-off.js`.

---

## 🚀 Usage & Integration
* **Run / build / test**: nothing to run here. Build the Scanalyzer `Web_Front` to get `dist/index.html`.
* **Remote Repository**: `https://github.com/LikeDotAudio/APK.softapp.DATABASE.Data-Channels.git`

---

## 🏛 Philosophy
* **A folder says what it is by dropping a `display.json` in** — the OS contract this repository exists to satisfy (`server.py`, comment above `APP_MANIFEST`). It is the whole of this repository.
* **Declared, not built.** The router, its topics and its data arrays are intent written into the manifest; no code backs them yet. This README records that rather than describing the intent as a running feature (refusal over fabrication).

## 🛣 Plans
Plans live only in `Documentation/🛣Roadmap/roadmap.htm` at the APK.audio root.

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->

## 📚 Wiki
Principles, architecture and delivery: [Documentation/README.md](Documentation/README.md).
