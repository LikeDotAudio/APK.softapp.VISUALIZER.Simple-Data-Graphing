# Manual — Simple Data Graphing (retired tile)

← [Wiki home](../README.md)

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

This repository holds no application. It once put a second Launch Pad tile on the 2D graph screen. That tile is no longer in use.

The picture shows the last manifest, read from the git history, and the files that stay.

![The retired manifest and the one file that remains](../%F0%9F%93%B8Shots/retired-manifest.png)

## Before you start

- You do not install anything from this repository.

## Open the 2D graphs

1. Open the APK.audio OS.
2. Open the Launch Pad.
3. Select the **2D Graphs** tile.

The tile opens the statistics screen of the Scanalyzer. The repository `VISUALIZER.2D-Graphs` owns that tile.

## Bring the tile back

1. Add an OS display with `"launcher": "APK:Softapps/VISUALIZER/VISUALIZER.Simple-Data-Graphing"`.
2. Run `python3 PODS/POD.THIN/WEB.OsApi/SRC/build_os_manifests.py`.

CAUTION: Do not add a `display.json` file to this folder. Two tiles for one screen then drift.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| No "Simple Data Graphing" tile | The tile is retired | Use the **2D Graphs** tile |
| The folder looks empty | The folder keeps only documentation | Read the history with `git log` |

## Limits

- The folder runs no code.
- The removed manifest named data plots that the screen does not have.
