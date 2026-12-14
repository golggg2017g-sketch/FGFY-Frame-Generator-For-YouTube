# SmoothFlow 165

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=flat-square&logo=windows)](https://github.com/)
[![GPU](https://img.shields.io/badge/GPU-NVIDIA%20RTX%20Only-76B900?style=flat-square&logo=nvidia)](https://www.nvidia.com/)
[![Engine](https://img.shields.io/badge/Engine-TensorRT%2010.11%20FP16-22C55E?style=flat-square)](https://developer.nvidia.com/tensorrt)
[![Release](https://img.shields.io/badge/Release-v1.0.0-0EA5E9?style=flat-square)](../../releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

**Free, real-time neural frame generation (2X – 5X) for fullscreen YouTube playback in Google Chrome on Windows**, powered by **Practical-RIFE (v4.26 / v4.25)** and **NVIDIA TensorRT 10.11 FP16** with zero-copy **CUDA–D3D11 Interop**.

> Turn choppy 24 / 25 / 30 / 60 FPS videos into fluid 72 / 90 / 120 / 165 FPS motion on your high-refresh monitor — with smart flash handling, static UI protection, and zero system-wide SDK setup.

---

## Key Features

- **2X & 3X Pure Neural AI Interpolation (TensorRT FP16):**
  Generates crisp intermediate frames (`0.50` for 2X; `0.333` & `0.667` for 3X) directly on TensorRT CUDA–D3D11 textures with zero CPU-GPU roundtrips.
- **4X & 5X Hybrid Pipeline (RIFE MidFrame + Custom HLSL):**
  Runs RIFE once per source frame to compute a crystal-clear `0.50` anchor frame, neural bi-directional flows (`Flow_t0`, `Flow_t1`), and a learned occlusion mask (`OccMask`), then synthesizes outer phases (`0.25 / 0.75` or `0.20 / 0.40 / 0.60 / 0.80`) on D3D11 using **Joint Bilateral Upsampling** and **Occlusion-Aware Unilateral Warping**.
- **Adaptive FlowScale (`Auto s0.5 / s1.0`):**
  Automatically picks full-resolution neural flow (`s1.0`) for crisp 1080p 24–30 FPS playback and dynamically switches to fast `s0.5` for 60 FPS videos, `1440p` / `21:9` / `4K`, or heavy scenes. Includes **`RIFE v4.25 • Scale 0.5`** for lighter GPUs.
- **Anti-Judder Display Auto-Cap:**
  Detects true source video cadence (`23.976 / 24 / 25 / 29.97 / 30 / 48 / 50 / 59.94 / 60 FPS`) and automatically caps the active multiplier to fit your monitor refresh rate cleanly (e.g., showing `3X → 2X (Cap)` on 60 FPS video for a 165 Hz monitor).
- **Static Text & UI Protection:**
  Computes a 3×3 temporal stability & edge-contrast mask (`F0`/`F1`) in HLSL to keep player bars, subtitles, watermarks, and HUD text razor sharp without AI warping artifacts or sharpening ringing.
- **Smart Flash & Scene-Cut Bypass:**
  Detects sharp inter-frame brightness jumps and scene cuts to cleanly passthrough real frames without corrupting optical flow, while letting steadily bright scenes (snow, bright sky, white interiors) interpolate smoothly.
- **Auto-Crop Black Bars (Ultrawide 21:9 & Letterbox ROI):**
  Automatically detects active video bounds with hysteresis to skip black bars, cutting TensorRT frame time and GPU power draw by ~25–30%.
- **Multi-Language UI & Live `Alt+K` HUD:**
  Switch between **English**, **Русский**, and **Deutsch** in real time — updates the settings window, tray menu, and the floating `Alt+K` FPS badge (`Source → Output FPS`, active GPU model via DXGI, TensorRT ms, scale, and ROI).

---

## Download & Install

1. Download **`SmoothFlow165_Setup.exe`** from the [**Latest Release**](../../releases/latest).
2. Run the installer, choose **English** or **Русский**, and select per-machine (`Program Files`) or per-user installation.
3. Launch **SmoothFlow 165** from the Desktop/Start Menu shortcut — an icon will appear in your system tray.
4. Click the tray icon to adjust your multiplier (`2X`–`5X`), language, and model profile (`RIFE v4.26 • Auto` recommended).
5. Open any YouTube video in **Google Chrome** and press **`F`** (or click Fullscreen).

### Important Notes Before Running

- **Why is the installer ~1.30 GB (~3.0 GB installed)?**
  SmoothFlow 165 is completely **self-contained**. All official **NVIDIA TensorRT 10.11**, **CUDA 12**, **cuBLAS / cuBLASLt**, **VC++ 2022 Runtime** DLLs, and RIFE ONNX weights are bundled inside the installer — you do **not** need to install CUDA Toolkit, TensorRT, or Python separately.
- **First Launch Takes ~1–4 Minutes (One-Time Only):**
  The very first time you enter fullscreen on a YouTube video, NVIDIA TensorRT compiles an optimized FP16 `.engine` execution plan tailored to your exact GPU architecture (`Dynamic Shapes` from `640×360` up to `3840×2160`) and saves it to `%LOCALAPPDATA%\SmoothFlow165\trt_cache\`.
  **Wait patiently during this first fullscreen session** (progress is shown in the HUD/settings). Once cached, every future launch loads in `< 1 second`.
- **Windows SmartScreen & Checksums:**
  Because this release is not signed with a paid EV code-signing certificate, Windows Defender SmartScreen may show *"Windows protected your PC"* -> click **More info** -> **Run anyway**.
  VirusTotal has a **650 MB file upload limit**, so the full ~1.30 GB installer exceeds VT's limit; instead, you can verify the exact SHA-256 hashes and scan the extracted application binaries directly (the remaining ~2.9 GB consists of official NVIDIA TensorRT/CUDA libraries):

  | File | Size | SHA-256 | VirusTotal |
  |---|---:|---|---|
  | `SmoothFlow165_Setup.exe` | 1,330.90 MB (1.30 GB) | `58171A4D2E2DC9751E0C124136460B32B8A64ECEE0AD1A009336A57AB3D20322` | Exceeds 650 MB VT limit |
  | `SmoothFlow165.exe` | 72.62 MB | `75BECFF4463C967B4397ED8C92703DC31B40746C8474AE6871C12175413BA16B` | `[INSERT_VIRUSTOTAL_LINK_EXE]` |
  | `RifeTrtBackend.dll` | 0.20 MB | `9286F79BEAAC6B58D0CF6DB304D7BDBD90EB8DB075DBC38101CD6C9B307C5FCE` | `[INSERT_VIRUSTOTAL_LINK_DLL]` |

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit / x64)
- **GPU:** **NVIDIA GeForce RTX 20 / 30 / 40 / 50 series** *(GTX 10-series, AMD Radeon, and Intel Arc/iGPU are not supported due to TensorRT FP16 Tensor Core acceleration)*
- **Driver:** Recent NVIDIA Game Ready / Studio Driver supporting CUDA 12.x (525+ recommended)
- **Browser:** Google Chrome with Hardware Acceleration enabled
- **Storage:** ~3.2 GB free disk space (plus ~200 MB in `%LOCALAPPDATA%\SmoothFlow165` for TensorRT cache)

> **Beta v1.0.0 Testing Note:** Release `v1.0.0` was primarily developed and benchmarked on an **NVIDIA GeForce RTX 3080 Ti** (at 1080p, 2560×1440, 3440×1440 Ultrawide, and 4K). Your active GPU model badge in the `Alt+K` HUD (e.g., `4090 RIFE`, `3080 Ti RIFE`, `4070 S RIFE`) is auto-detected dynamically from your DirectX adapter.

---

## Hotkeys & Usage

| Action | Control | Notes |
|---|---|---|
| Toggle FPS HUD Overlay | **`Alt + K`** | Global hotkey; shows Source → Output FPS, GPU tag, TRT ms, Scale & ROI |
| Activate Interpolation | **`F`** in YouTube (Fullscreen) | Overlay triggers only on true fullscreen YouTube in Google Chrome |
| Open Settings Window | **Left-click tray icon** | Switch Language (`RU / EN / DE`), Multiplier (`2X`–`5X`), Auto-Cap, Auto-Crop ROI, Model (`v4.26 Auto` / `v4.25 s0.5`), Capture (`Auto` / `WGC` / `DXGI`), Sharpness (`0–60%`) |
| Tray Quick Menu | **Right-click tray icon** | Toggle Frame Gen, Multiplier, Auto-Cap, Auto-Crop, HUD, or Exit |

---

## Credits & License

- **[Practical-RIFE](https://github.com/hzwer/Practical-RIFE)** (MIT License) — IFNet neural frame interpolation models (v4.26 / v4.25)
- **NVIDIA TensorRT 10.11 & CUDA 12** — FP16 inference and CUDA–D3D11 zero-copy interop
- **[Vortice.Windows](https://github.com/amerkoleci/Vortice.Windows)** (MIT License) — Direct3D 11 / DXGI bindings for .NET
- **[Inno Setup](https://jrsoftware.org/isinfo.php)** — Windows installer engine

Licensed under the [MIT License](LICENSE).
