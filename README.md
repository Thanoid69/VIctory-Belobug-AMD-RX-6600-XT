# VIctory on Mid-Range RDNA 2 (RX 6600 XT / 16 GB RAM)

A fork of [VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD) (originally forked from [Marvisak/VIctory](https://github.com/Marvisak/VIctory)), a compatibility layer that runs an Xbox Series title natively on Windows from files the user supplies.

## The goal

**A playable, stable 30 fps or more without ray tracing on mid-range PCs**: specifically targeting **8 GB VRAM GPUs (AMD Radeon RX 6600 XT / RX 7600, RDNA 2/3)**, **16 GB of system RAM**, and **8-core / 8-thread CPUs (Intel Core i7-9700F)** without out-of-memory crashes or `DXGI_ERROR_DEVICE_REMOVED`.

Upstream (`VIctory-7900XTX`) targets high-end hardware (RX 7900 XTX 24 GB VRAM, 64 GB RAM, i9-12900K) and consumes ~30 GB of private RAM and ~10.5 GB of VRAM. The goal of this fork is to bridge the **UMA (Unified Memory Architecture) → Split-Memory gap** on constrained PCs by:

- **Defaulting to the Series S memory & rendering profile (`--console series-s`)** so the title's own streaming engine stays within an ~8–10 GB footprint.
- **Eliminating redundant host RAM + VRAM duplication** via decommitting immutable uploaded pages, bounded upload ring buffers, and strict DXGI VRAM budget enforcement (`< 7.2 GB`).
- **Enabling the zero-copy renderer porting patches by default** (`VICTORY_PORT_CONSTANTS`, `VICTORY_PORT_DESCRIPTORS`, `VICTORY_PORT_CBV`, `VICTORY_PORT_GUARD`, `VICTORY_PORT_JOURNAL`) so the GPU reads data in place instead of scanning and copying shared memory every frame.
- **Right-sizing worker thread pools** for 8-core / 8-thread CPUs without Hyper-Threading to prevent thread oversubscription and main-thread starvation.
- **Using FSR 3.1 upscaling** on RDNA 2 cards (since FSR 4.1.2 is restricted to newer architectures).

**This repository contains no game files, code or assets.** You need your own copy of the game. It is not affiliated with or endorsed by the game's developer or publisher.

## Target Hardware Baseline

| Component | Upstream Reference (`7900XTX`) | This Fork's Target (`Mid-Range 8GB/16GB`) |
|---|---|---|
| **GPU** | Radeon RX 7900 XTX (24 GB VRAM, RDNA 3) | Radeon RX 6600 XT / RX 7600 (8 GB VRAM, RDNA 2/3) |
| **System RAM** | 64 GB DDR4/DDR5 (~30 GB private working set) | 16 GB DDR4 (~9.5–10.5 GB process budget) |
| **CPU** | Intel Core i9-12900K (16c/24t) | Intel Core i7-9700F (8c/8t, PCIe 3.0) |
| **Console Profile** | Series X / Series S (manual) | **Series S (`--console series-s`) by default** |
| **Upscaler** | FSR 4.1.2 / FSR 3.1 | **FSR 3.1** (1080p output / Quality–Balanced internal) |
| **Ray Tracing** | Optional (off by default) | **Off by default** (raster + ambient settle) |

## Key Changes in This Fork

- **Mid-Range Memory Profile (`profile = "mid_8gb_16gb"` / `VICTORY_MID_PROFILE=1`):**
  - Enforces a host RAM ceiling (~9.5 GB) by decommitting backing host pages once immutable textures/buffers finish uploading to VRAM, with lazy page-fault readback only when needed.
  - Replaces unbounded staging allocations with a fixed-size upload ring buffer (256–512 MB).
  - Tracks live VRAM usage via `IDXGIAdapter3::QueryVideoMemoryInfo` with a ~7.2 GB soft/hard cap to prevent PCIe 3.0 x8 shared-memory thrashing and D3D12 device removal.
- **Zero-Copy Porting Patches Enabled by Default:**
  - `VICTORY_PORT_CONSTANTS=1`, `VICTORY_PORT_DESCRIPTORS=1`, `VICTORY_PORT_CBV=1`, `VICTORY_PORT_GUARD=1`, and `VICTORY_PORT_JOURNAL=1` are active out of the box to cut per-frame CPU overhead and memory copies.
- **8-Core / 8-Thread CPU Scheduler Tuning:**
  - Caps `VICTORY_THIN` translation workers (from 8 down to 2–3) and streaming/decompression threads so the main render/submit thread is never starved on 8-thread CPUs like the i7-9700F.
- **RDNA 2 FSR 3.1 Fallback & Persistent Caches:**
  - Defaults cleanly to AMD FidelityFX FSR 3.1 when FSR 4.1.2 is unavailable on RDNA 2 hardware, and keeps `VICTORY_TEXTURE_STORE=1` available for faster repeat runs.

## How to run it

You need Windows 10/11 x64, a CPU with AVX2, a Direct3D 12 GPU with Shader Model 6.6 and mesh shaders (RDNA 2 / RTX 20+ / Arc), Rust (the toolchain is pinned), the MSVC build tools, a system pagefile enabled on an SSD (recommended 16–24 GB when running with 16 GB physical RAM), and your own dump of the title.

```powershell
git clone [https://github.com/](https://github.com/)<your-username>/VIctory-RX6600XT-16GB
cd VIctory-RX6600XT-16GB
copy victory.example.toml victory.toml      # set your paths and profile = "mid_8gb_16gb"
cargo build --locked --release -p victory
