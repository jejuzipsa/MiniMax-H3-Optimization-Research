# SAM3 tracking and recovery

Baseline SAM3.1 multiplex FP16, initial Detect threshold 0.35, refinement 2, largest mask selected, VideoTrack threshold 0.50, max_objects 1, detect_interval 1. Text condition "woman" was used in the historical workflow. Full source masks are mandatory; allow_empty_masks=false.

On the 812-frame source (prepared 821), F1, F2, G1 and G2 recovered a contiguous missing region of 730 frames (82–811 inclusive). Recovery took approximately 487–533 seconds. Track itself took ~147–159 seconds. No remaining unrecovered frames in those runs. Repeated SAM3 dynamic staging messages are not proof of a full disk reread per frame.

G2 lowered track threshold to 0.35; the same missing region persisted. Lower threshold may affect detections without restoring an existing lost track. Restored 0.50 for G3. On the different 1440-frame source, pre-G3 attempts logged ~251–256 seconds of tracking and ~17 seconds recovery. G3 successful attempt reused that preprocessing. Do not infer a SAM3 fix from the new source.

Code audit: RecoverMasks calls SAM3_Detect for each missing frame; no demonstrated temporal tracker restart. Expansion preview cap is independent of recovery and full generation masks.

Investigate reacquisition and temporal segmentation using the integrated workflow, not a separate tracker test workflow. Candidates previously reviewed: [ComfyUI-h3-explorations](https://github.com/fblissjr/ComfyUI-h3-explorations) (SAM3.1 normalization, memory selection, shot/reacquisition tools), [ComfyUI-BFSNodes](https://github.com/alisson-anjos/ComfyUI-BFSNodes) (chunked tracking). Neither has been installed or validated for the current workflow. Record first loss index, contiguous gaps, recovery count, mask overlays around loss, and timing.
