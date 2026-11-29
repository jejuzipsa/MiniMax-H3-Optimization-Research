# Integrated H3 Relay GUI Diagnostics

Local observer v1.3.0 was built for this project; no workflow processing nodes or separate probe required. Startup log confirms loaded. Files in the local package: __init__.py, aimdo_probe.py, log_store.py, web/diagnostics.js, README.md, PATCH_NOTES.md. Earlier v1.2.1 had sampler/GPU tracking but no integrated AIMDO detail.

Output directory relative to ComfyUI: output/H3Relay_Diagnostics/H3Relay_<timestamp>_<suffix>/. Four files: events.jsonl, gpu.csv, aimdo.jsonl, summary.json. Local log retention five days; archive relevant logs before cleanup.

Events record plan, window, latent shape, sampler start/end, step callbacks, append, finish. GPU CSV includes timestamps, power, utilization, VRAM, memory utilization, host RAM, RSS, PCIe RX/TX, stage, window and step. AIMDO snapshots include load/unload before/after, workspace_setting, predict before/after, callback, resident and pinned page counts, watermark, host weights, allocated/virtual cast buffer sizes and Torch allocator metrics.

Use sampling event elapsed_s and matching sampler-stage GPU rows; don't mix previous run IDs. GPU telemetry is sampled and not time-weighted unless explicitly computed. PCIe counts are device-level. VBAR endpoint readings do not expose all temporary activity during forward. A GUI error row may be from a previous failed cached run; verify current console, run ID and completion events. The G3 successful run recorded 96/96 callbacks.

This initial public archive documents the observer and derived metrics only. The actual package ZIP and source remain local; distribution awaits review of code, dependencies, attribution and privacy. Do not assume this directory is an installable ComfyUI extension.
