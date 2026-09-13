# Simple Data Graphing Visualizer (`VISUALIZER.Simple-Data-Graphing`)

> **Type**: `visualizer` Softapp Launcher Manifest Entry  
> **Target App Route**: `APK:Softapps/Scanalyzer.Like.audio/Web_Front/dist/index.html?solo=1#/stats`

---

## 📌 Architectural Purpose & Role

This directory serves as a **Softapp Launcher & Manifest Declaration** for the APK.audio WebPortal launcher.

### Why this directory contains no standalone executable source code:
- **UI & Frontend Implementation**: Built directly within the consolidated Single-Page Application (SPA) frontend in [`Scanalyzer.Like.audio`](../Scanalyzer.Like.audio/Web_Front) and loaded via deep-link routes (e.g. `APK:Softapps/Scanalyzer.Like.audio/Web_Front/dist/index.html?solo=1#/stats`).
- **Backend / DSP Engine**: Feature extraction and data processing are handled by high-performance Rust WASM engines in `oaRustCore` or centralized Python MQTT storage services.
- **Manifest Definition**: This folder registers `Simple Data Graphing Visualizer` on the WebPortal launch grid via `display.json`.

---

## ⚙️ Manifest Metadata

- **Description**: EXECUTION: DEVICE UNDER TEST — Lightweight data graphing component for plotting 2-variable numeric arrays, RMS levels, and spectral centroid trends.
- **Arrays In**: `['raw_numeric_arrays', 'time_value_pairs']`
- **Data Out**: `['graph_render_canvas', 'range_filter_bounds']`
- **Data Channels**: `['APK.audio/Gui/Display/SimpleGraphing', 'apkos/scanalyzer/graphing']`
