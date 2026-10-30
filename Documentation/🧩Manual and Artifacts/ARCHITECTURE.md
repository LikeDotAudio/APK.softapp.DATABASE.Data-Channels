# Architecture — DATABASE.Data-Channels

## What is here
`display.json` (id `Scanalyzer_DataChannels`, name "Data Channels Router", group `Scanalyzer`, sub-group `0 · The Application`, stage `10`) and documentation. No code.

## What opening it does
`app` = `APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/devices`.

1. The Scanalyzer reads the hash with `tabFromHash()` (`Web_Front/src/App.tsx:35`).
2. `devices` is not in `TAB_IDS` (line 33), so it returns `scanalyze` — the **Scanalyze** tab opens.
3. `?solo=1` hides the Scanalyzer's header and tab strip (`Web_Front/src/soloWindow.ts`).

## Who reads the manifest
- The Softapps walker (`walk_project()` in `PODS/POD.THIN/WEB.OsApi/SRC/server.py`) reads `entry`, `name`, `icon`, `description`, `stage`, `role`, `feeds`, `group`. No `entry`, no page: it would list as a folder app. The generated `OS/system/project-apps.json` does not list it.
- `list_displays()` walks `OS/` only; there is no OS display for this id.
- `app`, `kind`, `arraysIn`, `dataOut`, `dataChannels` are read by neither.

The open defect (route, missing tab, duplicate of `Scanalyzer_Devices`) is filed as `LOOSE-database-data-channels-display`; the fix is in the Scanalyzer's `App.tsx` or a decision to retire this manifest.

## Files
| File | Role |
|---|---|
| `display.json` | launcher manifest |
| `README.md` | front door |
| `Documentation/` | this wiki |
