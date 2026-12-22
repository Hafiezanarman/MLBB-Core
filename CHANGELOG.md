# Changelog

## [1.0.6] - 2026-12-22

### Added

- FPSGO Toggle: aktif/nonaktif FPSGO MediaTek saat game lewat WebUI atau CLI
  (`FPSGO_ENABLE`). Node dideteksi otomatis, nilai asli dipulihkan saat keluar.
- Baris FPSGO di bagian Extra boost dan indikator `F` pada status ringkas.
- Linux controller `tools/mlbbctl`: kontrol semua setting lewat ADB, termasuk
  status, set/toggle key, daemon, watchdog, log, launch, dan shell root.
- Game Preload (opt-in): companion Zygisk me-resolve `PRELOAD_LIBS` ke direktori
  native library MLBB, lalu `postAppSpecialize` melakukan `dlopen(RTLD_LAZY)`.
  Toggle `GAME_PRELOAD` tersedia di WebUI, CLI, dan Linux controller.

### Fixed

- WebUI tidak bisa mengaktifkan `GAME_PRELOAD` dan `FPSGO_ENABLE` karena key
  tidak ada di whitelist. `PRELOAD_LIBS` juga ditolak oleh validasi nilai.
