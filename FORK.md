# This copy

A copy of the Whiplash project's NVIDIA build (`Whiplash-NVIDIA`, branch `dev` as of 2026-11-29), a fork of VIctory, GPL-3.0.
All credit for the runtime goes to its authors (see `README.md`). No game files, builds or NVIDIA runtime files are included.

## Changes on top of the original

- **Water near the camera drew black** (RTX 4070, Series X with ray tracing). `VICTORY_PAIRED_ONLY` in
  `apps/victory/src/play.rs` takes 44 more programs in the paired form, the list that fixed the water in
  ProjectLeonida/mandy: among them the water's tile list `CS_TransmissionVolumetrics_GenerateTiles`
  (`1aa247ed3653b616`, as in ProjectLeonida/mandy#2617) and four compute programs that did not translate on
  32-lane hosts (`d2b169b82f67ec5b`, `7168dd781ca7efb9`, `6b82bc7d22016cb5`, `11276d0c8bbe180a`).
  The far water was fixed by it; whether the near water is fully fixed is not confirmed yet (video memory was
  at 93% in Series X with ray tracing).

## Build

    cargo build --release --locked --bin whiplash-nvidia

AI-assisted (Claude).
