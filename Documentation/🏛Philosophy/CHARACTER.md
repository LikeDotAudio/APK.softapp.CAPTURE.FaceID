# Character — CAPTURE.FaceID

← [Wiki home](../README.md)

This repository is small. It is a signpost for the Face and Photo ID tool. Its character is mostly the character of the code that it points to.

## It refuses to keep a second copy
The README records the scar: copies kept by a sync script drifted twice (`ocr.ts`, `svgConverter.ts`). The copies were removed, and the tile stayed.

## The voice of the code
These lines are from the files that this repository points to.

> Always `None` (JSON `null`): a skin-colour cluster that passes the size and aspect gates is a candidate, and nothing here measures how likely it is to be a face.
> — `lib/face_detector.rs:10`

> Refusal over fabrication — no constant stands in for a measurement.
> — `lib/face_detector.rs:12`

## An odd choice
The photo identifier calls the image analyser and the face detector again, then adds labels. It returns `confidence: None` for the category too (`lib/photo_id.rs:78`).

## A scar that is still open
The `display.json` description says: "face detector and photo-ID metadata that run in its file inspector and the FaceBall tab". The current web app does not run that tool from a control. The tab with the id `faceball` (label 4D) draws a ball of sound samples sorted by "facial response". It does not run the face detector (`Web_Front/src/components/FaceBallTab/faceRecords.ts`).
