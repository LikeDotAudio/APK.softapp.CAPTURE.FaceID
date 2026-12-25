# Development ideas — CAPTURE.FaceID

← [Wiki home](../README.md)

These are directions that the code and history show, with their reasons. Roadmap items live only in the APK.audio root `roadmap.htm`.

## One home for code
The tool code lives beside its build and tests. A pointer repository keeps the name and the tile, so the capture family stays complete without a copy.

## In the tool
- The `confidence` field stays in the schema with the value `null`. A later detector that measures likelihood can fill it without a schema change.
- `match_faces` is a pure function of two hashes (`lib/face_detector.rs:173`). A caller can store hashes and compare them without the images.
