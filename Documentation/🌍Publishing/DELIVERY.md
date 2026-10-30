# Delivery — CAPTURE.FaceID

## Build and test
No build file here. The originals compile in `SCANALYZER.Like.audio/graphics_suite_rs` (`cargo check` / `cargo build` there). No tests and no CI in this repo; `.apk.scripts/smoke.py` (root) checks HEAD is on origin — see [SMOKE.md](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md).

## Where it lands
- The working code lands wherever someone builds and runs `apkaudio_graphics_suite` (a local server on `127.0.0.1:26303`). No workflow builds or ships that binary, and no node image runs it.
- The source files here are copied with the Softapps tree into the WEB.Frontend-Assets and Storage-Portal (`DATABASE.server.SQL`) images and uploaded under `https://apk.audio/APK:Softapps/CAPTURE/CAPTURE.FaceID/` by the APK.audio root's `ci.yml` (`deploy.py`); nothing loads them there.

## Not automated
Building the graphics suite; any test of detection or matching (keeping the copies identical is `SCANALYZER.Like.audio/01_CAPTURES/sync_copies.py --check` (run by the root `scanalyzer.yml`) fails on any drift from the Scanalyzer originals; `--write` copies them over).

Repository: `https://github.com/LikeDotAudio/APK.softapp.CAPTURE.FaceID`
