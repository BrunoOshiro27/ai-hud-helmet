## Summary

Closes #

## Type of change

- [ ] Feature
- [ ] Bug fix
- [ ] Refactor (no behaviour change)
- [ ] Tests only
- [ ] Infrastructure / CI
- [ ] Documentation
- [ ] Research / experiment

## Area

- [ ] CAD / 3D print
- [ ] Hardware / wiring
- [ ] Vision (camera bridge, AI model)
- [ ] HUD / AR
- [ ] Software (Rust core, voice, sensor plugins)

## Changes

-

## How to test

<!-- Exact steps: hardware setup, commands (cargo, python), what to look at. -->

1.

## Results

<!-- Photos of prints, HUD screenshots, measurements (FPS, latency ms, temperature °C, battery time, focus distance, field of view). -->

## Checklist

### General

- [ ] Branch is `feature/<task-name>` and targets `dev`.
- [ ] `cargo fmt`, `cargo clippy` and `cargo test` pass locally and in CI.
- [ ] No passwords, tokens or `.env` files in the diff.
- [ ] Entry added to `docs/journal.md`.
- [ ] README updated if setup or usage changed.

### CAD

- [ ] `.f3d` source and `.step` export committed together.
- [ ] Print-ready `.stl`/`.3mf` in `cad/stl/` with material and print settings in `cad/README.md`.
- [ ] Test-fitted on the printed part, not only in the model.

### Hardware

- [ ] Wiring diagram updated.
- [ ] Nothing near the face gets above a safe temperature after 15 minutes.
- [ ] Wearer's view is not blocked; the visor opens easily.

### Vision / HUD

- [ ] Tested on the real Pi Zero 2 W and AI Camera.
- [ ] Latency and FPS measured and noted in Results.
- [ ] HUD text readable and in focus.

## Notes for the reviewer