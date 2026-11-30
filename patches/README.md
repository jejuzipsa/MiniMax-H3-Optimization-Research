# Local patch register

H3 Relay base e2a7665 (official 2.0.1). Prior audit found most dirty tracked files were line-ending changes; substantive local mask change allow_empty_masks and a backup file existed.

## P01 — bounded mask preview

Local files H3Relay_preview_memory_fix.patch and H3Relay_mask_tools_preview_bounded.py, originally archived Nov 26. Applied on operator PC; git apply --reverse --check succeeded. Later workflow exposes preview_max_frames=24 and execution completed. Do not apply again or reset repository.

Design: add optional preview_max_frames (default 24, zero means all); select evenly spaced frame indices across prepared timeline using rounded linspace; composite only selected images and masks for mask_overlay. Return original full generation_mask unchanged. For 736 prepared frames at 736×1344 RGB float32, overlay tensor alone goes from ~8.14 GiB to ~0.265 GiB. This is not a guaranteed process-wide saving. For 1450 frames the unbounded overlay would be ~16.03 GiB. All generation masks still cover full timeline.

Actual diff and upstream source are not published in this initial snapshot. H3 Relay root license is GPLv3 in the reviewed local archive; review license obligations and preserve notices before distributing modified source. No blanket MIT license is assigned to upstream or mixed code here.

## P02 — experimental TextMemory/Plato interoperability (G5)

[Candidate diff](G5/H3Relay_TextMemory_Plato_G5.patch), under the upstream GPL-3.0 license ([LICENSE](G5/LICENSE)). Based on H3 Relay e2a7665, with Plato f48530f and ComfyUI v0.46.0 audited. Keep the exact adapter closures and original patcher on a shallow copy; native CLIP retains its existing clone path. Scoped to the direct native H3 consumer, not arbitrary subsequent CLIP clones or concurrent mutation. CPU tests passed (4 new, 2 upstream). Operator PC installation confirmed on Nov 30 (four CPU tests passed); the full G5 GPU run completed with release logs in all 12 windows; see [G5](../experiments/G5.md). Keep G5 patch active for the tested configuration; rollback if compatibility fails. Quality issues remain separate. The local downloadable package includes a hash-guarded installer and rollback; never overwrite unrelated changes.

## P03 — future output accumulation

Not implemented. Measure transient allocations around torch.cat and final encode, then consider bounded/incremental storage without changing frame/audio semantics.
