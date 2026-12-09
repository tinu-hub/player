# Rust 4K Video Player Implementation Plan

Build a native, GPU-first Rust desktop video player (working directory: `z:\app\lumina-player\`) engineered to outperform VLC on 4K playback smoothness, seek responsiveness, color accuracy, and interactive zoom/pan inspection.

## Target Hardware & Environment Findings

Inspection of the current Windows 10 (`10.0.19045.0`) environment (`z:\app`) found:
- **CPU & RAM**: `Intel(R) Core(TM) i3-4005U CPU @ 1.70GHz` (2 cores / 4 threads) and `7.9 GB` RAM.
- **GPUs (Hybrid Switchable Graphics)**: `Intel(R) HD Graphics Family` (1 GB) and `AMD Radeon HD 8500M` (2 GB).
  - **Hardware Reality**: Because the CPU is a 2-core/4-thread 1.70 GHz chip, **hardware D3D11VA decode + GPU shaders are critical** for 4K H.264. Note that Haswell iGPU + GCN 1.0 dGPU lack fixed-function 4K HEVC 10-bit / VP9 / AV1 hardware decoders, so those codecs will fall back to CPU (where 4K24/30 may still bottleneck at high bitrates, though offloading YUV→RGB and zoom to the GPU frees every CPU thread for decoding).
  - **Hybrid-GPU Adapter Rule**: D3D11VA video decode and desktop presentation are typically hosted on the Intel iGPU; selecting the matching DXGI adapter for both `D3D11VA` and the `IDXGISwapChain1` prevents expensive cross-GPU PCIe copies.
- **Missing Toolchain**: `rustc`, `cargo`, `cl.exe` (MSVC), and `ffmpeg` are not currently installed (`winget` is available). Phase 0 covers installing the Rust + C/FFmpeg build prerequisites.
- **Workspace Layout**: `z:\app` contains existing unrelated files, so the new project will be isolated in `z:\app\lumina-player\`.

---

## Core Architecture (Why It Beats VLC on 4K + Zoom)

VLC's desktop pipeline frequently incurs extra memory copies between decoder and video output modules, stutters during rapid 4K H.265/AV1 seeking, washes out 10-bit HDR content on some backends, and hides zoom behind a clunky software magnify filter.

Our architecture keeps decoded 4K frames **entirely in GPU VRAM** from decode to display:

```mermaid
flowchart LR
    File["4K Media File (MKV/MP4/WebM)"] --> Demux["Demuxer Thread (FFmpeg libavformat)"]
    Demux -->|"Bounded Packet Queue (64 MB)"| VDec["Video Decoder (D3D11VA -> ID3D11Texture2D)"]
    Demux -->|"Audio Packet Queue"| ADec["Audio Decoder + Resampler (libavcodec/swresample)"]
    VDec -->|"VRAM Surface Ring Buffer (4-8 frames)"| Render["D3D11 Render Thread (60+ FPS VSync)"]
    ADec -->|"Lock-Free Ring Buffer"| AudioOut["Audio Output (cpal / WASAPI)"]
    AudioOut -->|"Atomic Master Clock (PTS)"| Render
    Render -->|"HLSL Shader: NV12/P010 -> RGB + Bicubic Zoom + Tone Map"| Swapchain["DXGI Flip-Model Swapchain"]
    UI["egui Overlay (OSD, Seekbar, Zoom Minimap, Stats)"] --> Swapchain
```

### Key Design Decisions
1. **Zero-Copy Windows Rendering (`D3D11VA` + `windows-rs` + `egui-directx11`)**:
   - **Decode**: `ffmpeg-next` (or `rsmpeg`) configured with `AV_HWDEVICE_TYPE_D3D11VA` outputs NV12 (8-bit) or P010 (10-bit) frames directly as `ID3D11Texture2D` surfaces in GPU memory, with automatic fallback to multi-threaded CPU decoding if a codec isn't supported by hardware.
   - **Render**: Native Direct3D 11 binds the decoded `ID3D11Texture2D` Y and UV planes directly as `ShaderResourceView`s (`R8_UNORM` / `R8G8_UNORM`, or `R16_UNORM` / `R16G16_UNORM` for 10-bit) into a custom HLSL pixel shader—**zero CPU pixel copies**.
   - **Backend Abstraction**: Wrap the renderer behind a clean `VideoRenderer` trait so a `wgpu` backend can be added later for Linux/macOS without rewriting playback or UI logic.
2. **Audio-Master A/V Sync & Frame Pacing**:
   - Audio playback (`cpal` / WASAPI shared-mode) maintains an atomic sample-accurate master clock.
   - The VSync render loop selects the video frame matching the master clock with sub-frame jitter tolerance, dropping late frames cleanly without blocking audio and smoothly repeating frames on 24/30fps → 60Hz pulldown.
3. **Instant, Lag-Free Seeking**:
   - Debounced async seek requests flush queues immediately, seek to the nearest preceding keyframe (`AVSEEK_FLAG_BACKWARD`) for instant visual feedback, then fast-forward decode silently to the exact target timestamp.
4. **First-Class Interactive Zoom & Pan**:
   - **Cursor-Anchored Smooth Zoom (`1.0x` – `16.0x`)**: Mouse wheel zooms exponentially toward the exact pixel under the cursor with smooth interpolation.
   - **Click-and-Drag Panning**: Left-click drag (when zoomed in) pans within clamped frame boundaries; double-click or `R` smoothly resets to `1.0x Fit`.
   - **GPU Upscaling Shader**: Automatic switch from bilinear (at `<= 1.0x`) to **Catmull-Rom Bicubic** (at `> 1.0x`) in HLSL so zoomed 4K details stay sharp at full monitor refresh rate.
   - **Corner Minimap Overlay**: Appears automatically when zoom `> 1.05x`, showing the full video thumbnail and draggable viewport box.
5. **Color & HDR Accuracy**:
   - Read `AVColorSpace` / `AVColorTransfer` / `AVColorRange` per frame and pass uniform constants to the HLSL shader for accurate BT.601 / BT.709 / BT.2020 YUV→RGB conversion and basic PQ/HLG → SDR tone mapping.

---

## Proposed Project Structure (`z:\app\lumina-player\`)

```text
z:\app\lumina-player\
├── Cargo.toml
├── build.rs                      # Links FFmpeg / compiles HLSL shaders if needed
├── shaders/
│   └── video_quad.hlsl           # NV12/P010 YUV->RGB, HDR tonemap, Bicubic zoom/pan
└── src/
    ├── main.rs                   # Entry point, CLI file arg, winit event loop
    ├── app.rs                    # Window state, input handling, zoom/pan math, shortcuts
    ├── media/
    │   ├── mod.rs
    │   ├── clock.rs              # Atomic audio-master clock & A/V sync math
    │   ├── demuxer.rs            # Bounded packet reader & seek controller
    │   ├── video_decoder.rs      # FFmpeg D3D11VA + CPU fallback decoder thread
    │   └── audio.rs              # FFmpeg audio decode + swr + cpal output stream
    ├── render/
    │   ├── mod.rs                # VideoRenderer trait & viewport/zoom uniform types
    │   └── d3d11.rs              # D3D11 device, DXGI Flip-Discard swapchain, HLSL pipeline
    └── ui/
        ├── mod.rs
        ├── osd.rs                # Auto-hiding egui controls, timeline scrub, track menus
        ├── minimap.rs            # Zoom viewport minimap & quick zoom pills (1x/2x/4x)
        └── stats.rs              # Performance HUD (FPS, decode backend, drops, bitrate)
```

---

## Phased Implementation Roadmap

### Phase 0: Toolchain & Dependencies Setup
1. Install Rust via `winget install Rustlang.Rustup` and ensure the `stable-x86_64-pc-windows-msvc` toolchain is active.
2. Install Visual Studio Build Tools (C++ desktop workload / Windows SDK) for MSVC linking and `d3d11`/`dxgi` headers.
3. Install FFmpeg shared development binaries (e.g., `BtbN/FFmpeg-Builds` `win64-gpl-shared` or via `vcpkg install ffmpeg[core,avcodec,avformat,swresample,swscale]:x64-windows`) and configure `FFMPEG_DIR`.
4. Scaffold `z:\app\lumina-player\Cargo.toml` with core crates: `winit`, `egui`, `egui-winit`, `egui-directx11`, `windows` (Win32 Direct3D11 / DXGI / Direct3D11Video), `ffmpeg-next`, `cpal`, `crossbeam-channel`, `parking_lot`, `tracing`.

### Phase 1: Core Playback Engine & Zero-Copy D3D11 Renderer
1. Create the D3D11 device with `D3D11_CREATE_DEVICE_VIDEO_SUPPORT` and multithread protection (`ID3D11Multithread::SetMultithreadProtected(true)`) so FFmpeg's `D3D11VA` context and the render thread can safely share GPU surfaces.
2. Implement `demuxer.rs`, `video_decoder.rs` (sharing the D3D11 device via `AVD3D11VADeviceContext`), and `audio.rs` (`cpal`).
3. Implement `clock.rs` with lock-free atomic PTS tracking and frame pacing in the render loop.
4. Implement `shaders/video_quad.hlsl` to sample `NV12` / `P010` SRVs directly on the GPU, perform BT.709/BT.2020 color conversion, and present via a `DXGI_SWAP_EFFECT_FLIP_DISCARD` swapchain.

### Phase 2: Interactive Smooth Zoom, Pan & Bicubic Upscaling
1. Add cursor-anchored zoom state (`zoom`, `pan_x`, `pan_y`, `target_zoom`, `target_pan`) in `app.rs` with frame-rate-independent exponential smoothing and aspect-ratio-correct UV transform math.
2. Add Catmull-Rom 16-tap (or fast 4-bilinear-tap) bicubic sampling path in `video_quad.hlsl` activated automatically when `zoom > 1.0`.
3. Add zoom UX: scroll-wheel zoom at cursor, left-drag pan, double-click / `R` reset, `Ctrl+1/2/4` presets, and the `ui/minimap.rs` corner viewport indicator.

### Phase 3: "Better Than VLC" OSD, Subtitles, Stats HUD & Polish
1. Build auto-hiding `egui` OSD (`ui/osd.rs`): smooth timeline scrubber with hover timestamp preview, volume/mute, playback speed (`0.25x` – `4.0x`), audio/subtitle track selector, and drag-and-drop file loading.
2. Add `ui/stats.rs` (`Tab` / `I` toggle): live decode mode (`D3D11VA` vs `CPU`), render FPS vs video FPS, dropped frame counter, queue fill, codec/resolution/color space, and current zoom percentage.
3. Add SRT/VTT subtitle parsing & crisp vector rendering in `egui` (with optional `libass` integration later for styled MKV/ASS subtitles).
4. Add frame-stepping (`.` / `,`) while zoomed, screenshot capture, and lightweight JSON config persistence (window state, volume, recent files/resume timestamps).

---

## Verification Plan

Once implemented, we will verify performance and correctness on real media:
1. **Build & Unit Tests**:
   - `cargo test` covering A/V clock drift math, cursor-anchored zoom UV transform bounds clamping, and SRT subtitle timestamp parsing.
2. **4K Playback & Hardware Decode Benchmark**:
   - Test with local 4K H.264, 4K HEVC (8-bit & 10-bit), and VP9/AV1 sample clips (including `z:\app\coaching_crorepati_20s.webm` for quick smoke testing plus downloaded/user-provided 4K60 test files).
   - Verify via the built-in Stats HUD (`Tab`) and Windows Task Manager (GPU Video Decode engine usage) that:
     - Hardware decode (`D3D11VA`) is active and CPU usage remains low (`< 15%`).
     - Zero dropped frames during sustained 4K playback and rapid timeline scrubbing.
3. **Interactive Zoom & Pan Verification**:
   - Verify mouse-wheel zoom keeps the pixel under the cursor stationary from `1.0x` to `16.0x`, panning stays clamped to video edges, bicubic shader triggers cleanly above `1.0x` without frame drops, and minimap drag/reset (`R`, double-click) works accurately.
