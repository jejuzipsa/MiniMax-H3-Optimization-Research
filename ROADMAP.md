# Roadmap

## Current
- [x] Record baseline A–D and failed flag tests.
- [x] Bound preview memory; retain full generation mask.
- [x] Add integrated AIMDO diagnostics locally.
- [x] Compare 17/14/12 GiB and async streams.
- [x] Record G3 complete one-minute performance result and failed quality criterion.
- [ ] G4: validate 4B Vision adapter with matching source/seed/prompt and no other intentional settings changes; note node version change.
- [ ] Separate first-frame fixed-outfit prompt test; verify no invented motion.
- [ ] If 4B Vision inadequate, test 9B INT8 Vision.

## After current test
- [ ] Quantify conditioning lengths, vision tokens and memory footprint.
- [ ] Diagnose history drift using controlled comparisons.
- [ ] Improve SAM3 reacquisition and contiguous loss recovery.
- [ ] Resolve TextMemory/Plato clone compatibility.
- [ ] Profile final host RAM minimum and incremental output storage.
- [ ] Publish reviewed sanitized workflows, diagnostic code and patches with correct upstream licensing.
- [ ] Replicate stable throughput on additional sources and cold/warm starts.

Performance goal: practical 30-second output near two hours, one-minute output within five hours on this hardware, with accepted quality and no severe stalls. Aim for typical 124-frame windows around 16–20 min; first/final shorter-window timings are not a universal target. Record every failure, cancellation and changed variable. Do not trade correctness for speed without explicitly reporting it.
