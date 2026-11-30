# Roadmap

## Current
- [x] Record baseline A–D and failed flag tests.
- [x] Bound preview memory; retain full generation mask.
- [x] Add integrated AIMDO diagnostics locally.
- [x] Compare 17/14/12 GiB and async streams.
- [x] Record G3 complete one-minute performance result and failed quality criterion.
- [x] G4: record completed 4B Vision-configured run; strict A/B and quality acceptance not established.
- [x] G5: audit TextMemory clone conflict; prepare narrow patch and pass six CPU contract tests.
- [x] G5: install on operator PC and pass four CPU contract tests.
- [x] G5: restart, enable TextMemory, complete full 60s GPU run (12 windows / 96 steps); quality concerns remain.
- [ ] Separate first-frame fixed-outfit prompt test; verify no invented motion.
- [x] G6: record completed Memory Optimization execution; net benefit inconclusive.
- [ ] G7: temporal quality drift observations recorded; causal investigation open.
- [x] G8: record completed encoder timing comparison and two interrupted longer-window observations; no controlled causal conclusion.
- [ ] G9: compare sparse attention separately, with quality checks.
- [ ] G10: evaluate 4–6 step Turbo separately.
- [ ] Later: compare Director Cut Studio and, if necessary, 9B INT8 Vision.

## After current test
- [ ] Quantify conditioning lengths, vision tokens and memory footprint.
- [ ] Diagnose history drift using controlled comparisons.
- [ ] Improve SAM3 reacquisition and contiguous loss recovery.
- [x] Confirm TextMemory/Plato execution on real GPU in G5.
- [ ] Replicate controlled comparison and quantify memory impact.
- [ ] Profile final host RAM minimum and incremental output storage.
- [ ] Publish reviewed sanitized workflows, diagnostic code and patches with correct upstream licensing.
- [ ] Replicate stable throughput on additional sources and cold/warm starts.

Performance goal: practical 30-second output near two hours, one-minute output within five hours on this hardware, with accepted quality and no severe stalls. Aim for typical 124-frame windows around 16–20 min; first/final shorter-window timings are not a universal target. Record every failure, cancellation and changed variable. Do not trade correctness for speed without explicitly reporting it.
