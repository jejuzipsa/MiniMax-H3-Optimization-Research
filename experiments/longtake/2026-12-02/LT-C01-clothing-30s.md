# LT-C01 — 30-second clothing-edit timing record (2026-12-02)

Separate from LT01/LT02 character replacement and the planned 0.8 MP LT03. Derived from the supplied console; the task label is operator-provided. No raw media, prompt text, local paths or identifying filenames are published.

## Configuration
- Source: 1920 × 1080, 900 frames at 30 fps, 30 seconds.
- Output: 960 × 544, 522240 pixels (0.5 MP configured in preceding UI), 720 frames at 24 fps.
- Clip frames 124, context and overlap 5, stride 119, 7 clips.
- Two references; source_role=reference; anchor=keyframe; seam_match=color; audio_context=true.
- Source audio conditioning present in clips 1–6. Last clip's 0.25-second source audio ignored as too short.
- Eight steps, 208 model patches, model staged 21872 MB (not physical peak VRAM). Prior workflow/UI showed Beta7 Fix1, Character Swap v1.5 strength 1.0, Euler/simple and source_face=keep. Exact model/LoRA filenames and source_face are not explicitly printed in the completed run log; these are contextual settings, not independently verified in this run.
- Prompt length 636 characters.

## Measurements

| Clip | Conditioning frames | New output frames | Sampling seconds |
|---:|---:|---:|---:|
| 1 | 124 | 124 | 512 |
| 2 | 124 | 119 | 536 |
| 3 | 124 | 119 | 552 |
| 4 | 124 | 119 | 531 |
| 5 | 124 | 119 | 533 |
| 6 | 124 | 119 | 511 |
| 7 | 22 | 1 | 52 |

- Rendered 7/7, cached 0; preview generated.
- Render node 3742.9184 s; overall 3743.7556 s (console display 01:02:23).
- Sampling sum 3227 s (53m47s); other elapsed time approximately 516.76 s (8m37s).
- Mean full-length clip sampling: 529.17 s (8m49s). Final clip contains 16 frozen frames.
- Compiler graph breaks 13, rogues 0.
- No separate final Stitch execution shown.

## Comparison and quality status
LT02 60-second character replacement: 7428.375 s. LT-C01 30-second edit: 3743.7556 s, approximately 50.4% of LT02 elapsed time. Different video, references, audio conditioning and other settings mean this is not a controlled comparison.
Rendering completed, but clothing fidelity, face preservation, temporal consistency and final audio have not been visually or aurally verified. No quality pass/fail assigned. No evidence of an error stopping rendering. Last-clip audio warning is not a final audio-mux failure.
