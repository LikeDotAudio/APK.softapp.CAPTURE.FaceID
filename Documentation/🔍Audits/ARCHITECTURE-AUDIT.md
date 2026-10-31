# 🔍 Architecture audit — CAPTURE.FaceID (2026-10-30)

Audited against the APK.audio multi-repo architecture standard: coupling, boundaries, duplication, contracts.
← [Audits](INDEX.md) · Improvements: [🛣Roadmap/IMPROVEMENTS.md](../%F0%9F%9B%A3Roadmap/IMPROVEMENTS.md)

## Bounded context
None of its own any more. This is a pointer repo: since 2026-10-30 the extractor code it used to copy lives only in SCANALYZER.Like.audio (`graphics_suite_rs/src/face_detector.rs` and `photo_id.rs`). What is left is `display.json` and `README.md`. 13 tracked files, none of them code. Everything tracked was read.

## Context map
| Talks to | How (topic / endpoint / file / import) | Relationship |
|---|---|---|
| SCANALYZER.Like.audio | README/ARCHITECTURE link to the originals. Scanalyzer also links this folder back in as the symlink `SCANALYZER.Like.audio/01_CAPTURES/CAPTURE.FaceID -> ../../../CAPTURE/CAPTURE.FaceID` (removal handed off 2026-10-30) | Upstream owner (this repo conforms) |
| OS launch grid (WEB.OsApi walker) | `display.json` with `"route": "#/scanalyzer"` — a launcher pointer that opens the OS Scanalyzer window | Conformist |

## Scorecard
| Category | Score (0–3) | Finding |
|---|---|---|
| Coupling & Cohesion | 2 | No code. The reverse symlink from Scanalyzer is the one file-level tie left (Scanalyzer's; handoff filed). |
| Boundary Integrity | 3 | Nothing to adapt |
| Duplication Control | 3 | One home now |
| Testing & Contracts | 3 | No dead topic; the manifest names only the live `#/scanalyzer` route. Smoke `pushed` is enough for a pointer |
| Change management | 3 | Retirement documented with an end state (launcher alias) |
Score key: 3 meets the standard · 2 minor gaps · 1 significant gaps · 0 absent / violated.

## Findings
1. **Good: the copy-is-a-fork problem is fixed.** [README.md](../../README.md) maps every removed file to its single home in Scanalyzer, with how it is built and tested there. There is no sync script left to drift.
2. **The smoke check is minimal.** [SMOKE](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md) has only a "pushed" check. That is enough for a pointer.
3. **Inbound symlink — waiting on SCANALYZER.Like.audio (handoff filed).** `SCANALYZER.Like.audio/01_CAPTURES/CAPTURE.FaceID` still links this folder in. This repo's side is done (README/ARCHITECTURE name it as Scanalyzer's to drop, the end state is recorded); the link itself is Scanalyzer's change.
