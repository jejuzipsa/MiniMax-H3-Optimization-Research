# Local patch register

H3 Relay base e2a7665 (official 2.0.1). Prior audit found most dirty tracked files were line-ending changes; substantive local mask change allow_empty_masks and a backup file existed.

## P01 — bounded mask preview

Local files H3Relay_preview_memory_fix.patch and H3Relay_mask_tools_preview_bounded.py, originally archived Nov 26. Applied on operator PC; git apply --reverse --check succeeded. Later workflow exposes preview_max_frames=24 and execution completed. Do not apply again or reset repository.

Design: add optional preview_max_frames (default 24, zero means all); select evenly spaced frame indices across prepared timeline using rounded linspace; composite only selected images and masks for mask_overlay. Return original full generation_mask unchanged. For 736 prepared frames at 736×1344 RGB float32, overlay tensor alone goes from ~8.14 GiB to ~0.265 GiB. This is not a guaranteed process-wide saving. For 1450 frames the unbounded overlay would be ~16.03 GiB. All generation masks still cover full timeline.

Actual diff and upstream source are not published in this initial snapshot. H3 Relay root license is GPLv3 in the reviewed local archive; review license obligations and preserve notices before distributing modified source. No blanket MIT license is assigned to upstream or mixed code here.

## P02 — future TextMemory/Plato interoperability

Not implemented. Preserve instance-level CLIP adapter wrappers and correct clone identity while retaining staged unload behavior; add compatibility regression tests. Do not overwrite current working bypass.

## P03 — future output accumulation

Not implemented. Measure transient allocations around torch.cat and final encode, then consider bounded/incremental storage without changing frame/audio semantics.
