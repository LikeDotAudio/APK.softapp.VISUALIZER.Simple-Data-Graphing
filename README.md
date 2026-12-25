# 📈 Simple Data Graphing (`VISUALIZER.Simple-Data-Graphing`) — retired tile

> **Type**: Softapp launcher place — this README and its wiki, no manifest and no code. **No Launch Pad tile.**
> **The screen it used to open**: the **2D Graphs** tile, [`VISUALIZER.2D-Graphs`](../VISUALIZER.2D-Graphs/README.md), generated from the OS display [`PODS/POD.THIN/OS/Scanalyzer 2D/display.json`](../../../OS/Scanalyzer%202D/display.json) (`#/stats` of SCANALYZER.Like.audio).

Until 2026-10-30 this folder carried a `display.json` (`id` `Scanalyzer_SimpleGraphing`, `route` `#/scanalyzer-2d`) that put a second tile in the Launch Pad for the window `VISUALIZER.2D-Graphs` already opens. There is no separate "simple graphing" screen: the route opened the Scanalyzer 2D window (`#/stats`, recharts scatter / pie / bar), whose OS display already names `VISUALIZER.2D-Graphs` as its `launcher`. The manifest also described plotting "RMS levels and spectral centroid trends", which the screen does not do. Two tiles for one screen is the duplication the OS-display `launcher` convention exists to stop (LOOSE-softapps-12-softapp-folders), so the manifest went in the 2026-10-30 audit remediation. With no `display.json`, no `launcher` naming it and no page, the walker (`walk_project()` in `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py`) lists nothing here.

The removed manifest also declared the topic `APK.audio/Gui/Display/SimpleGraphing`, which nothing published or subscribed to. The last commit with it is `1faed55`; the README of that era also listed `Arrays In` (`raw_numeric_arrays`, `time_value_pairs`), `Data Out`, `Data Channels` (`apkos/scanalyzer/graphing`) and an "RMS / spectral centroid trends" description — keys the manifest had already dropped and nothing in the tree ever read.

## Bring it back

If a separate "simple" entry is ever wanted, give it an OS display with `"launcher": "APK:Softapps/VISUALIZER/VISUALIZER.Simple-Data-Graphing"` — the 4D-FaceBall pattern — and the tile comes back here, generated, with no manifest in this folder. Then regenerate the Launch Pad snapshot (`python3 PODS/POD.THIN/WEB.OsApi/SRC/build_os_manifests.py`).

The Scanalyzer's `08_VISUALIZERS/` hub used to symlink here; since SCANALYZER.Like.audio `1dc4f43` it no longer lists this folder at all.

**Remote repository**: `https://github.com/LikeDotAudio/APK.softapp.VISUALIZER.Simple-Data-Graphing.git` — a submodule of the monorepo.

[Manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md) · [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md) · [Character](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md) · [Ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->

## 📚 Wiki
Principles, architecture and delivery: [Documentation/README.md](Documentation/README.md).
