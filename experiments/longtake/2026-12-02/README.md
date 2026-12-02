# LongTake — 60-second character replacement benchmark (2026-12-02)

This is a separate experimental track from the SAM3/H3 Relay benchmark series. It records measurements derived from the supplied ComfyUI console and operator-reported visual observations, not an independent assessment of the media.

## Environment and common configuration

- Windows, Ryzen 5 7600X, RTX 4070 12 GB (12,282 MiB reported), 64 GB RAM.
- ComfyUI 0.46.0, Python 3.12.10, PyTorch 2.14.1+cu130, comfy-aimdo 0.6.1, comfy-kitchen 0.2.41.
- Dynamic VRAM enabled, two async offload streams, PyTorch attention.
- H3 LongTake Render v1.4.0 (version from previously supplied workflow).
- Source 720 × 1280, 1439 frames at 23.976 fps; normalized output 1440 frames, 24 fps, 60 seconds.
- Output canvas 544 × 960 (522,240 pixels; configured 0.5 MP), 124-frame clips, 5-frame context and overlap, stride 119, 13 clips.
- Three image references; source_role=reference; anchor_mode=keyframe; audio_context=true; seam_match=color; source_face=blur_keep_mouth.
- Eight sampling steps per clip, 208 model patches attached on both completed runs; earlier workflow identifies the Beta2 LoRA as BFS Character Swap v1.1. Exact LoRA filename/strength for Beta7 is not printed in this log, so not independently confirmed. Prompt length 920 characters on both completed runs; seed differs. Same text encoder and VAEs shown in console context.

## Completed uncached runs

| Metric | LT01: Ref2VA Beta2 INT8 ConvRot | LT02: Beta7 Fix1 8-step Turbo INT8 HQ |
|---|---:|---:|
| Rendered / cached | 13 / 0 | 13 / 0 |
| Total execution (s) | 7670.8506 | 7428.3750 |
| Render node (s) | 7667.2792 | 7427.3954 |
| Total displayed time | 02:07:50 | 02:03:48 |
| Sampling sum (rounded seconds) | 6340 | 6234 |
| Mean full-length clip sampling (s) | 524.08 | 514.92 |
| Short final clip sampling (s) | 51 | 55 |
| Model staged (MB, as logged) | 19995 | 21872 |

Beta7 total time is 242.4756 s lower (3.16% less elapsed time). Sampling-only sum is 106 s lower. The total includes preprocessing, decoding and writing previews, but the supplied log contains no separate final Stitch execution. Do not compare the cached 2.66-second invocation with fresh generation. This is an observed comparison, not an isolated model speed benchmark: seed, runtime cache and other conditions may differ. Staged model size is not peak physical VRAM.

## Output quality / operator observations

- LT01: all clips rendered; operator reported consistently black-filled body regions and low initial visual detail. Character replacement quality did not pass. The cause of the black appearance is unconfirmed.
- LT02: operator subsequently confirmed that character replacement works. Face identity still fluctuates after the subject leaves the frame and returns. Long-duration cumulative degradation was not noticed in the earlier LongTake test; that observation does not establish identity stability or objective fidelity. No quantitative visual score or independent review of the full output is available.
- Clothing replacement is a separate pending test; no successful clothing replacement is established by this log.
- Preview initially lacked sound per operator report; final Stitch with source audio is the planned output path. The supplied log does not verify final audio muxing.
- Face preprocessing detections were 70/124 and 69/124 in clips 8 and 9, respectively; clip 2 was 119/124 and clip 11 was 110/124. This is not an identity similarity metric or proof of a causal relation to re-entry drift.

## Intermediate Beta7 attempts (excluded from full-run speed comparison)

1. Cache-only invocation: all 13 clips already cached in the existing project, 2.6579 s; not a newly generated Beta7 result.
2. Interrupted invocation: first clip sampled in 517 s; second interrupted at initialization; total 754.0025 s.
3. Resume invocation: second clip sampled in 523 s; previous MP4 duration unreadable, seam match skipped, then FFmpeg stdin BrokenPipeError during MP4 writing; total 624.5012 s. Root cause unconfirmed.
4. Fresh LT02: all 13 rendered, no cached clips, successful preview. The log does not identify what fixed the earlier writing failure.

## Next measurements

- LT03: 0.8 MP, log actual aligned canvas, same length, fixed model/LoRA/reference count and seed; record total/sampling/Stitch times separately.
- LT04: 1.0 MP under the same conditions if feasible. Neither 0.8 nor 1.0 MP has a measured result in the supplied console.
- Evaluate ordinary clothing transfer, face identity after re-entry, seam consistency, motion and source audio preservation using consented/non-sensitive test media.
- Track valid completed MP4 files and cache state; use unique project names for independent runs. Add SSD free-space and media integrity validation to the proposed LongTake batch GUI.
- Existing H3 Relay 736 × 1344 results are a different resolution and conditioning pipeline and should not be treated as a controlled speed comparison.

[Per-clip timing CSV](clip-timing.csv). Raw console, local paths, source media identifiers, prompts and reference images are intentionally excluded from this public research repository.
