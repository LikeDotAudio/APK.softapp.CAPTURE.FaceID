# Principles — CAPTURE.FaceID

Ecosystem rules live in the APK.audio root's `Documentation/🏛Philosophy/` (Soft Apps laws in `Soft Apps/`).

← [Wiki home](../README.md)

| Principle | Kept by |
|---|---|
| **No second copy** (Soft Apps Law 3). The repository holds a pointer to the originals, not the files. | `README.md`; the copies were removed under LOOSE-capture-capture-document |
| **A manifest names only live endpoints.** No `topic` that nothing publishes. | `display.json` |
| **The tile stays where people look.** The folder is a launcher alias with a `route`. | `display.json` `route` |
| **The code keeps its own rules.** For this tool: Always `None` (JSON `null`): a skin-colour cluster that passes the size and aspect gates is a candidate, and nothing here measures how likely it is to be a face. | `SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/lib/face_detector.rs:10` |

## Where it falls short
The `display.json` description names controls that the current Scanalyzer web app does not have. The route still opens a working window, but the window does not run this tool.
