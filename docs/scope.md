# Project Scope — SOS Companion

## Problem Statement
Pengguna yang bepergian sendirian tidak punya cara cepat memberi tahu kontak
darurat saat terjatuh, mengalami kecelakaan, atau merasa tidak aman.

## Target User
Mahasiswa dan individu yang sering bepergian atau berjalan sendirian.

## Nilai Aplikasi
Mendeteksi kemungkinan insiden (gerakan jatuh/guncangan atau suara keras),
mengambil lokasi, dan menyiapkan alert ke kontak darurat tanpa menekan nomor
secara manual.

## In Scope
- Deteksi jatuh/guncangan dengan accelerometer
- Ambang level suara mikrofon sebagai pemicu kedua
- Tombol SOS manual (tekan-tahan 2 detik) di Beranda sebagai pemicu ketiga
- Monitoring tetap berjalan saat aplikasi di latar belakang atau layar
  terkunci lewat Foreground Service Android, dengan notifikasi permanen
  "Monitoring SOS aktif" dan tombol Hentikan
- Saat pemicu terdeteksi di latar belakang, aplikasi membangunkan layar dan
  membuka layar hitung mundur (full screen intent dan wake lock)
- Hitung mundur dengan pembatalan untuk menghindari alarm palsu (10 detik
  untuk sensor, 3 detik untuk manual)
- Lokasi GPS saat insiden; jika gagal, insiden disimpan tanpa lokasi dan
  pengguna diberi tahu alasannya
- Riwayat insiden lokal (Hive): buat, baca, ubah catatan, hapus (dengan
  konfirmasi dan urungkan)
- Satu kontak darurat dengan validasi input
- Notifikasi perangkat dan SMS composer berisi tautan peta jika lokasi ada
  (pengguna menekan kirim)
- Izin runtime: mikrofon (wajib untuk monitoring), notifikasi (wajib untuk
  notifikasi foreground service, tidak memblokir sensor), lokasi (saat insiden)
- Izin manifest Android 14+: `FOREGROUND_SERVICE`,
  `FOREGROUND_SERVICE_MICROPHONE`, `FOREGROUND_SERVICE_HEALTH`,
  `USE_FULL_SCREEN_INTENT`, `WAKE_LOCK`
- Log Aplikasi lokal tanpa data pribadi (hanya kode kejadian dan tipe error)
- Sinkronisasi opsional ke backend demo (`API_BASE_URL`)

## Out of Scope
- Banyak kontak darurat
- Akun pengguna dan backend produksi (backend Node.js hanya demo tanpa autentikasi)
- Monitoring saat aplikasi dihentikan paksa oleh pengguna atau perangkat mati
  (foreground service berhenti bersama aplikasi)
- Platform selain Android untuk monitoring latar belakang (foreground service
  khusus Android)
- Pengiriman SMS otomatis tanpa konfirmasi pengguna
- Pengenalan suara (hanya ambang level suara)
- Integrasi wearable
