# Contracts — CAPTURE.FaceID

← [Wiki home](../README.md)

The first table is kept by this repository. The other tables are kept by `SCANALYZER_SUITE/SCANALYZER.Like.audio` at the paths given. Paths under `lib/` and `SRC/` are relative to its `graphics_suite_rs/`.

## Launcher manifest
| Key | Value | Kept by |
|---|---|---|
| `id` | `SCANALIZER_Extractor_FaceID` (the spelling is in the file) | `display.json` |
| `group` / `subGroup` / `stage` | `Ingest & Capture` / `Scanners & Classifiers` / `10` | `display.json` |
| `route` | `#/scanalyzer` | `display.json` |
| `class` / `autostart` | `execution` / `false` | `display.json` |
| Absent on purpose | `topic`, `entry`, `app` | `display.json` |

## Command line
| Subcommand | Arguments | Kept by |
|---|---|---|
| `photo-id` | `apkaudio_graphics_suite photo-id --image <file>` | `lib/main.rs:99` |

## HTTP (server default `127.0.0.1:26303`, `lib/main.rs:50-53`)
| Route | Body | Reply | Kept by |
|---|---|---|---|
| `POST /api/photo-id` | image bytes | `PhotoIdentification` JSON | `lib/server.rs:154` |
| `POST /api/face-match` | `{"hash1": n, "hash2": n}` | `match_score`, `match_percentage`, `is_same_person` (score at or above 0.75) | `lib/server.rs:259` |

The server sends `Access-Control-Allow-Origin: *` (`lib/server.rs:65-69`) and checks no identity.

## Types and settings
| Item | Fields or value | Kept by |
|---|---|---|
| `PhotoIdentification` | `primary_category`, `confidence` (always `null`), `detected_traits`, `color_palette_type`, `fingerprint_hash`, `face_detection` | `lib/photo_id.rs:6` |
| `FaceDetectionReport` | `faces_detected`, `is_portrait`, `face_boxes`, `face_tags` | `lib/face_detector.rs:18` |
| `FaceBoundingBox` | `x`, `y`, `width`, `height`, `confidence` (always `null`), `embedding_hash` (64 bits) | `lib/face_detector.rs:5` |

## Server options and limits

| Item | Value | Kept by |
|---|---|---|
| `serve` options | `--static-dir`, `--scan-root` (required), `--inventory` (optional), `-h` host, `-p` port | `lib/main.rs:47-64` |
| Request body | read with no size limit; an image is decoded with no size limit | `lib/server.rs:80-82` |
| Exported functions | `detect_faces` (`lib/face_detector.rs:28`), `match_faces` = 1 - Hamming distance / 64 (`:173`), `identify` (`lib/photo_id.rs:20`) | |

## Audit coverage

Read in full: `README.md` and `display.json` of this repository; `lib/main.rs` and `lib/server.rs` of `graphics_suite_rs`. Read in part (the cited items only): `lib/face_detector.rs`, `lib/photo_id.rs`. Not read: the licence and the other files of the Scanalyzer. Nothing was built or run.
