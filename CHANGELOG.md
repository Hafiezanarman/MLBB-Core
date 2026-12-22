# Changelog

## [1.0.7] - 2026-12-22

### Added

- FPSGO Toggle: aktif/nonaktif FPSGO MediaTek saat game lewat WebUI atau CLI
  (`FPSGO_ENABLE`). Node dideteksi otomatis, nilai asli dipulihkan saat keluar.
- Baris FPSGO di bagian Extra boost dan indikator `F` pada status ringkas.
- Linux controller `tools/mlbbctl`: kontrol semua setting lewat ADB, termasuk
  status, set/toggle key, daemon, watchdog, log, launch, dan shell root.
- Game Preload (opt-in): companion Zygisk me-resolve `PRELOAD_LIBS` ke direktori
  native library MLBB, lalu `postAppSpecialize` melakukan `dlopen(RTLD_LAZY)`.
  Toggle `GAME_PRELOAD` tersedia di WebUI, CLI, dan Linux controller.
- ANGLE Driver (opt-in): set `angle_gl_driver_selection_pkgs` dan
  `angle_gl_driver_selection_values` untuk MLBB saat game, lalu pulihkan nilai
  lama setelah keluar. Toggle `ANGLE_DRIVER` tersedia di WebUI dan CLI.
- Thermal Profile: preset Cool 40°C, Balanced 45°C, Performance 50°C, atau
  Custom yang memakai `THERMAL_LIMIT_C`. Tersedia di WebUI dan CLI.

### Changed

- WebUI diganti dari glass/iOS ke Bento Graphite: flat graphite surfaces, satu
  aksen, tanpa blur/blob/grain, RGB text dipertahankan, motion lebih pendek,
  serta target sentuh dan focus ring diperbaiki. Zoom browser kembali diizinkan.
- Tab bar masuk alur layout agar tidak menutupi kontrol. Sheet detail sekarang
  mengunci scroll, memindahkan focus, menjebak Tab, dan mengembalikan focus.

### Fixed

- WebUI tidak bisa mengaktifkan `GAME_PRELOAD` dan `FPSGO_ENABLE` karena key
  tidak ada di whitelist. `PRELOAD_LIBS` juga ditolak oleh validasi nilai.
