# Research handover — 2026-11-29 (KST)

Read this document first when resuming the investigation. Then read the linked experiment and topic files. This is the current state, not a request to reinstall or reset the environment.

## Active experiment: G4

G3 finished successfully (performance), but failed qualitative acceptance. The operator has already pulled Plato's Key from bc22f5b to f48530f (fast-forward) and selected the new experimental 4B Vision key. G4 has no measured result yet. Do not claim that the Vision adapter fixes quality or performance. Check actual startup and run logs before concluding anything.

Current intended configuration:
- Windows 11, Ryzen 5 7600X, RTX 4070 12 GB, RAM 64 GB; ComfyUI 0.46.0, AIMDO 0.6.1, Kitchen 0.2.41, Python 3.12.10, Torch 2.14.1+cu130.
- DynamicVRAM on, compiler on, Fast Disk on, pinned memory on, async weight offload default 2 streams, --cache-ram 16.
- Qwen3.5 4B BF16 base, CLIPLoader type stable_diffusion (known working G3 setup).
- G4 key: minimax_h3_32b_pk_lora_vision_qwen3.5_4b.safetensors under models/clip_projections; strength 1, apply_to_pooled false, inject_token0_sink true. The custom node update is also a changed variable.
- H3RelayTextMemory bypassed; do not re-enable until compatibility is fixed. H3RelaySamplingMemory remains active, 14 GiB.
- Main H3 checkpoint, VAE, active turbo and character-swap LoRAs unchanged. 768 preset, 736 x 1344 for tested source, 24 fps, window 124, history 18, 8 steps, CFG 1, denoise 1, er_sde / normal, video/audio sigma shifts 12/3.
- SAM3 track threshold restored to 0.50; initial detect threshold 0.35, refinement 2, max_objects 1, detect_interval 1. Preview limit 24, expansion 24 px, allow_empty_masks false.
- Use the integrated workflow, not the previously rejected standalone tracking workflow.

## Next action

Run G4 with the same source, reference inputs, exact prompt and fixed seed as a G3 control when available. If testing first-frame wording instead, label it as a separate prompt variant. A short run can validate the clothing state and motion; a 40–60 second run is needed for long-run quality and throughput. Previous G3 used randomized seed and a different source than G1/G2; cache reuse also affected timing. If exact historical seed is unavailable, record that limitation rather than claiming a controlled A/B test.

Collect events.jsonl, gpu.csv, aimdo.jsonl, summary.json and the console. Record source and prepared frame counts, per-window timings, actual memory requests, conditioning sequence lengths if observable, compiler counters, mask recovery and qualitative outcomes. Inspect output at 3, 20 and 40 seconds plus window boundaries. Do not interrupt solely because the GUI shows an old error row; verify current console and event run ID.

## Findings to preserve

- A–D: compiler OFF, Fast Disk OFF and cache-none were tested and did not solve the slowdown. Do not repeat without new evidence.
- E1–E3: 17/14/12 GiB compared; 14 GiB selected as working baseline, not a proven optimum. The setting is a memory-estimation floor, not a VRAM cap.
- F1/F2: 1 vs 2 async streams did not remove the later-window stall.
- G1: AIMDO 0.6.1 did not resolve 32B stalls. G2: track threshold 0.35 did not fix a specific 730-frame missing-mask sequence.
- G3: 4B text-only + bypass completed 12/12 windows, 96/96 steps in 4h01m49s (preprocessing reused). No sustained severe transfer stall; quality not accepted.
- Operator wanted clothing replaced from frame one. Instead, the output reportedly began with the original outfit and introduced an invented hand-assisted clothing change around two seconds. This is consistent with an unintended temporal interpretation; the actual internal cause is not established.
- G3 text-only warning explicitly says VLM vision tokens are skipped, but DiT VAE reference latents/keyframes still work.
- G3 prior failures: raw 2560-dimensional conditioning reached H3 expecting 5120, due to missing key first, then clone compatibility. Bypass restored execution.

## Non-destructive rules

Never reset the H3 Relay repository or overwrite local modifications. Original H3 Relay HEAD e2a7665 (2.0.1), local allow_empty_masks change and bounded preview patch retained. Many dirty files were CRLF-only, not necessarily substantive edits. Preview patch was already applied and reverse-check passed; subsequent workflow contains its 24-frame widget and runs. Never apply it twice. No new TextMemory compatibility patch has been applied. Preserve original and working workflow JSON separately.

Use PowerShell, not CMD. Do not update the entire ComfyUI installation merely because a release exists. No unvalidated residency limiter or separate AIMDO probe should be installed. The integrated observer is v1.3.0. Local raw logs retain five days; preserve selected logs separately before expiry. Avoid sending private media, prompts or machine-specific paths to public GitHub.

See [experiment register](experiments/README.md), [memory audit](docs/memory-management.md), [encoder analysis](docs/text-encoder-analysis.md) and [roadmap](ROADMAP.md). This snapshot is based on retained local logs and previous analysis, not a new GPU execution.
