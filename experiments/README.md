# Experiment register

Times are elapsed wall times unless otherwise specified. Sampler times exclude preparation/decoding. Interrupted runs are not treated as completed. Historical values are retained from the November 26 handover and subsequent local log analyses; G3 and G4 values were recomputed from the supplied events and GPU CSV for this publication.

| ID | Change | Source | Result |
| --- | --- | --- | --- |
| A | Baseline, 17 GiB, cache RAM16, compiler/Fast Disk on | 720 frames | 5h32m44s complete; severe W2–5 stalls |
| B | Compiler off | 720 | stopped 20m51s; first step 782.35s vs A 131.84s |
| C | Fast Disk off | 720 | 6h40m31s complete; W5 167m40s; quality loss reported around 20s |
| D | cache-none | 720 | stopped 7h52m59s, W4 step 4/8; RAM pressure |
| E1 | Integrated diagnostics, 17 GiB | 480 | stopped 1h39m08s, W2 7/8 |
| E2 | 14 GiB | 480 | 2h07m08s complete |
| E3 | 12 GiB | 480 | 3h04m15s complete, W3 stall |
| F1 | 14 GiB, async-offload 1 | 812 | W1 complete; W2 stopped before first completed step |
| F2 | async-offload 2 | 812 | stopped 53m06s, W2 0/8 |
| G1 | AIMDO 0.6.1 | 812 | stopped 5h26m23s, W3 5/8 |
| G2a | SAM3 track 0.35 | 812 | reference-video input error; wrong link, repaired |
| G2b | repaired workflow, track 0.35 | 812 | stopped 2h17m24s, W4 0/8 |
| G3a/b | 4B encoder, missing key then TextMemory clone conflict | 1440 | conditioning shape errors |
| G3c | 4B text-only key + TextMemory bypass, track restored 0.50 | 1440 | 4h01m49s complete; qualitative failure |
| G4 | 4B Vision key, node update f48530f | 1440 | 5h43m51s complete; W3 stall; qualitative failure |
| G5 | TextMemory compatibility patch active | 1440 | 4h32m33s complete; no comparable severe stall; qualitative concerns persist |
| G6 | Memory Optimization | 1440 | 4h35m22s complete; concurrent desktop playback reported; net benefit inconclusive |
| G7 | Temporal drift observations | historical | Qualitative report; cause unverified; investigation open |
| G8-A | 4B short-source timing | 243 | 30m10.54s complete |
| G8-B | 32B short-source timing | 243 | 40m43.35s complete; cold/warm confound |
| G8-C | Longer-window observation | 361 | W1 0/8; forced termination reported |
| G8-D | Longer-window observation | 361 | 13m29.60s interrupted; W1 0/8 |

## Completed / interrupted sampling times (minutes)

| Run | W1 | W2 | W3 | W4 | W5 | W6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 18.31 | 76.08 | 65.39 | 52.30 | 69.82 | 28.08 |
| C | 19.41 | 58.52 | 53.61 | 57.12 | 167.67 | 19.73 |
| D | 86.09 | 233.37 | 89.62 | 47.16* | — | — |
| E1 | 24.48 | 62.23* | — | — | — | — |
| E2 | 29.31 | 28.08 | 29.11 | 23.04 | — | — |
| E3 | 22.61 | 30.38 | 92.39 | 23.27 | — | — |
| F1 | 20.22 | ~16* | — | — | — | — |
| F2 | 20.85 | 13.91* | — | — | — | — |
| G1 | 20.71 | 169.33 | 114.10* | — | — | — |
| G2b | 21.51 | 32.43 | 54.98 | 2.92* | — | — |
| G3c | 11.18 | 19.24 | 19.25 | 19.61 | 21.00 | 19.04 |
| G4 | 15.51 | 24.89 | 65.17 | 22.66 | 22.19 | 24.98 |
| G5 | 13.18 | 22.18 | 20.18 | 19.80 | 21.14 | 21.15 |

* interrupted, not comparable as a completed window. G3 continues through W12; see [G3](G3.md).

A–D used six windows, 124 frames except final 107. E used four windows. F/G1/G2 planned seven windows; final 90 frames. G3 planned 12 windows; final 90. Source content, randomized seeds, masks, warm cache state and conditioning differ; no strict cross-run causal speedup claim.

## Key comparisons

A W2 step 1 163.8s at 159W; step 2 497.7s at ~90W; steps 3–8 approximately 644–654s at ~82W, PCIe RX ~29.5 GiB/s. D W1 step 1 156s at 156W, subsequent steps ~711–721s despite host free RAM recovery. C W5 was ~68W, W6 returned to ~153W. E3 W3 was ~80W and ~27 GiB/s RX; W4 recovered. G1 W1 ~151W, W2 ~67W and median RX ~31.56 GiB/s. F1 halved allocated cast buffers from 1568 to 784 MiB but W2 still stalled. G2b W3 ~99W and median RX ~26.56 GiB/s.

G2a failure: image reference was connected to a reference-video socket; native H3 required at least five video frames. Workflow repair restored 94 links (55 nodes) and preserved widgets. A separate tracking-only workflow was not adopted.
