# Principles — CAPTURE.FaceID

Both files are byte-identical copies of `SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/src/face_detector.rs` and `photo_id.rs` (checked with `cmp`, 2026-10-30); line numbers hold for both. Ecosystem rules live in the APK.audio root's `Documentation/🏛Philosophy/`.

| Principle | Kept by |
|---|---|
| **Dependency-light, explainable heuristics.** A fixed RGB skin rule plus 4-connected flood fill finds candidates; a 64-bit average hash is the "embedding"; matching is 1 − Hamming/64. No model files. | `face_detector.rs:28` `detect_faces`, `:141` `compute_face_embedding`, `:173` `match_faces` |
| **No invented confidence.** Size and aspect gates make a candidate and threshold rules make a label; neither measures a likelihood, so `confidence` is `None` (JSON `null`). | `face_detector.rs:110`, `photo_id.rs:78` |
| **Compose, do not repeat.** Photo ID reuses `ImageAnalyzer::analyze` (from CAPTURE.Image) for metrics and dHash. | `photo_id.rs:20` `identify` |
| **Results are tags.** `#face_detected`, `#face_count_<n>`, `#face_id_<hash>`, `#face_cluster_box_…` and plain trait strings for the search index. | `face_detector.rs` (`face_tags`), `photo_id.rs` (`detected_traits`) |
| **Total functions.** Every image yields a report; a zero-size box hashes to 0. | `face_detector.rs:141` |

## Where it falls short
- It is a colour-and-shape heuristic, not face recognition, though `display.json` describes "facial recognition".
- Soft Apps Law 1: `display.json` declares a display with no `app`; its topic `APK.audio/Gui/Display/SCANALIZER_Extractor_FaceID` carries nothing.
- (Kept) `SCANALYZER.Like.audio/01_CAPTURES/sync_copies.py --check` (run by the root `scanalyzer.yml`) fails on any drift from the Scanalyzer originals; `--write` copies them over.
