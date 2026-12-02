# H3 Batch GUI v1.6.23 — source archive inventory and validation

Reviewed 2026-12-02 from the operator-supplied local ZIP. The application version in `h3_batch_gui.py` is **1.6.23**, matching the latest patch entry dated 2026-11-21. The package cleanup is not a functional release; the version is unchanged.

## Scope
This is the Windows Tkinter ComfyUI API batch queue manager and its experimental H3 Relay SSD companion nodes, not the H3 LongTake implementation. No LongTake integration or model/sampler change was made. GUI requires Python 3.10+; Pillow is optional for JPEG previews. The SSD adapter accepts only reviewed ComfyUI 0.45.0 / 0.46.0 source pairs and the reviewed H3 Relay toolkit/planning hashes.

## Source inventory
- `h3_batch_gui.py`: batch registration, local video staging, reference uploads, GUI, server monitoring.
- `h3_batch_run_log.py`, `h3_time_log.py`: execution profiles, timing and memory observation.
- `h3_queue_state.py`: queue journal and ownership/recovery.
- `h3_overall_progress.py`, `h3_sampler_preview.py`: job/window/step progress and latest-frame preview.
- `h3_relay_inspect.py`, `h3_ssd_relay.py`, `h3_resume.py`: compatibility checking, SSD graph adaptation and validated manual resume.
- `H3_Batch_SSD_Relay/{__init__,engine,mask_memory}.py`: companion custom nodes and disk/mask handling.
- Windows launchers, 11 test modules and a sanitized progress fixture, current user/developer/patch documents, historical SSD design/validation notes.

## Latest functionality and limitations
v1.6.21: work-based video progress, separate from queue progress. v1.6.22: dismiss terminal GUI queue entries without deleting outputs/history. v1.6.23: explicit manual restart from verified completed decoded windows using source/reference byte hashes, stored graph and disk manifest. The current unfinished window is regenerated; SAM3 preprocessing runs again. Resume cannot verify unchanged model weights, resume an in-flight sampling step, resume with zero completed windows, retry only final export, or automatically resume pre-v1.6.23 interrupted jobs lacking snapshots.

## Cleanup / privacy
92 original regular files: 37 retained, 55 excluded (8 bytecode caches, 1 diagnostic, 28 queue histories, 12 actual user API graphs, 1 user settings file, 4 old handovers, 1 redundant debug launcher). Test fixture media/model names were replaced with synthetic placeholders without changing graph topology or numeric settings. Production Python source unchanged. Added README, VERSION, .gitignore, SHA-256 manifest; 41 files in the clean ZIP. The original ZIP was left intact. No identifying paths, actual media, real prompts, raw queue histories, diagnostics, or model weights are published in this record.

Clean local package: `H3_Batch_GUI_v1.6.23_clean.zip` (166224 bytes).
SHA-256: `fcab65066daca0296c506d46866cb7cd2863280e85613469a29e0554fa6ec0a1`.

## Revalidation
Linux Xvfb, Python 3.13.5, PyTorch 2.10.0+cpu:
- `python -m compileall -q .`: passed.
- `xvfb-run -a python -m unittest discover`: 114/114 passed, 5.794 s.
- ZIP integrity check passed.
Windows/RTX 4070 generation, long-duration quality, real GPU resume, and latest LongTake compatibility were not validated by this cleanup. Historical claims remain distinct from these tests.

## Publication status
The clean full-source ZIP was prepared locally. This commit contains the version/inventory/validation record only; it does not publish the ZIP or source tree. The existing research repository is public and its README limits publication to reviewed research material. The source archive has no standalone LICENSE file; ownership/upstream license review is needed before a public source release. Keep the original personal runtime data local.
