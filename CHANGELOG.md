# Changelog

## 0.1.1 — 2026-12-12

- Fixed test-only clippy findings under newer toolchains. No library API or
  behavior changes.

## 0.1.0 — 2026-12-12

- Extracted the A32 CPU core from `arm-rs-livive-net` as a standalone `no_std`
  crate.
- Preserved the `Bus`/`Host` seams, CPU decode/execute, exceptions, CP15, MMU,
  and trap model.
- Added the upstream unit and MMU integration suites, packaging, CI, and docs.
