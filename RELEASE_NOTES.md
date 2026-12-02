# Release Notes — SOS Companion v1.0.0 (RC1)

Versi: `1.0.0+1` · tag: `v1.0.0-rc.1` · platform: Android (APK)

## Fitur
- Deteksi jatuh/guncangan (accelerometer) dan suara keras (mikrofon)
- Tombol SOS manual di Beranda (tekan-tahan 2 detik, aksesibel pembaca layar)
- **Monitoring latar belakang**: sensor tetap aktif saat aplikasi di latar belakang atau layar terkunci lewat Foreground Service Android, dengan notifikasi permanen "Monitoring SOS aktif" dan tombol **Hentikan**
- Saat pemicu terdeteksi di latar belakang, layar dibangunkan dan layar hitung mundur dibuka
- Hitung mundur 10 detik (sensor) atau 3 detik (manual) dengan pembatalan (tombol dan tombol kembali sistem)
- Lokasi GPS saat insiden; bila gagal, insiden disimpan tanpa lokasi dan pengguna diberi tahu
- Satu kontak darurat dengan validasi; kesiapan SOS tampil di beranda
- Notifikasi dan SMS composer berisi tautan peta jika lokasi ada
- Riwayat insiden lokal: detail, ubah catatan, hapus dengan konfirmasi dan urungkan, menampilkan sumber pemicu (Manual, Guncangan, Suara keras)
- Sinkronisasi opsional ke backend demo
- Layout adaptif, aman untuk keyboard, mendukung pembaca layar dan teks 200%

## Baru di RC1
- **Foreground Service** untuk monitoring saat layar mati atau aplikasi di latar belakang (izin `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MICROPHONE`, `FOREGROUND_SERVICE_HEALTH`, `USE_FULL_SCREEN_INTENT`, `WAKE_LOCK`; diperlukan di Android 14+).
- **Log aplikasi** (Beranda → ikon serangga): mencatat start aplikasi, sensor, insiden, sinkronisasi, dan semua error yang tidak tertangani; bisa disalin dan dikirim ke pengembang. Log tetap ada setelah aplikasi ditutup (maksimum 300 entri).
- **Privasi log (P12)**: log hanya menyimpan kode kejadian dan tipe error, tanpa koordinat atau isi catatan insiden; tombol **Salin log** meminta konfirmasi lebih dulu.
- Penandatanganan APK rilis dengan keystore (`android/key.properties`).
- Aturan ProGuard untuk notifikasi pada build rilis.

## Masalah yang diketahui
- Monitoring berhenti jika aplikasi dihentikan paksa atau tombol **Hentikan** pada notifikasi ditekan.
- Notifikasi permanen foreground service memerlukan izin notifikasi (Android 13+); tanpa izin itu, penanda monitoring tidak terlihat.
- SMS tidak terkirim otomatis: pengguna menekan kirim di aplikasi SMS.
- Hanya satu kontak darurat.
- Backend sinkronisasi hanya demo (tanpa autentikasi, HTTP hanya pada build debug).
- Penghapusan yang gagal dikirim ke server dapat muncul kembali saat sinkronisasi.
- `applicationId` masih `com.example.sos_companion`: harus diganti sebelum publikasi ke Play Store.
