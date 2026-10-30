# Principles — VISUALIZER.Simple-Data-Graphing

This repository holds no code — a `display.json` and a README. The principles it
keeps are kept by the files it points at. Ecosystem rules live in the APK.audio
root `Documentation/🏛Philosophy/`; cited, not copied.

← [Wiki home](../README.md)

## Kept

1. **One build, many windows.** The screen is written once, in the Scanalyzer;
   this folder only points at it (`display.json` → `route` `#/scanalyzer-2d`, the OS
   window that frames `…/Web_Front/dist/index.html?solo=1#/stats`). The tab is chosen by
   `tabFromHash()` / `TAB_IDS` in
   `SCANALYZER.Like.audio/Web_Front/src/App.tsx:33–37`; the chart code is
   `Web_Front/src/components/StatsTab/StatsTab.tsx`. Nothing is copied here.

2. **The shell owns navigation.** With `?solo=1` the Scanalyzer drops its own
   header and tab strip and asks the shell to open another screen rather than
   switching tabs (`Web_Front/src/soloWindow.ts`, `isSolo` at line 30). Without
   `?solo=1` the page still works standalone.

3. **Soft front, no hardware** (root `Documentation/🏛Philosophy/Doctrine/readme.A frame may not write to hardware.md`).
   The 2D screen reads analysis records and draws recharts scatter, pie and bar
   charts; it writes to no device and to no bus topic.

4. **The folder files itself.** `place_app()` in
   `PODS/POD.THIN/WEB.OsApi/SRC/server.py` prefers this `display.json`'s `name`,
   `icon` and `stage` over the central placement map.

## Where the manifest breaks a principle

**Refusal over fabrication** (root `Documentation/🏛Philosophy/Doctrine/readme.Refusal over fabrication.md`)
is bent by the manifest, not by code:

- `dataChannels` names `apkos/scanalyzer/graphing`; nothing in the tree publishes
  or subscribes to it.
- `arraysIn` / `dataOut` (`raw_numeric_arrays`, `graph_render_canvas`, …) are read
  by nothing; they describe, they do not wire.
- `description` says "plotting 2-variable numeric arrays, RMS levels, and spectral
  centroid trends". The screen plots selectable features (RMS and spectral centroid
  among them, `StatsTab.tsx:18,29`) as scatter points per sample — there is no
  trend-over-time view.
- It is the same screen `VISUALIZER.2D-Graphs` opens; no "simple" screen exists.
