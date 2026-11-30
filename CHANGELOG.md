# Research changelog

## 2026-11-30 — G5 full GPU run
- Completed 60s source, 12 windows / 96 steps in 4h32m33s; verified 12 before/after encode release pairs.
- G4 W3 severe stall did not recur in this run; 20.74% lower observed wall time, not controlled causal attribution.
- Operator reports persistent unwanted motion and contrast drift; no quality acceptance.
- Keep G5 patch; next G6 dense memory-optimization investigation.

## 2026-11-30 — G5 installation confirmed
- Operator PowerShell installer matched original SHA256, applied only text_memory.py, retained backup and passed all four CPU contract tests.
- Restart and real-model GPU validation pending; no performance claims yet.
- Next optimization candidate: H3 Memory Optimization (dense attention); keep separate from sparse attention and step-count experiments.

## 2026-11-29 — G4 results and G5 patch candidate
- G4 completed 12 windows / 96 steps in 5h43m51s. Severe W3 slowdown recurred; visual drift and unwanted motion remain.
- Recomputed G4 telemetry from event and GPU logs; source mask recovery count zero.
- Audited Plato's Key f48530f, ComfyUI v0.46.0 and H3 Relay e2a7665; prepared minimal TextMemory compatibility diff with preserved closure ownership and native fallback.
- Six CPU contract tests passed on the archived source; apply, repeated apply, rollback and unknown-file refusal tested locally. No operator PC application or GPU verification yet.

## 2026-11-29 — initial public documentation
- Archived November 25–29 research in English; preserved observations, failures and open questions.
- G3 completed 12 windows and 96 steps; derived metrics published; quality failure retained.
- G4 configured: 4B Vision key and Plato node update bc22f5b → f48530f; no results yet.
- Documented unintended garment transition and first-frame state prompt experiment.
- Published handover, roadmap, audit and experiment register.
- Raw media, raw logs, actual workflow JSON, package source and upstream patch are withheld from initial public snapshot for privacy and licensing review.

## 2026-11-26–28 — local research
- Bounded preview patch applied; integrated diagnostics upgraded to 1.3.0.
- E1–E3 compared memory estimates, F1/F2 offload streams, G1 AIMDO 0.6.1, G2 tracking threshold.
- G2 input link repaired; G3 text projection dimension issue isolated to clone interaction and bypassed.
- G3 completed overnight; no claim of solved root cause.

## 2026-11-25–26 — baseline
- A–D: baseline, compiler-off, Fast Disk-off, cache-none.
- Identified repeated low-power/high-utilization/high-RX signature; no tested flag reliably solved it.
