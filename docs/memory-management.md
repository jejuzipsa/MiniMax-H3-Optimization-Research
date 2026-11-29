# Memory management and AIMDO investigation

## Observed signature

Severely slow windows have 99–100% GPU utilization, 60–90 W power, low memory-controller utilization and sustained reported PCIe RX around 26–30 GiB/s (occasionally higher). GPU utilization does not prove useful computation. NVML PCIe counters are aggregate telemetry, not a direct measurement of individual weight copies; readings near/above expected link bandwidth deserve validation of link width, units and sampling. Equal VRAM allocation does not imply equal resident contents.

The operator noted RAM/VRAM returned rapidly after completed/interrupted jobs even before the cache-none test, whereas previously allocation persisted. This is an observation, not a proven regression origin.

## Relay code audit (e2a7665)

h3_relay/text_memory.py: staged_clip clones CLIP, wraps scheduled encoding with unload_all_models before and finally after, except HIGH_VRAM. sampling_workspace clones model and supplies max(native memory estimate, configured GiB floor) during OUTER_SAMPLE, restores original function in finally, and unloads before setup and after sampling (except HIGH_VRAM). There is no demonstrated per-step unload call in the Relay wrapper.

ComfyUI v0.46.0 sampler_helpers.estimate_memory uses memory_required for single and doubled noise batch estimates, adding inference memory before model load. DynamicVRAM may use these requests differently from standard loading. E1 actual required/minimum 17/17 GiB; E2 15.3387/14; E3 15.3387/12. A 14 GiB setting is not a VRAM reservation or limit. Do not arbitrarily drop to 8 or 10 GiB.

AIMDO dynamic ModelPatcher exposes VBAR via _vbar_get(create=False), loaded_size, loaded_ram_size and pinned_memory_size; VBAR pages and watermarks are observable. Cast buffers reserve virtual address space separately from allocated physical bytes. In the audited AIMDO code residency bits describe VRAM and pinned state; VBAR pages 32 MiB, NVIDIA buffer allocation rounded to 16 MiB. Two default streams can have separate cast buffers. E runs had endpoint 0 resident pages and 0 watermark after predictions across fast and slow windows; both used 1568 MiB cast allocation. F1 one stream reduced cast allocation to 784 MiB but later slowdown persisted. G3 also had zero residency at observed prediction endpoints while throughput improved. Endpoint samples cannot see within-forward churn.

## Relevant upstream reports (investigation pointers, not proof)

- [AIMDO #118](https://github.com/Comfy-Org/comfy-aimdo/issues/118): H3 low-power / high utilization slowdowns.
- [AIMDO #128](https://github.com/Comfy-Org/comfy-aimdo/issues/128): repeated eviction / oversubscription reports.
- [AIMDO #117](https://github.com/Comfy-Org/comfy-aimdo/issues/117): multi-segment residency/transfer report.
- [ComfyUI #17902](https://github.com/Comfy-Org/ComfyUI/issues/17902) and [PR #17901](https://github.com/Comfy-Org/ComfyUI/pull/17901): separate dynamic cast buffers.
- [ComfyUI PR #17969](https://github.com/Comfy-Org/ComfyUI/pull/17969): Fast Disk and RAM policy.
- [ComfyUI #15484](https://github.com/Comfy-Org/ComfyUI/issues/15484): H3 later-generation slowdown.

Prior investigation as of Nov 28 found no verified relevant performance fix in stable ComfyUI 0.46.4 compared to 0.46.0. AIMDO 0.6.1 alone did not resolve G1. Do not treat upstream issue reports as proof of the local cause.

[H3-Optimizations](https://github.com/Zironic/H3-Optimizations) contains an experimental residency limiter. Prior audit: estimates block-equivalent page caps using module _v tuples, changes VBAR watermark at ON_LOAD, requires dynamic offload; zero cap could increase transfers. Not installed, not recommended yet. No change to actual residency policy is approved at this stage.

## Host RAM

Bound preview generation only, not actual masks (see patch register). AppendWindow concatenates CPU RGB prefixes, increasing memory and copying cost. A full 1440-frame 736×1344 float32 RGB tensor is ~15.92 GiB before temporary copies. G3 final RAM minimum 8 MiB warrants profiling. Future candidates: incremental output staging or bounded/chunked storage, with exact output, audio and overlap preservation tests. Do not make speculative changes during G4.
