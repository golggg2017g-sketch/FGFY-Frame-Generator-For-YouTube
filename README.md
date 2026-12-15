# SmoothFlow 165

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=flat-square&logo=windows)](https://github.com/)
[![GPU](https://img.shields.io/badge/GPU-NVIDIA%20RTX%20Only-76B900?style=flat-square&logo=nvidia)](https://www.nvidia.com/)
[![Engine](https://img.shields.io/badge/Engine-TensorRT%2010.11%20FP16-22C55E?style=flat-square)](https://developer.nvidia.com/tensorrt)
[![Release](https://img.shields.io/badge/Release-v1.1.0-0EA5E9?style=flat-square)](../../releases/tag/v1.1.0)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

**Free, real-time neural frame generation (2X – 5X) for fullscreen YouTube playback in Google Chrome on Windows**, powered by **Practical-RIFE (v4.26 / v4.25)** and **NVIDIA TensorRT 10.11 FP16** with zero-copy GPU textures and private CUDA–D3D11 synchronization.

> Turn choppy 24 / 25 / 30 / 60 FPS videos into fluid 72 / 90 / 120 / 165 FPS motion on high-refresh monitors — now with a dedicated **`60 FPS Fast Mode` (`Alt+F`)** for native 1440p/4K 60 FPS playback and a **Pure Neural `Shared-Encoder 4X`** model.

---

## Interpolation Modes

SmoothFlow 165 separates **Max-Quality ≤30 FPS playback (`30•Full`)** from **High-Speed 60 FPS playback (`60•F1080`)**, switchable on the fly via **`Alt + F`**, the tray menu, or Settings:

| Mode | Video Profile | Architecture | How It Works |
|---|---|---|---|
| **2X & 3X** | `≤30 FPS (30•Full)` | Pure Neural RIFE 4.26 (`s0.5` / `s1.0`) | Synthesizes every intermediate frame (`0.50` for 2X; `0.333` & `0.667` for 3X) purely in TensorRT FP16 with zero CPU-GPU roundtrips. |
| **4X** | `≤30 FPS (30•Full)` | Pure Neural RIFE 4.26 (`s0.5` Shared Encoder) | Uses a dedicated fused engine (`rife426_4x_s05_fp16.onnx`) that runs `encode()` once and synthesizes `0.25 / 0.50 / 0.75` purely in TensorRT — zero vector-hybrid trails *(High GPU load at >1080p)*. |
| **5X** | `≤30 FPS (30•Full)` | Hybrid TensorRT + HLSL | Computes a neural `0.50` anchor + flow/occlusion maps once, then synthesizes `0.20 / 0.40 / 0.60 / 0.80` via Joint Bilateral Upsampling & Occlusion-Aware HLSL Warping. |
| **60 FPS Mode** | `60 FPS (60•F1080)` | Fast Flow (~1080p TRT) + Direct Full-Res Warp | Estimates neural optical flow & occlusions internally at ~1080p (`~8–10 ms` TRT cycle), then warps **untouched native 1440p / 4K `F0`/`F1` frames** directly in HLSL with full static text protection — delivers locked **`60 → 120 FPS`** with `Auto-Cap`. |

---

## Key Features

- **Dedicated `60•F1080` Mode & Instant `Alt+F` Toggle:** Switch instantaneously between `30•Full` (pure neural quality for 24/25/30 FPS films & shows) and `60•F1080` (full-sharpness 1440p/4K `60 → 120 FPS` gaming/tech streams) right over fullscreen YouTube.
- **Pure Neural Shared-Encoder 4X:** Replaces hybrid vector artifacts with genuine neural `s0.5` synthesis (`0.25 / 0.50 / 0.75`) using a single shared encoder pass and `kUSER_MANAGED` TensorRT scratch reuse to keep multi-resolution VRAM usage controlled.
- **Adaptive FlowScale (`Auto s0.5 / s1.0`):** Uses full-resolution `s1.0` neural flow on lighter `<1080p` ≤30 FPS streams and `s0.5` on heavier resolutions/loads (`RIFE v4.25 • s0.5` option included for lighter RTX GPUs).
- **Anti-Judder Display `Auto-Cap`:** Measures true video cadence (`23.976 / 24 / 25 / 29.97 / 30 / 48 / 50 / 59.94 / 60 FPS`) and caps the multiplier cleanly inside your monitor's refresh rate (e.g., `3X → 2X (Cap)` for 60 FPS on 165 Hz).
- **Static Text & UI Protection:** A 3×3 temporal stability & edge-contrast mask (`F0`/`F1`) keeps YouTube seek bars, subtitles, watermarks, and text sharp without AI warping shimmer or sharpening ringing.
- **Smart Flash & Scene-Cut Bypass:** Passes through sharp inter-frame brightness spikes and hard cuts cleanly without breaking steadily bright scenes (sky, snow, white interiors).
- **Auto-Crop Black Bars (21:9 & Letterbox ROI):** Skips black bars automatically with hysteresis, reducing TensorRT compute and power draw on ultrawide/widescreen movies.
- **Rock-Solid Sync & Zero CUDA Conflicts:** Isolated private CUDA textures feed an 8-frame / 6-bundle GPU ring with retired-packet protection and clean `ClearTextures` handoff when switching engines live.
- **Multi-Language UI (`EN / RU / DE`) & Fixed `Alt+K` HUD:** Live language switching across Settings, Tray, and the fixed `472 px` non-flickering HUD showing `30•Full` / `60•F1080`, FPS, GPU badge, TRT time, scale, and ROI.

---

## Download & Install

1. Download **`SmoothFlow165_Setup.exe`** from the [**Latest Release**](../../releases/latest).
2. Run the installer (installing over `v1.0.0` works cleanly and preserves your existing TensorRT cache).
3. Launch **SmoothFlow 165** from the Desktop or Start Menu shortcut — the icon appears in your system tray.
4. Configure your multiplier (`2X`–`5X`), video profile (`≤30 FPS` or `60 FPS`), and UI language (`EN / RU / DE`).
5. Open YouTube in **Google Chrome** and enter **Fullscreen (`F`)**.

### Important Notes Before Running

- **Why is the installer ~1.30 GB (~2.99 GB installed)?**
  SmoothFlow 165 is **100% self-contained**. Official **NVIDIA TensorRT 10.11**, **CUDA 12**, **cuBLAS / cuBLASLt**, **VC++ 2022 Runtime** DLLs, and all four RIFE ONNX models (`v4.25 s0.5`, `v4.26 s0.5`, `v4.26 s1.0`, `v4.26 4X s0.5`) are bundled inside — zero external CUDA/TensorRT/Python installs needed.
- **First Launch Compilation (~1–4 Minutes, One-Time Only):**
  On your first fullscreen session (and the first time switching to Pure `4X`), NVIDIA TensorRT compiles an optimized FP16 `.engine` plan for your exact GPU in `%LOCALAPPDATA%\SmoothFlow165\trt_cache\`. Future launches load from cache in `< 1 second`.
- **Windows SmartScreen & Checksums (`v1.1.0`):**
  Because the installer is not signed with a paid EV certificate, click **More info → Run anyway** if SmartScreen prompts. Since `SmoothFlow165_Setup.exe` exceeds VirusTotal's 650 MB upload limit, verify its exact SHA-256 hash below or inspect the extracted binaries directly after installation (all remaining ~2.9 GB consists of signed NVIDIA & Microsoft runtime DLLs and ONNX weights):

  | File | Size | SHA-256 |
  |---|---:|---|
  | `SmoothFlow165_Setup.exe` | 1,330.95 MB (1.30 GB) | `61005C086477B4E40B534EDFFCF744D793414FF4FD041F4226AF5E2830F5F7D4` |
  | `SmoothFlow165.exe` | 72.63 MB | `36C5F52AB68B38FC00E230A467C660058522ED6627CA23A47C5439DEEDC7284C` |
  | `RifeTrtBackend.dll` | 0.30 MB | `3FDB64801F09E11FB574DA759059E8D38CA21E83D4354CBE3E938B5E86D12F43` |

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit / x64)
- **GPU:** **NVIDIA GeForce RTX 20 / 30 / 40 / 50 series** *(GTX 10-series, AMD Radeon, and Intel Arc/iGPU are not supported due to TensorRT FP16 Tensor Core acceleration)*
- **Driver:** Recent NVIDIA Game Ready / Studio Driver compatible with CUDA 12.x (525+ recommended)
- **Browser:** Google Chrome with Hardware Acceleration enabled
- **Storage:** ~3.2 GB free disk space (plus ~200 MB in `%LOCALAPPDATA%\SmoothFlow165` for TensorRT cache & `last_error.log`)

> **Hardware Benchmark Note (`v1.1.0`):** Primarily tested and tuned on an **NVIDIA GeForce RTX 3080 Ti** across 1080p, 2560×1440, 3440×1440 (21:9), and 4K. In `60•F1080` mode, 1440p & 4K run at ~10.5–12.0 ms/cycle (solid `60 → 120 FPS`). In `30•Full` Pure `4X (s0.5)`, `1080p` (`~21.9 ms`) and `2560×1440 @ 24/25 FPS` (`~37.0 ms`) run real-time; `3440×1440` (`~50.8 ms`) and `4K` (`~84.3 ms`) are recommended to stay on `2X`/`3X`.

---

## Hotkeys & Usage

| Action | Control | Notes |
|---|---|---|
| Toggle `≤30 / 60 FPS` Profile | **`Alt + F`** | Global hotkey; switches `30•Full` ↔ `60•F1080` live on fullscreen YouTube and updates the HUD badge immediately |
| Toggle FPS HUD Overlay | **`Alt + K`** | Global hotkey; shows Source → Output FPS, profile (`30•Full` / `60•F1080`), GPU tag, TRT ms, Scale & ROI |
| Activate Interpolation | **`F`** in YouTube (Fullscreen) | Activates automatically only when Google Chrome is playing YouTube in fullscreen |
| Open Settings Window | **Left-click tray icon** | Choose Language (`RU / EN / DE`), Video Profile, Multiplier (`2X`–`5X`), Auto-Cap, Auto-Crop ROI, Model (`v4.26 Auto` / `v4.25 s0.5`), Capture (`Auto` / `WGC` / `DXGI`), Sharpness (`0–60%`), NVOFA Fallback, Autostart |
| Tray Quick Menu | **Right-click tray icon** | Toggle Frame Gen, Video Profile (`Alt+F`), Multiplier, Auto-Cap, Auto-Crop, HUD (`Alt+K`), or Exit |

---

## Credits & License

- **[Practical-RIFE](https://github.com/hzwer/Practical-RIFE)** (MIT License) — IFNet neural frame interpolation models (v4.26 / v4.25)
- **NVIDIA TensorRT 10.11 & CUDA 12** — FP16 inference and CUDA–D3D11 interop
- **[Vortice.Windows](https://github.com/amerkoleci/Vortice.Windows)** (MIT License) — Direct3D 11 / DXGI bindings for .NET
- **[Inno Setup](https://jrsoftware.org/isinfo.php)** — Windows installer engine

Licensed under the [MIT License](LICENSE).
