# MLBB Core

Magisk / KernelSU / APatch module untuk tuning Mobile Legends: Bang Bang secara real-time. Target tunggal: `com.mobile.legends`.

Author: **CJ7** · Versi: **v1.0.7**

> Module ini bukan cheat. Tidak ada aim assist, map hack, skin unlock, atau modifikasi memori game. Yang diatur hanya frekuensi CPU, buffer jaringan, power save Wi-Fi, dan prioritas proses.

---

## Fitur

- **Target-only**: daemon hanya menerapkan boost saat Mobile Legends berada di foreground. Saat game ditutup atau pindah ke background, semua tunable dipulihkan.
- **Touch Boost**: input boost pada node kernel yang tersedia plus CPU frequency floor.
- **Network Boost**: tuning TCP buffer, congestion control (BBR bila tersedia), TCP fast open, dan mematikan Wi-Fi power save.
- **UI Smooth**: menaikkan prioritas proses game (`renice`, `ionice` bila ada) dan uclamp floor `top-app` bila kernel mendukung.
- **Daemon real-time**: loop ringan dengan interval yang bisa diatur (default 2 detik).
- **System daemon**: supervisor watchdog menjaga daemon tetap hidup dan me-restart otomatis bila mati. Bisa dikontrol dari WebUI atau CLI.
- **Auto Kill Background**: saat game pertama kali dibuka, aplikasi background/cached ditutup dengan `am kill-all` agar RAM lega. Foreground service (musik, navigasi, download) dan MLBB tidak disentuh.
- **Governor Boost**: governor CPU/GPU ke `performance` saat game bila kernel menyediakannya, dipulihkan setelah keluar.
- **Refresh Boost**: `peak_refresh_rate` ke mode tertinggi perangkat saat game.
- **FPSGO Toggle**: mengaktifkan atau menonaktifkan FPSGO MediaTek saat game bila node tersedia; nilai asli dipulihkan setelah keluar.
- **Game Preload** (opt-in): preload runtime library MLBB lewat Zygisk saat proses game disiapkan; daftar library diatur di `PRELOAD_LIBS`.
- **ANGLE Driver** (opt-in): paksa ANGLE untuk MLBB lewat setting developer per-app saat game; nilai lama dipulihkan setelah keluar.
- **Thermal Guard**: memantau thermal zones; boost ditahan di atas ambang thermal dan lanjut setelah suhu turun 3°C.
- **Thermal Profile**: preset Cool 40°C / Balanced 45°C / Performance 50°C, atau Custom memakai `THERMAL_LIMIT_C` (default 45°C).
- **Bypass Charging** (opt-in): menghentikan pengisian saat game lewat node kernel yang tersedia.
- **DND saat Game** (opt-in): mode prioritas selama game; hasil tergantung ROM.
- **WebUI**: Bento Graphite, dark, flat surfaces, satu aksen, dan responsive. Toggle, status, log, kontrol daemon, status app MLBB (terpasang/berjalan/versi), dan tombol buka game.
- **Details MLBB**: sheet berisi versi, SDK, ukuran APK, proses berjalan, UID, data dir, waktu install/update, dan tombol buka game. Kartu target memakai ikon resmi MLBB.
- **Zygisk assist (opsional)**: memberi prioritas proses MLBB pada tahap `preAppSpecialize`. Binary `zygisk.so` sudah disertakan untuk 4 ABI.
- **Aman dibatalkan**: nilai kernel asli dibackup dan dipulihkan. Backup terikat ke `boot_id`, jadi tidak ada restore nilai basi setelah reboot.

---

## Kebutuhan

- Android dengan root: Magisk (Zygisk opsional), KernelSU, atau APatch.
- Arsitektur `arm64-v8a`, `armeabi-v7a`, `x86`, atau `x86_64`.
- Untuk WebUI di KernelSU/APatch: buka dari manager module. Di Magisk, gunakan aplikasi WebUI manager seperti `KsuWebUIStandalone` karena Magisk tidak punya WebUI native.

---

## Instalasi

1. Flash `MLBB-Core-v1.0.7.zip` lewat Magisk / KernelSU / APatch.
2. Reboot.
3. Buka WebUI, aktifkan module yang diinginkan.
4. Buka Mobile Legends. Daemon akan mendeteksi game dan menerapkan boost.

