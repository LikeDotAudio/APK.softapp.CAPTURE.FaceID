# Architecture — CAPTURE.FaceID

## Use
Nothing runs from this folder. The code is compiled into `apkaudio_graphics_suite` (`SCANALYZER.Like.audio/graphics_suite_rs`, Scanalyzer's local server, default port `26303`):
- `POST /api/photo-id` — body is the image bytes → `PhotoIdentification` JSON.
- `POST /api/face-match` — `{"hash1": u64, "hash2": u64}` → `match_score`, and `is_same_person` when ≥ 0.75.
- CLI: `apkaudio_graphics_suite photo-id --image <file>`.
Scanalyzer's cards show the null confidence as "rule-based — no confidence measured".

## Files
| File | Entry points |
|---|---|
| `face_detector.rs` | `FaceDetector::detect_faces(img)` — skin mask (R>95, G>40, B>20, R>G, R>B, \|R−G\|>15), clusters kept when >150 px, ≥20×20, height/width 0.8–2.0; each box hashed by `compute_face_embedding` (8×8 luminance aHash); `match_faces(h1, h2)`. |
| `photo_id.rs` | `PhotoIdentifier::identify(img)` — runs the image analyzer and the face detector, labels portrait / document scan / line art / photograph / digital graphic by luminance, contrast and mean RGB, adds contrast, exposure, aspect and palette traits, and uses the analyzer's dHash as fingerprint. |
| `display.json` | Launch-grid manifest (Scanalyzer `1 · Scan`, stage 10); no `app`. |

## Data flow
image bytes → `image` crate `DynamicImage` → `ImageAnalyzer::analyze` + `FaceDetector::detect_faces` → `PhotoIdentification` (category, traits, faces, fingerprint, `confidence: null`) → JSON. Also reachable as the symlink `SCANALYZER.Like.audio/01_CAPTURES/CAPTURE.FaceID`.
