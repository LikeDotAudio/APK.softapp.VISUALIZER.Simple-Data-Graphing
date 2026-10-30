# Architecture — VISUALIZER.Simple-Data-Graphing

How to use it and how it works inside.

← [Wiki home](../README.md)

## What it is

A manifest-only softapp folder: `display.json` + `README.md`. It names one screen
of the Scanalyzer web app — the **2D** tab, `#/stats` — and files it under
`Softapps/VISUALIZER/`. `SCANALYZER.Like.audio/08_VISUALIZERS/VISUALIZER.Simple-Data-Graphing`
is a symlink back to this folder.

## Use

Pick it in the Launch Pad: its `display.json` `route` `#/scanalyzer-2d` opens the OS window
`PODS/POD.THIN/OS/Scanalyzer 2D/`, which frames

```
APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/stats
```

`dist/` is a build (gitignored in the Scanalyzer repo); the monorepo's `ci.yml` builds it before
deploy and the WEB.Frontend-Assets Dockerfile builds it in its `scanalyzer-build` stage.

## How it works

```
display.json ──read by──▶ walk_project()/place_app()   (WEB.OsApi/SRC/server.py)
                             └─▶ OS/system/project-apps.json  (application menu)
route #/scanalyzer-2d ──OS.launchApp──▶ OS/Scanalyzer 2D ──frames──▶ Web_Front/dist  ─ tabFromHash() ─▶ StatsTab.tsx
                                                     └ ?solo=1 ─▶ soloWindow.ts (shell hand-off)
```

| File | Read by | Fields that matter |
|---|---|---|
| `display.json` | `walk_project()` / `place_app()` | `name`, `icon`, `description`, `stage`, `subGroup`, `group`, `route` |
| `display.json` | nothing | `kind`, `topic`, `arraysIn`, `dataOut`, `dataChannels` (descriptive only) |

The folder has no `index.html`; the manifest is a pointer (PLAN-3415.01), so the menu lists it at
stage 10 and `OS.launchApp` opens the 2D window, `OS/Scanalyzer 2D/`, instead of the folder.
