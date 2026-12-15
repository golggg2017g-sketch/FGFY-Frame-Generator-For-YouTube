# SmoothFlow 165 v1.1.0 — 60 FPS Mode (`Alt+F`) & Pure Neural 4X

Release **v1.1.0** brings two major upgrades to real-time Chrome YouTube interpolation alongside critical multi-engine CUDA, frame-pacing, and memory-management fixes.

> **Benchmark Note:** Verified on **NVIDIA GeForce RTX 3080 Ti** across `1080p`, `2560×1440`, `3440×1440 (21:9)`, and `4K`.

---

## What's New in v1.1.0

### New: Dedicated 60 FPS Mode (`60•F1080`) & Instant Toggle (`Alt+F`)
- Solves frame drops on native `60 FPS` videos at `1440p` and `4K`, delivering smooth, locked **`60 → 120 FPS`** playback (with `Auto-Cap`) without sacrificing 1440p/4K sharpness.
- **Fast Flow + Direct Full-Res Bilateral HLSL Warp:** Estimates optical flow & occlusion internally at ~1080p (`~8–10 ms` TensorRT pass / `~10.5–12.0 ms` total cycle), then warps **untouched native 1440p / 4K `F0`/`F1` frames** directly in HLSL with full `ComputeStaticUiMask` protection for crisp text, subtitles, and player UI.
- **Instant Live Switching (`Alt+F`):** Toggle between **`≤30 FPS (30•Full)`** and **`60 FPS (60•F1080)`** at any time directly over fullscreen YouTube (or via the Tray menu / Settings window) with clean queue/temporal transition and zero restart needed.

### New: Pure Neural 4X (`s0.5` Shared Encoder)
- Upgraded `4X` in `≤30 FPS (30•Full)` from vector-hybrid warping to **100% pure neural TensorRT `s0.5` synthesis** (`0.25 / 0.50 / 0.75`) via a dedicated fused **Shared-Encoder** engine (`rife426_4x_s05_fp16.onnx`).
- Runs RIFE's `Head` encoder **once** across `img0`/`img1` and synthesizes all 3 intermediate phases cleanly with identical visual quality to `2X` / `3X` — completely eliminating vector-hybrid trailing and `s0.25` background shimmer (`+15–17%` faster at 1440p/21:9 than 3 separate passes, bringing `2560×1440 @ 24/25 FPS` pure neural `4X` into real-time at `~37.0 ms/cycle`).
- Added shared `kUSER_MANAGED` TensorRT activation scratch (`updateDeviceMemorySizeForShapes`) so switching cached resolutions never duplicates multi-GB activation buffers (peak 4K multi-engine VRAM stays cleanly at `~6.6 GB / 12 GB`).

### Fixed: Multi-Engine CUDA Resource Conflict (`rc = -4`)
- Fixed silent failures when keeping multiple TensorRT engines loaded simultaneously (`s0.5` / `s1.0` / `4x_s05`): removed eager multi-engine registration on the same D3D11 textures, added clean `ClearTextures()` ownership handoff when switching active engines, and added diagnostic error logging to `%LOCALAPPDATA%\SmoothFlow165\last_error.log`.

### Fixed: Micro-Stutters & Ring Buffer Synchronization
- Isolated all CUDA interop strictly to private non-shared D3D11 textures, transferring completed frames into expanded shared GPU ring buffers (`8` source frame slots / `6` sub-frame bundle slots) guarded by `prevRenderRetiredPacket` so `FlowDevice` can never overwrite an active or recently retired frame held by `RenderDevice`.

### UI & HUD Improvements
- Added clear **`30•Full`** and **`60•F1080`** profile badges inside the fixed `472 px` non-flickering HUD with instant updates on `Alt+F`.
- Updated `4X (Pure Neural AI s0.5 • High GPU)` and `RIFE v4.26 • Auto (s0.5/s1.0)` descriptions across all three supported UI languages (**`EN / RU / DE`**).

---

## How to Upgrade from v1.0.0

1. Download **`SmoothFlow165_Setup.exe`** below and run it directly over your existing installation (the installer automatically stops any running SmoothFlow process and updates your files cleanly).
2. Existing TensorRT `.engine` caches in `%LOCALAPPDATA%\SmoothFlow165\trt_cache\` are preserved — **the first time you enter fullscreen in `4X` mode**, TensorRT will compile and cache the new `rife426_4x_s05_fp16` engine once (`~1–4 minutes`).

> **Windows SmartScreen:** Because this release is unsigned, click **More info → Run anyway** if Windows Defender SmartScreen prompts.

---

## Checksums (SHA-256)

| File | Size | SHA-256 |
|---|---:|---|
| `SmoothFlow165_Setup.exe` | 1,330.95 MB (1.30 GB) | `61005C086477B4E40B534EDFFCF744D793414FF4FD041F4226AF5E2830F5F7D4` |
| `SmoothFlow165.exe` | 72.63 MB | `36C5F52AB68B38FC00E230A467C660058522ED6627CA23A47C5439DEEDC7284C` |
| `RifeTrtBackend.dll` | 0.30 MB | `3FDB64801F09E11FB574DA759059E8D38CA21E83D4354CBE3E938B5E86D12F43` |
