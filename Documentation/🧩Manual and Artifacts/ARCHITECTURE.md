# Architecture — VISUALIZER.Simple-Data-Graphing

How to use it and how it works inside.

← [Wiki home](../README.md)

## What it is

A manifest-only softapp folder: `display.json` + `README.md`. It names one screen
of the Scanalyzer web app — the **2D** tab, `#/stats` — and files it under
`Softapps/VISUALIZER/`. `SCANALYZER.Like.audio/08_VISUALIZERS/VISUALIZER.Simple-Data-Graphing`
is a symlink back to this folder.

## Use

Open the deep link from `display.json`:

```
APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/stats
```

`dist/` is a build (gitignored in the Scanalyzer repo); it exists only after
`npx vite build` in `Web_Front/` (the monorepo's `ci.yml` does this before deploy).

## How it works

```
display.json ──read by──▶ walk_project()/place_app()   (WEB.OsApi/SRC/server.py)
                             └─▶ OS/system/project-apps.json  (application menu)
app deep link ──opens──▶ Scanalyzer Web_Front/dist  ─ tabFromHash() ─▶ StatsTab.tsx
                                                     └ ?solo=1 ─▶ soloWindow.ts (shell hand-off)
```

| File | Read by | Fields that matter |
|---|---|---|
| `display.json` | `walk_project()` / `place_app()` | `name`, `icon`, `description`, `stage`, `subGroup`, `group` |
| `display.json` | nothing | `app`, `kind`, `topic`, `arraysIn`, `dataOut`, `dataChannels` (descriptive only) |

The manifest has no `entry` and the folder has no `index.html`, so the menu lists
it as a `folder` app at stage 10. No display under `PODS/POD.THIN/OS/` frames it,
so the OS desktop has no window for it; the 2D window there is `OS/Scanalyzer 2D/`.
