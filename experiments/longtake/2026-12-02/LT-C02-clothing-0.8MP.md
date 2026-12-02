# LT-C02 — 0.8 MP clothing-edit benchmark (2026-12-02)

Operator task label; derived metrics only, without raw media, prompt text, local paths or source identifiers.

- Source 1080 × 1920, 368 frames at 30.0016 fps; output 672 × 1184 (795648 pixels), 294 frames at 24 fps, 12.25 s. Configured 0.8 MP per operator.
- 124-frame clips, context/overlap 5, stride 119, 3 reference images, source_role=reference, anchor=keyframe, audio_context=true, source audio conditioning present, seam_match=color.
- 8 steps, 208 patches, staged model 21872 MB (not peak VRAM). Exact model/LoRA filenames not printed; preceding setup used Beta7 Fix1.
- All 3 clips freshly rendered, zero cached. Sampling times 1144, 1210, 381 s (124, 124, 56 conditioning frames; 124, 119, 51 new frames).
- Sampling total 2735 s (45m35s), mean full clip 1177 s (19m37s).
- Render 4370.1671 s; Stitch 0.4506 s; overall 4371.8634 s (display 01:12:51). Outside reported sampling ~1637 s (37.4%); no stage-level attribution available.
- Compared with LT-C01 0.5 MP: actual pixel count 52.3% higher, full-clip sampling mean 2.22×; different source and settings prevent a controlled comparison.
- Stitch assembled three clips and reported original audio source. **Operator subsequently reported no audible sound in playback.** Audio insertion is NOT verified; inspect actual audio streams and signal levels in source and final files. Upstream Stitch uses optional audio mapping, so a source filename in the report is not proof of audio presence. No root cause confirmed.
- Visual quality not independently verified. Compiler graph breaks 11, rogues 0.
