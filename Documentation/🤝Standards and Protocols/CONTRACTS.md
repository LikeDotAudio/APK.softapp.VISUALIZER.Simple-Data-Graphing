# Contracts — Simple Data Graphing

← [Wiki home](../README.md)

The repository keeps one contract: it declares nothing.

| Contract | Kept by |
|---|---|
| No `display.json` and no entry marker (`index.html`, `Cargo.toml`), so the folder gets no Launch Pad tile | `walk_project()`, `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:270` |
| A tile returns only when an OS display names this folder as `launcher` | `launcher_mirrors()`, `apps.py:235` |
| No MQTT topic | The old `APK.audio/Gui/Display/SimpleGraphing` had no publisher and no subscriber; it left with the manifest |

The screen that the old tile opened is declared by `PODS/POD.THIN/OS/Scanalyzer 2D/display.json`, id `Scanalyzer_2D`, launcher `VISUALIZER.2D-Graphs`.

## Audit coverage

Read in full: `README.md`. The repository holds no source, configuration or script file outside `Documentation/`. The `walk_project()` and `launcher_mirrors()` line numbers were checked in `WEB.OsApi/SRC/osapi/apps.py`.
