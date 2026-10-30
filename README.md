# CAPTURE.FaceID

> 🔍 **Face & Photo ID Extractor** — the face-detection and photo-classification pieces of Scanalyzer's Rust graphics suite, kept as their own repository in the APK.audio Softapps suite.

---

## 🧩 Architectural Role
* **Family**: CAPTURE (Scanalyzer extractors)
* **Category**: Extractor — faces and photo type in raster images
* **Pipeline Stage**: Scanalyzer `1 · Scan`, stage `10` (from `display.json`)

---

## ⚙️ Repository Overview
Two Rust source files, no `Cargo.toml`. Both are byte-identical copies of files compiled into **`apkaudio_graphics_suite`** (`APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/src/`); `cargo check` of that crate passes with them. `SCANALYZER.Like.audio/01_CAPTURES/sync_copies.py --check` (run by the root `scanalyzer.yml`) fails on any drift from the Scanalyzer originals; `--write` copies them over.

| File | What it does |
|---|---|
| `face_detector.rs` | `FaceDetector::detect_faces(img)`: marks skin pixels with a fixed RGB rule (R>95, G>40, B>20, R>G, R>B, \|R−G\|>15), flood-fills 4-connected clusters, and keeps a cluster as a "face" when it has >150 pixels, is ≥20×20 and has height/width between 0.8 and 2.0. Each box gets a 64-bit average-hash of an 8×8 luminance grid (`compute_face_embedding`) and `confidence: null` — the size and aspect gates make a candidate, nothing measures a likelihood. Tags: `#face_detected`, `#face_count_<n>`, `#face_id_<hash>`, `#face_cluster_box_<i>_<x>_<y>`. `match_faces(h1, h2)` = 1 − Hamming distance / 64. |
| `photo_id.rs` | `PhotoIdentifier::identify(img)`: runs `image_analyzer::ImageAnalyzer::analyze` (from `CAPTURE.Image`) and the face detector, then labels the image by threshold rules — portrait if any face, else document scan / line art / photograph / digital graphic by luminance, contrast and mean RGB — plus contrast, exposure, aspect and palette traits and the analyzer's dHash as fingerprint. `confidence` is `null`: threshold rules give a label, not a likelihood. |

This is a colour-and-shape heuristic, not a trained face recogniser: the "embedding" is a perceptual hash, and no confidence is claimed (`null`, shown as "rule-based — no confidence measured" by Scanalyzer's cards).

### Where it is reached
`apkaudio_graphics_suite` (Scanalyzer's local server, default `127.0.0.1:26303`):
- `POST /api/photo-id` — body is the image bytes → `PhotoIdentification` JSON
- `POST /api/face-match` — `{"hash1": u64, "hash2": u64}` → `match_score`, and `is_same_person` when ≥ 0.75
- CLI: `apkaudio_graphics_suite photo-id --image <file>`

`display.json` declares topic `APK.audio/Gui/Display/SCANALIZER_Extractor_FaceID` and no `app`; nothing here publishes on the bus.

---

## 🚀 Usage & Integration
* **Web Portal Entry**: none of its own (no `app` key in `display.json`); reached through Scanalyzer.Like.audio and its graphics-suite API.
* **Remote Repository**: https://github.com/LikeDotAudio/APK.softapp.CAPTURE.FaceID
* **Also linked as**: `SCANALYZER.Like.audio/01_CAPTURES/CAPTURE.FaceID` (symlink). To change behaviour, edit the `graphics_suite_rs/src/` copies.

---

## 🧭 Philosophy
1. **Dependency-light, explainable heuristics.** Detection is an RGB rule plus connected components; matching is a 64-bit hash and a Hamming distance — no model files, every decision readable in `face_detector.rs`.
2. **Results are tags.** Faces and categories come back as `#hashtags` and plain strings for the `.PEAK` / search index (`face_detector.rs` `face_tags`, `photo_id.rs` `detected_traits`).
3. **Compose, do not repeat.** Photo ID reuses the image analyzer's metrics and dHash rather than recomputing them (`photo_id.rs` → `image_analyzer::ImageAnalyzer::analyze`).
4. **Total functions.** Every input image yields a report; a zero-size box hashes to 0 rather than failing (`compute_face_embedding`).

Against doctrine: the folder declares a display with no entry point (Soft Apps Law 1).

## 📚 Documentation
The wiki — principles, architecture, delivery — starts at [Documentation/README.md](Documentation/README.md).

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
