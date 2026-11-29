# Lightweight text encoders and compatibility

[Plato's Key node](https://github.com/alisson-anjos/ComfyUI-H3-Text-Encoders) and [adapter repository](https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3) provide learned projections for smaller encoders. Reported embedding similarity is not a direct video-quality metric.

G3 uses [Qwen3.5 4B BF16](https://huggingface.co/Comfy-Org/Qwen3.5/resolve/main/text_encoders/qwen3.5_4b_bf16.safetensors) with [standard 4B PK LoRA](https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3/resolve/main/qwen3.5/minimax_h3_32b_pk_lora_qwen3.5_4b.safetensors). Actual console warns text-only encoder skips VLM vision tokens from minimax_ref_items/images; VAE reference latents and keyframes remain active in DiT.

## Compatibility failure

Before G3 completion, the sampler raised RuntimeError: mat1 and mat2 shapes cannot be multiplied (178x2560 and 5120x5376). Native H3 condition_proj expects 5120-wide states; unprojected 4B states are 2560-wide. First failure omitted Plato node. Second failure had Plato node followed by H3RelayTextMemory.

Audited source: PlatosKeyPatchCLIP attaches instance-level tokenize, encode_from_tokens_scheduled, encode_from_tokens wrappers to a CLIP clone. Relay staged_clip subsequently clones it again. ComfyUI v0.46.0 CLIP.clone copies known attributes, not arbitrary instance method overrides. This explains how the projection could be lost. Reversing the order may lose the staging wrapper instead. Bypassing TextMemory allowed all sampling to finish. No compatibility patch has been applied. A future patch must preserve the adapter methods, their captured CLIP identity and the unload before/after staging behavior, and test normal and exception paths. Avoid blind copying of all instance attributes.

## G4 configuration

On Nov 29 the node README reported v0.4.2 support for experimental 4B Vision; operator updated bc22f5b -> f48530f. Use existing 4B BF16 base, [Vision adapter](https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3/resolve/main/qwen3.5/minimax_h3_32b_pk_lora_vision_qwen3.5_4b.safetensors), models/clip_projections, CLIP type stable_diffusion, strength 1, apply_to_pooled false, token0 sink true; TextMemory bypass remains. Node implementation also changed, so G4 is not strictly a one-file experiment. Vision effectiveness and any extra dependencies are unverified locally. Check runtime logs and actual vision conditioning before drawing conclusions.

If 4B Vision fails qualitative acceptance, next candidate is Qwen3.5 9B INT8 with matching experimental Vision key, after reviewing its current instructions and memory cost. Do not replace main H3 checkpoint at the same time.

## Prompt test

G3 user reported a hand-assisted clothing change around two seconds rather than clothing already replaced at frame one. The desired garment appeared, suggesting some edit instruction was reflected, but internal interpretation cannot be established from output alone.

Test separately from adapter changes:
```text
The subject is already wearing the target outfit from the first frame.
The same outfit remains unchanged throughout the entire video.
Preserve the original movements, pose sequence, timing, background and camera motion.
Only the clothing appearance is different.
```
Avoid action-oriented phrasing that invites a dressing event. Do not assume a negative-prompt string is effective at CFG=1 or that this prompt guarantees behavior. Store exact prompts and fixed seeds for future authorized test media.

## G4 result and G5 candidate (2026-11-29)

G4 completed but the severe transfer signature recurred in W3. See [G4](../experiments/G4.md). Absence of the text-only warning is not sufficient to prove that vision tags were emitted or that their projection was applied. The operator observed unwanted source-motion deviation and progressive contrast/texture drift. The G5 candidate preserves the audited adapter closures and original patcher via a shallow copy, rather than cloning away instance overrides. See [G5](../experiments/G5.md); no real GPU validation or operator application yet.
