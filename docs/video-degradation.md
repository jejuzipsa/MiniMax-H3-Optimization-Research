# Long-duration video quality

Observed in C (32B) around 20 seconds and G3 (4B text-only) at 3, 20 and 40 second comparison frames. Operator described progressively rougher face detail and altered appearance; G3 also invented a clothing-changing action. Visual assessment is subjective; no private images are included.

Window 124, stride 123, history 18 = 17 preceding generated frames + 1 boundary. At 24 fps starts are approximately 0, 5.125, 10.25, 15.375, 20.5, ... seconds. The 3/20/40s examples lie in W1/W4/W8 respectively (20s is before W5 starts). Previous C W5 slowdown coincided approximately with reported degradation but correlation does not establish a common cause. G3 degradation occurred despite stable long-run sampling speed, suggesting quality must be evaluated independently.

Hypotheses: accumulated history drift, text/vision reference strength, semantic temporal interpretation, mask errors, conditioning or compression. G3's missing VLM vision tokens could reduce image semantics, but VAE guides remain. No evidence that a particular hypothesis alone explains unwanted motion. H.264 CRF27 can affect visual quality but does not itself prove time-dependent degradation.

Plan: compare source vs output at fixed timestamps and window boundaries, plus pre-encode frames vs saved video if available. Log pose/motion consistency, identity/clothing consistency, mask coverage and boundary jumps. Use controlled fixed seed and exact same source. If G4 does not resolve degradation, test history settings independently (short comparisons first, with continuity and overlap semantics checked). Avoid changing scheduler, LoRAs and compression simultaneously.

## G4 follow-up

Operator reported unwanted source-motion deviation with multiple reference angles, and stronger contrast/texture from roughly 20 seconds onward (example at 42 seconds). The angle-reference explanation is a hypothesis, not a verified causal result. A separate controlled generic editing test can distinguish source motion adherence from history accumulation. No private comparison media is published. G5 compatibility is the next engineering priority; do not alter history or encoder simultaneously.
