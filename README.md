# MiniMax H3 Optimization Research

Independent, ongoing research into long-duration MiniMax H3 video editing on consumer GPUs, using H3 Relay and ComfyUI. This repository is a reproducibility and continuity archive, not an official upstream release.

## Current milestone — 2026-11-29

On an RTX 4070 12 GB with 64 GB system RAM, experiment G3 completed a 60-second, 736 × 1344, 24 fps video in **4 h 1 min 49 s**, with all 12 windows and 96 sampling steps completed. The run used Qwen3.5 4B with a text-only Plato's Key adapter and bypassed H3RelayTextMemory. Sustained low-power/high-PCIe stalls did not recur, although transient low-power samples remained. Output quality did not pass: the operator reported progressive degradation and an unintended clothing-change action. G4 (4B Vision configuration) completed in **5 h 43 min 51 s**; a severe W3 stall recurred, and qualitative issues persisted. G5 restored TextMemory and completed the full 60-second run in **4 h 32 min 33 s** (12/12 windows, 96 steps); quality concerns persist and causal performance attribution requires controlled comparison.

Earlier 30-second runs took 5 h 32 min and 6 h 40 min; one was stopped after 7 h 52 min. These are **not controlled speedup ratios**, because source material, settings and cache state differ.

| Document | Purpose |
| --- | --- |
| [HANDOVER](HANDOVER.md) | Resume research in a new session |
| [Experiment register](experiments/README.md) | All runs A–G5, including failures |
| [G3 measurements](experiments/G3.md) | Completed one-minute test and limitations |
| [G4 measurements](experiments/G4.md) | Vision run and recurring stall |
| [G5 compatibility](experiments/G5.md) | Narrow patch, validation plan and limitations |
| [G3 CSV](experiments/G3-sampler-metrics.csv) | Derived per-window telemetry |
| [Environment](docs/hardware-environment.md) | Versions and configuration |
| [Memory and AIMDO](docs/memory-management.md) | Code audit, observations, open hypotheses |
| [SAM3 tracking](docs/sam3-tracking.md) | Missing masks and recovery |
| [Encoder and prompt analysis](docs/text-encoder-analysis.md) | Compatibility and temporal semantics |
| [Video quality](docs/video-degradation.md) | History, motion and degradation |
| [Diagnostics](diagnostics/README.md) | Local observer design and measurement caveats |
| [Workflow records](workflows/README.md) | Baseline and current variant |
| [Patch register](patches/README.md) | Local modifications and preservation rules |
| [Roadmap](ROADMAP.md) | Next experiments |
| [Changelog](CHANGELOG.md) | Research updates |

## Scope and publication

Technical documentation, derived measurements and the narrow experimental G5 source diff are published. The patch is subject to upstream GPL-3.0 terms; see its accompanying license. Raw consoles, source/reference media, identifying paths and unreviewed third-party code are excluded. Original files are kept locally. Upstream code and model weights retain their own licenses. Contributions and reproducible reports are welcome; distinguish measurements from hypotheses, and use media you have permission to edit.

Upstream: [H3 Relay](https://github.com/akatz-ai/h3-relay), [ComfyUI](https://github.com/Comfy-Org/ComfyUI), [AIMDO](https://github.com/Comfy-Org/comfy-aimdo), [Plato's Key](https://github.com/alisson-anjos/ComfyUI-H3-Text-Encoders).
