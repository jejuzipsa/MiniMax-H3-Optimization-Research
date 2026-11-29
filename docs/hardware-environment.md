# Hardware and configuration

| Component | Observed / configured |
| --- | --- |
| OS | Windows 11 |
| CPU | AMD Ryzen 5 7600X |
| RAM | 64 GB; startup 64,672 MiB |
| GPU | NVIDIA RTX 4070 12 GB; 12,282 MiB NVML |
| Driver | 621.24 |
| ComfyUI | 0.46.0 |
| Python | 3.12.10 |
| PyTorch | 2.14.1+cu130 |
| AIMDO | 0.6.0 initially; 0.6.1 since G1 |
| Kitchen | 0.2.41 |
| Allocator | cudaMallocAsync |
| Offload | asynchronous, 2 streams except F1 |
| Pinned memory | enabled, startup 25,868 MiB |
| Attention | global PyTorch; workflow comfy kitchen attention |
| Cache | --cache-ram 16, except D |
| Diagnostics | 1.2.1 originally, 1.3.0 integrated AIMDO probe |
| Relay | e2a7665, official 2.0.1 plus local changes |

Main checkpoint: 10Eros_Max_h3_8stepTURBO_beta7_fix1-native_int8_protected_edges_HQ.safetensors (21,872 MB staged, 208 patches in G3). Historical text encoder: qwen3vl_32b_heretic_minimax_h3_nvfp4.safetensors (14,955 MB staged). G3: qwen3.5_4b_bf16.safetensors (8,887 MB staged). Video VAE minimax_h3_video_vae_fp16.safetensors (4,965 MB staged); audio VAE minimax_h3_audio_vae_fp32.safetensors (576 MB staged). Staged size is not actual resident VRAM.

Active LoRAs: minimax_h3_fl2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors and minimax_h3_character_swap_v1.5.safetensors, both 1.0. Two other LoRAs bypassed in baseline.

No Triton installed. SeedVR2 is installed but not used in this generation path. Do not infer that unrelated plugin startup warnings cause H3 slowdown.

For local verification, use PowerShell:
```powershell
Get-CimInstance Win32_Process | Where-Object { $_.Name -like 'python*' -and $_.CommandLine -match 'main\.py' } | Format-List ProcessId,ExecutablePath,CommandLine
```

Paths are intentionally relative to the ComfyUI installation in public documentation. Version numbers reflect logged environment, not recommended universal upgrades.