Tidak perlu menambahkan MLBB ke DenyList untuk daemon shell. Zygisk assist justru tidak akan bekerja pada proses yang di-deny.

---

## WebUI

WebUI ada di `webroot/index.html`.

- KernelSU / APatch / KsuWebUIStandalone: bridge `ksu.exec` terdeteksi dan status tampil `Live`.
- Browser biasa: tampil mode `Mock` untuk preview desain. Toggle tetap interaktif lewat `localStorage`, tanpa menyentuh perangkat.

Tab:

- **Home**: target app MLBB, power daemon, toggle boost, intensitas.
- **Boost**: telemetry daemon, uptime, poll interval, action apply / restore / restart / stop.
- **Log**: isi `daemon.log`, tombol salin dan refresh, toggle logging.
- **About**: versi, author, target, status bridge dan Zygisk, catatan keamanan.

---

## Konfigurasi

File: `/data/adb/MLBB-Core/config.conf` (root, mode `0600`).

| Key | Nilai | Default | Keterangan |
|---|---|---|---|
| `TOUCH_BOOST` | `0` / `1` | `1` | Input boost + CPU floor |
| `NET_BOOST` | `0` / `1` | `1` | TCP tuning + Wi-Fi power save off |
| `UI_SMOOTH` | `0` / `1` | `1` | Prioritas proses game |
| `ZYGISK_ASSIST` | `0` / `1` | `1` | Prioritas via Zygisk |
| `GAME_PRELOAD` | `0` / `1` | `0` | Preload runtime library via Zygisk (opt-in) |
| `PRELOAD_LIBS` | daftar | `libc++_shared.so` | Library dipisah koma; nama dicari di lib dir MLBB, atau path absolut |
| `ANGLE_DRIVER` | `0` / `1` | `0` | Paksa ANGLE untuk MLBB saat game (opt-in, tergantung ROM) |
| `DAEMON_ENABLED` | `0` / `1` | `1` | Daemon memantau dan menerapkan boost |
| `WATCHDOG_ENABLED` | `0` / `1` | `1` | Supervisor restart daemon otomatis |
| `WATCHDOG_INTERVAL` | `10`–`300` | `30` | Interval cek watchdog (detik) |
| `KILL_BG_ON_GAME` | `0` / `1` | `1` | Tutup app background saat game dibuka |
| `GOV_BOOST` | `0` / `1` | `1` | Governor CPU/GPU ke performance saat game |
| `REFRESH_BOOST` | `0` / `1` | `1` | Peak refresh rate maksimum saat game |
| `FPSGO_ENABLE` | `0` / `1` | `1` | FPSGO MediaTek aktif/nonaktif saat game (bila node tersedia) |
| `THERMAL_GUARD` | `0` / `1` | `1` | Tahan boost saat suhu tinggi |
| `THERMAL_PROFILE` | `cool` / `balanced` / `performance` / `custom` | `custom` | Preset ambang thermal; custom memakai `THERMAL_LIMIT_C` |
| `THERMAL_LIMIT_C` | `35`–`60` | `45` | Ambang thermal untuk profile custom (°C) |
| `BYPASS_CHARGING` | `0` / `1` | `0` | Stop pengisian saat game (opt-in) |
| `DND_ON_GAME` | `0` / `1` | `0` | DND saat game (opt-in) |
| `LOGGING` | `0` / `1` | `0` | Simpan log daemon |
| `INTENSITY` | `eco` / `balanced` / `beast` | `balanced` | CPU floor 30% / 50% / 75% dari max; uClamp floor 128 / 256 / 512 |
| `POLL_INTERVAL` | `1`–`30` | `2` | Interval deteksi dalam detik |

Edit lewat WebUI lebih aman karena nilai divalidasi. Kalau mengedit manual, pertahankan format `KEY=value`.

---

## CLI

```sh
su -c "sh /data/adb/modules/MLBB-Core/scripts/ctl.sh status"
su -c "sh /data/adb/modules/MLBB-Core/scripts/ctl.sh get"
su -c "sh /data/adb/modules/MLBB-Core/scripts/ctl.sh set INTENSITY beast"
su -c "sh /data/adb/modules/MLBB-Core/scripts/ctl.sh start"
su -c "sh /data/adb/modules/MLBB-Core/scripts/ctl.sh stop"
su -c "sh /data/adb/modules/MLBB-Core/scripts/ctl.sh watchdog-start"
su -c "sh /data/adb/modules/MLBB-Core/scripts/ctl.sh watchdog-status"
su -c "sh /data/adb/modules/MLBB-Core/scripts/ctl.sh watchdog-stop"
su -c "sh /data/adb/modules/MLBB-Core/scripts/ctl.sh restart"
su -c "sh /data/adb/modules/MLBB-Core/scripts/ctl.sh apply"
su -c "sh /data/adb/modules/MLBB-Core/scripts/ctl.sh restore"
su -c "sh /data/adb/modules/MLBB-Core/scripts/ctl.sh log 120"
```

