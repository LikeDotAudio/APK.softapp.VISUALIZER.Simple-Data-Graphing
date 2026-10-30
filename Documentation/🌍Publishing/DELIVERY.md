# Delivery — VISUALIZER.Simple-Data-Graphing

How it is built, tested and shipped, and where it lands.

← [Wiki home](../README.md)

Nothing here is built: the repo is a manifest. What ships is the Scanalyzer
screen it points at.

| Step | How | Automated? |
|---|---|---|
| Source | https://github.com/LikeDotAudio/APK.softapp.VISUALIZER.Simple-Data-Graphing, a submodule at `PODS/POD.THIN/Softapps/VISUALIZER/VISUALIZER.Simple-Data-Graphing` | Pushed by the monorepo's `.apk.scripts/deploy_all.py` |
| Menu entry | `walk_project()` in `WEB.OsApi/SRC/server.py` regenerates `PODS/POD.THIN/OS/system/project-apps.json` | When the OsApi runs its walk |
| The screen | the monorepo's `.github/workflows/ci.yml` builds `SCANALYZER.Like.audio/Web_Front` (`wasm-pack` ×2, `npm ci`, `npx vite build --base ./`) and uploads the web root with `PODS/POD.THIN/WEB.Frontend-Assets/.apk.scripts/deploy.py` over FTPS | Yes, on push to the monorepo |
| Image | WEB.Frontend-Assets copies the whole `PODS/POD.THIN/Softapps` tree to `/srv/www/Softapps` (served at `/APK:Softapps/`) | On `up-stack.sh WEB.Frontend-Assets` |
| Test | the monorepo smoke run: [SMOKE.md](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md) | By hand |

## Live URL

https://apk.audio/APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/stats
(the screen; this folder itself has no page).

## Not automated

No check that `display.json`'s `route` names an OS display; no test of the manifest at all.
The image does not build `Web_Front/dist` — a local image only serves the screen if
`dist/` was built in the working tree first.
