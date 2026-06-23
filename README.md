# Evodicom Offline PACS — Releases

Public distribution point for the Evodicom Offline PACS. Each GitHub Release contains:

- `EvodicomOfflinePacs-Setup-<version>.exe` — full installer
- `manifest.json` + per-component `.zip` packages — consumed by the Desktop auto-updater
  (polls `releases/latest/download/manifest.json`)

Source code lives in a separate private repository. Only built artifacts are published here.