Command `apply` dan `restore` berguna untuk debugging. Saat daemon aktif, daemon akan mengevaluasi ulang pada loop berikutnya.

Di Magisk, `action.sh` dipakai sebagai tombol **Action** pada kartu module: tanpa argumen menampilkan status ringkas. Di KernelSU/APatch, WebUI tetap jalur utama.

---

## Linux controller (ADB)

`tools/mlbbctl` mengontrol module dari Linux host lewat ADB tanpa membuka WebUI.

```sh
chmod +x tools/mlbbctl
./tools/mlbbctl -s <serial> status
./tools/mlbbctl set FPSGO_ENABLE 0
./tools/mlbbctl toggle ZYGISK_ASSIST
./tools/mlbbctl start
./tools/mlbbctl log 120
```

Butuh `adb`, device terhubung, dan root (`su`) di device. Tanpa argumen, controller membuka menu interaktif. `./tools/mlbbctl help` menampilkan daftar lengkap. Nilai key divalidasi di host sebelum dikirim. Serial bisa lewat `-s`, `ADB_SERIAL`, dan path module lewat `MLBB_MODDIR`.

---

## Cara kerja

1. `post-fs-data.sh` menyiapkan direktori runtime dan permission.
2. `service.sh` menunggu `sys.boot_completed`, lalu menjalankan `ctl.sh start`: daemon real-time plus supervisor watchdog.
3. Daemon mengecek apakah `com.mobile.legends` berjalan dan berada di foreground (cgroup `top-app`, lalu fallback ke `dumpsys`).
4. Saat game aktif pertama kali, daemon menerapkan boost sesuai konfigurasi dan menutup aplikasi background (`am kill-all`) bila `KILL_BG_ON_GAME=1`. Boost mencakup frekuensi/uClamp, governor CPU/GPU, refresh rate, serta opsi bypass charging dan DND.
5. Saat game keluar dari foreground, daemon memulihkan semua nilai dari backup.
6. Perubahan konfigurasi saat game aktif memicu restore + apply ulang.
7. Status ditulis ke `/data/adb/MLBB-Core/status.conf` hanya saat berubah atau tiap 10 detik untuk mengurangi write ke flash.

Tidak semua kernel punya node yang sama. Module hanya menulis ke node yang ada, bisa ditulis, dan berhasil dibackup. Node yang tidak tersedia dilewati tanpa error.

---

## Zygisk assist

Source: `src/zygisk/module.cpp`.

Binary siap pakai ada di `zygisk/<abi>.so`. Untuk rebuild:

```sh
cd src/zygisk
ANDROID_NDK_ROOT=/path/to/android-ndk ./build.sh
```

Build script memakai `clang++` host dengan `--target` Android, sysroot NDK, dan `lld`. Ini memungkinkan build di host ARM walaupun NDK resmi berisi toolchain x86_64. Kalau NDK bawaan bisa dieksekusi, set `CXX` ke compiler NDK.

Zygisk harus aktif di Magisk. Pada beberapa game dengan anti-cheat, Zygisk atau root dapat terdeteksi. Uji di akun sekunder dan pahami risikonya.

Flag `ZYGISK_ASSIST` dan `GAME_PRELOAD` dibaca lewat companion process Zygisk (konteks root module), bukan langsung dari proses aplikasi, supaya tetap patuh SELinux. Jika companion tidak tersedia, assist tetap aktif dengan prioritas default, dan preload dilewati.

Saat `GAME_PRELOAD=1`, companion mencari setiap library di `PRELOAD_LIBS` pada direktori `lib/<abi>` MLBB (atau memakai path absolut), lalu proses game melakukan `dlopen(RTLD_LAZY)` setelah spesialisasi. Fitur ini opt-in karena library dengan konstruktor atau dependensi runtime yang belum siap bisa membuat game crash. Isi daftar hanya dengan library yang sudah terbukti aman untuk perangkat dan versi game tersebut.

