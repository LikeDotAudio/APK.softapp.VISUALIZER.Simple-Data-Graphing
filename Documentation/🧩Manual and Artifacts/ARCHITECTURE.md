# Architecture — VISUALIZER.Simple-Data-Graphing

← [Wiki home](../README.md)

## What it is

A launcher place with **no tile**: `README.md` and this wiki. No `display.json`, no code.

## How the walker treats it

`walk_project()` (`PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py`) lists a folder when it holds an
entry marker (`index.html`, `Cargo.toml`, …), its own `display.json`, a placement in
`OS/system/pipeline.json`, or when an OS display names it as `launcher`
(`launcher_mirrors()`). None of those holds here, so it returns nothing and the Launch Pad shows no
tile. The screen it used to open is reached through the **2D Graphs** tile
(`VISUALIZER.2D-Graphs`), whose manifest is generated from `PODS/POD.THIN/OS/Scanalyzer 2D/display.json`.

```
OS/Scanalyzer 2D/display.json  "launcher": "APK:Softapps/VISUALIZER/VISUALIZER.2D-Graphs"
   └─ launcher_mirrors() ─▶ tile in VISUALIZER.2D-Graphs ─ route #/scanalyzer-2d ─▶ OS window ─▶ Scanalyzer #/stats
VISUALIZER.Simple-Data-Graphing  (nothing names it) ─▶ no tile
```

## Inbound reference

No file reference: the Scanalyzer's `08_VISUALIZERS/` symlink was removed (`1dc4f43`); it no longer lists this folder.
