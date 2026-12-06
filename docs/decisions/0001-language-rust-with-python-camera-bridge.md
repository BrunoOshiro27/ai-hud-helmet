# ADR 0001: Rust core with a thin Python camera bridge

- **Status:** Accepted
- **Date:** 2026-12-06

## Context

The helmet runs on a Raspberry Pi Zero 2 W (Linux, 64-bit ARM) with the Raspberry Pi AI Camera (Sony IMX500), which runs object detection on the camera itself.

- Rust builds and runs well on the Pi Zero 2 W, and the repository already has a Cargo workspace (`Cargo.toml`, `ai-hud-helmet/`).
- The AI Camera is officially supported only through Python (Picamera2) and C++ (libcamera). Reading the on-sensor inference results (the IMX500 output tensors) is documented for those stacks.
- Rust bindings exist (`libcamera-rs`), but they are still immature, and getting the IMX500 detection metadata through them is not straightforward.

## Decision

- **Rust is the core language.** It owns the HUD rendering, the AR labels drawn over detected objects, voice, the sensor plugin system and the overall application logic.
- **Python is a thin camera bridge only.** A small Picamera2 process reads frames and detections from the AI Camera and sends them to the Rust core over a simple local IPC channel (for example a Unix socket or stdin/stdout with a small, versioned message format).

## Consequences

- Most of the code, and the most interesting parts, are in Rust, while the camera uses the officially supported and documented path.
- Two runtimes run on the device. The bridge must stay small, with no application logic, and the message format between the two must be kept stable and documented.
- The bridge is a clear boundary: the Rust core can be tested with recorded or fake detections, without the camera.

## Future option

Replace the Python bridge with `libcamera-rs` once it is mature enough to read the IMX500 detections, making the project 100% Rust. Because the bridge only talks through the IPC message format, this swap should not require changes to the Rust core.