---

## Testing

```sh
cd MLBB-Core
sh tests/run_tests.sh
```

Test berjalan di host dan membuat sandbox sementara untuk `/sys`, `/proc`, dan `/data` (via `MLBB_SYSFS`, `MLBB_PROC`, `MLBB_DATA_DIR`). Tidak ada node kernel atau data perangkat asli yang disentuh. Test mencakup parsing config, backup/restore, deteksi MLBB, boost/restore, dan perintah `ctl.sh`.

---

## Build ZIP

```sh
sh tools/build_zip.sh
```

Menghasilkan `MLBB-Core-v1.0.7.zip` di root project.

## Update

Repo: <https://github.com/Hafiezanarman/MLBB-Core>

`module.prop` berisi `updateJson` yang menunjuk ke `update.json` di branch `main`. Magisk / KernelSU / APatch membaca file itu untuk mengecek versi baru.

- `version` dan `versionCode` di `update.json` harus sama dengan `module.prop`.
- `zipUrl` menunjuk ke release asset `MLBB-Core-v1.0.7.zip`.
- Rilis baru: naikkan versi di kedua file, build ZIP, lalu upload ke GitHub Releases dengan nama asset yang sama.

## Troubleshooting

**Daemon tidak jalan**

```sh
su -c "sh /data/adb/modules/MLBB-Core/scripts/ctl.sh start"
su -c "sh /data/adb/modules/MLBB-Core/scripts/ctl.sh status"
su -c "tail -n 100 /data/adb/MLBB-Core/daemon.log"
```

Aktifkan `LOGGING=1` dulu bila log kosong.

**WebUI menampilkan Mock**

WebUI tidak dibuka dari environment yang menyediakan `ksu.exec`. Buka lewat KernelSU/APatch manager atau KsuWebUIStandalone.

**Boost tidak terasa / node tidak ada**

Kernel perangkat mungkin tidak mengekspos `msm_performance`, `cpu_boost`, atau node cpufreq yang bisa ditulis. Cek:

```sh
su -c "ls /sys/module/msm_performance/parameters/"
su -c "ls /sys/devices/system/cpu/cpu0/cpufreq/"
```

**Aplikasi background tertutup sendiri**

Itu fitur Auto Kill Background (`KILL_BG_ON_GAME=1`). Matikan lewat WebUI bila tidak diinginkan. `am kill-all` hanya membunuh proses cached/background, bukan foreground service.

**Perangkat panas atau baterai cepat habis**

Gunakan `INTENSITY=eco` atau matikan salah satu module. Boost CPU menaikkan konsumsi daya.

**Bootloop**

Dari recovery / safe mode:

```sh
touch /data/adb/modules/MLBB-Core/disable
```

Atau hapus folder module. `uninstall.sh` akan memulihkan tunable yang masih tersisa.

**MLBB terdeteksi root / banned**

Risiko root dan modifikasi sistem. Module ini tidak menyembunyikan root dan tidak menjamin lolos anti-cheat.

---

## Struktur project

```
MLBB-Core/
├── module.prop
├── update.json
├── CHANGELOG.md
├── customize.sh
├── post-fs-data.sh
├── service.sh
├── action.sh
├── uninstall.sh
├── META-INF/com/google/android/
│   ├── update-binary
│   └── updater-script
├── scripts/
│   ├── appinfo.sh
│   ├── common.sh
│   ├── ctl.sh
│   ├── daemon.sh
│   └── watchdog.sh
├── webroot/
│   ├── banner.png
│   ├── mlbb-icon.png
│   └── index.html
├── zygisk/
│   ├── arm64-v8a.so
│   ├── armeabi-v7a.so
│   ├── x86.so
│   └── x86_64.so
├── src/zygisk/
│   ├── module.cpp
│   ├── zygisk.hpp
│   └── build.sh
├── tests/
│   └── run_tests.sh
└── tools/
    └── build_zip.sh
```

---

## Disclaimer

Tidak berafiliasi dengan Moonton / Mobile Legends. Gunakan dengan risiko sendiri. Root, Zygisk, dan modifikasi sistem dapat melanggar ToS game dan berujung banned akun. Module ini tidak menjanjikan peningkatan FPS atau ping tertentu karena hasil bergantung pada perangkat, kernel, dan jaringan.
