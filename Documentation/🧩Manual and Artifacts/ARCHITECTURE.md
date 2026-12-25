# Architecture — CAPTURE.FaceID

← [Wiki home](../README.md)

```
Launch Pad tile (display.json, route #/scanalyzer)
        |
        v
OS Scanalyzer window  (web app: no control for this tool today)

graphics_suite_rs (the tool code) ---> CLI · HTTP micro-API
```

## Files here
| File | What it is |
|---|---|
| `display.json` | Launcher pointer. |
| `README.md` | Where the code went. |

## Where the code is (under `PODS/POD.THIN/Softapps/`)
| Was here | Lives at |
|---|---|
| `face_detector.rs` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/lib/face_detector.rs`](../../../../SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/lib/face_detector.rs) |
| `photo_id.rs` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/lib/photo_id.rs`](../../../../SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/lib/photo_id.rs) |

## End state (decided 2026-10-30)
This repository stays as a launcher alias. It is not archived.
