# Manual — CAPTURE.FaceID

← [Wiki home](../README.md)

## Purpose
This repository is a launcher for the Face and Photo ID tool. The tool code is in SCANALYZER.Like.audio. The tool can find skin-colour clusters that have the shape of a face, and put one photo into a simple category.

## Before you start
1. Get the APK.audio monorepo with its submodules.
2. To use the command line or the server, build `graphics_suite_rs` with `cargo build`.

## What the launcher tile does
1. Open the Launch Pad.
2. Select **Face & Photo ID Extractor (opens Scanalyzer)**.
3. The OS opens the Scanalyzer window.

CAUTION: The Scanalyzer web app has no control that runs this tool. Use one of the methods below.

![Scanalyzer window that the tile opens](../%F0%9F%93%B8Shots/scanalyzer.png)

*The Scanalyzer start page, from the built web app.*

## Use the command line
1. Open a terminal in `SCANALYZER.Like.audio/graphics_suite_rs`.
2. Run this command.

```bash
apkaudio_graphics_suite photo-id --image <file>
```

3. Read the result in the terminal.

## Use the local server
1. Start the server with `serve`, a built web folder and a folder to scan.

```bash
apkaudio_graphics_suite serve --static-dir <web folder> --scan-root <folder>
```

2. The server listens on `127.0.0.1:26303`.
3. Send the request from the table in Contracts.

WARNING: The server has no password and allows requests from any web origin. Keep the default host `127.0.0.1`.

## The result
CAUTION: `is_same_person` compares two 64-bit image hashes. Do not use it to identify a person.

| Field | Meaning |
|---|---|
| `faces_detected` | The number of skin-colour clusters with more than 150 pixels, at least 20 x 20 pixels, and a height/width ratio from 0.8 to 2.0. |
| `primary_category` | One of five labels. The code chooses it from the face count, luminance, contrast and mean colour. |
| `fingerprint_hash` | A difference hash of the whole image. |

![Lines that expose photo-id and face-match](../%F0%9F%93%B8Shots/FaceID.png)

*Output of a `grep` for the photo-id and face-match entry points.*

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| `faces_detected` is 0 | The skin rule or the size gate rejected the area. | Use a sharp colour photo with even light. |
| A hand or a wall is a "face" | The rule reads colour and shape only. | Check each box by eye. |

## Limits
- The detector uses a fixed RGB skin rule. It can miss faces and it can report other skin-colour areas.
- The tool gives no confidence value. The field is `null` because nothing measures it.
- This repository has no program of its own.
