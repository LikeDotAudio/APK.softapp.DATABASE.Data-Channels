# Architecture — DATABASE.Data-Channels

## What is here
`display.json` (id `Scanalyzer_DataChannels`, name "Data Channels Router", group `Scanalyzer`, sub-group `0 · The Application`, stage `10`) and documentation. No code.

## What opening it does
`app` = `APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/devices`.

1. The Scanalyzer reads the hash with `tabFromHash()` (`Web_Front/src/App.tsx`).
2. `devices` is in `TAB_IDS`, so the **DEVICES** tab opens (`components/DevicesTab/DevicesTab.tsx`, reading `src/devices.ts`).
3. `?solo=1` hides the Scanalyzer's header and tab strip (`Web_Front/src/soloWindow.ts`).

That is the screen the OS already opens as `Scanalyzer_Devices` (`OS/Scanalyzer Devices/display.json`, same URL).

## Who reads the manifest
- The Softapps walker (`walk_project()` in `PODS/POD.THIN/WEB.OsApi/SRC/server.py`) reads `entry`, `name`, `icon`, `description`, `stage`, `role`, `feeds`, `group`. No `entry`, no page: it would list as a folder app. The generated `OS/system/project-apps.json` does not list it.
- `list_displays()` walks `OS/` only; there is no OS display for this id.
- `app`, `kind`, `arraysIn`, `dataOut`, `dataChannels` are read by neither.

The route and the missing tab were fixed in the Scanalyzer (`f556eaf`). What is left is a decision: this manifest is a second name for `Scanalyzer_Devices`, describing a router no code builds — retire it, or build the router.

## Files
| File | Role |
|---|---|
| `display.json` | launcher manifest |
| `README.md` | front door |
| `Documentation/` | this wiki |
