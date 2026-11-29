# Workflow records

Original local JSON: H3-Character-Swap-Relay-V2_261126.json. G2 repair: H3-Character-Swap-Relay-V2_G2_Repaired.json. Preserve originals and working variants independently. The standalone SAM3 tracking test was not adopted.

Baseline pipeline: LoadVideo -> PrepareSource -> SAM3 Detect/Select/Track/TrackToMask -> RecoverMasks -> ExpandMask -> WindowPlan -> loop (source VAE encoding, MiniMaxH3ReferenceToVideo, ApplyHistory, ApplyEditMask, AddGuide, SamplingMemory, CFGGuider, SamplerCustomAdvanced, separate AV latent, VAEDecode, AppendWindow) -> FinishWindows -> CreateVideo -> SaveVideo. The text encoder conditions ReferenceToVideo; main H3 + LoRAs condition guider. Native nodes and core architecture remain in use.

Baseline 768 preset, full duration, silence fallback audio, 124 window, 18 history, 8 steps, er_sde / normal, CFG1, denoise1, sigma video12/audio3, H264 CRF27. 736×1344 is observed output for portrait source; not a generic 1080p preset. G3/G4 14 GiB sampling memory, preview limit24, TextMemory bypass, 4B PK adapter. Source and prompt inputs must be explicitly supplied; historical stored prompt was blank and seed randomized.

No workflow JSON is published yet: filenames, media paths and prompts need redaction and actual G4 saved JSON was not supplied. This is a configuration record, not a downloadable workflow.
