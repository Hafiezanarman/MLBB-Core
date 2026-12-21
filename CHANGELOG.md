# Changelog

Semua perubahan penting pada module ini didokumentasikan di sini.

Format mengikuti [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
versi mengikuti [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.2] - 2026-12-21

### Added

- Governor Boost: governor CPU/GPU ke `performance` saat game, restore otomatis.
- Refresh Boost: peak refresh rate maksimum saat game.
- Thermal Guard: tahan boost di atas `THERMAL_LIMIT_C` (default 45°C),
  lanjut setelah suhu turun 3°C. Suhu tampil di WebUI.
- Bypass Charging dan DND saat game (opt-in).
- Fitur terinspirasi dari AZenith (Apache-2.0); implementasi shell sendiri.

## [1.0.1] - 2026-12-21

### Added

- System daemon supervisor (`watchdog.sh`): restart daemon otomatis bila mati,
  single-instance, kontrol `watchdog-start` / `watchdog-stop` / `watchdog-status`.
- Auto Kill Background: `am kill-all` saat MLBB pertama kali dibuka
  (`KILL_BG_ON_GAME`, default aktif). Foreground service dan game tidak disentuh.
- Kartu app MLBB di WebUI: status terpasang/berjalan/versi dan tombol buka game.
- Banner AMOLED di WebUI.
- RGB text "MLBB-Core v1.0.1 by CJ7".
- `update.json` untuk update lewat Magisk / KernelSU / APatch.
- `CHANGELOG.md`.

### Changed

- Nama module `MLLBB-Core` → `MLBB-Core` (id, path runtime, WebUI, dokumentasi).
- Versi `v1.0.1` (`versionCode` 10001).

### Fixed

- Zygisk module gagal dimuat di ZygiskNext: simbol C++ `__cxa_guard_acquire` /
  `__cxa_guard_release` tidak ter-resolve. Build sekarang memakai
  `-fno-threadsafe-statics` dan `-Wl,--no-undefined`.
- `sleep` daemon/watchdog dipindah ke background + `wait`, sehingga stop
  langsung bereaksi dan tidak menunggu interval.
- Installer tidak lagi menunggu `sys.boot_completed` tanpa batas.

## [1.0.0] - 2026-12-21

### Added

- Rilis awal.
- Daemon real-time dengan target tunggal `com.mobile.legends`: boost hanya saat
  MLBB foreground, restore otomatis saat game keluar.
- Touch boost, network boost (TCP tuning, BBR bila tersedia, Wi-Fi power save
  off), dan UI smooth (prioritas proses + uClamp floor).
- Backup/restore tunable kernel terikat `boot_id`.
- WebUI dark AMOLED liquid glass gaya iOS.
- Zygisk assist dengan companion process root.
- Binary Zygisk untuk `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`.
