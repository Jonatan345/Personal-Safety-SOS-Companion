# P13 — Presentasi Proyek Akhir

File presentasi:
- PowerPoint: [p13-presentasi.pptx](p13-presentasi.pptx)
- PDF (pratinjau di GitHub): [p13-presentasi.pdf](p13-presentasi.pdf)

Dokumen ini meringkas isi slide agar terbaca langsung di repositori.

## 1. Masalah dan pengguna sasaran
- Masalah: orang yang bepergian sendirian tidak punya cara cepat memberi tahu kontak darurat saat terjatuh, kecelakaan, atau merasa tidak aman.
- Pengguna: mahasiswa dan individu yang sering bepergian atau berjalan sendirian.
- Solusi: sensor HP (accelerometer, mikrofon) mendeteksi insiden, hitung mundur dengan pembatalan mencegah alarm palsu, lokasi GPS diambil otomatis, lalu notifikasi dan SMS berisi tautan peta disiapkan.

## 2. Fitur yang selesai vs target awal
| Target awal (`scope.md`) | Hasil akhir | Status |
| --- | --- | --- |
| Deteksi jatuh/guncangan | Berjalan | Selesai |
| Ambang suara mikrofon | Berjalan | Selesai |
| Hitung mundur dan pembatalan | 10 detik (sensor), 3 detik (manual) | Selesai |
| Lokasi GPS, gagal = tanpa lokasi | Berjalan, ada alasan ke pengguna | Selesai |
| Satu kontak darurat + validasi | Berjalan | Selesai |
| Notifikasi dan SMS composer | Berjalan (pengguna menekan kirim) | Selesai |
| Riwayat insiden lokal (Hive) | Lihat, ubah, hapus + konfirmasi + urungkan | Selesai |
| Sinkronisasi backend demo | Berjalan (opsional) | Selesai |
| SOS manual, foreground service, Log Aplikasi | Ditambahkan | Bonus |

## 3. Arsitektur
```text
Screen (UI) -> Notifier (Riverpod) -> Use case / Repository -> Hive / REST API
                                      Use case -> Layanan perangkat (sensor, GPS, izin, notifikasi, SMS, foreground service)
```
Detail: [ARCHITECTURE.md](../ARCHITECTURE.md).

## 4. Demo langsung
Alur utama:
1. Atur kontak darurat.
2. Mulai Monitoring.
3. Guncangkan HP, layar hitung mundur muncul.
4. Biarkan selesai: insiden tercatat di Riwayat dan SMS composer terbuka.
5. Buka Log Aplikasi.

Kondisi gagal: nama kosong atau nomor kurang dari 3 digit menampilkan pesan validasi dan tidak ada request simpan.

## 5. Pengujian dan UAT
Penguji: 3 pengguna.

| Tugas | User 1 | User 2 | User 3 |
| --- | --- | --- | --- |
| Atur kontak darurat | Berhasil tanpa bantuan | Berhasil tanpa bantuan | Berhasil tanpa bantuan |
| Mulai Monitoring dan guncang sampai hitung mundur muncul | Berhasil tanpa bantuan | Berhasil tanpa bantuan | Berhasil tanpa bantuan |
| Batalkan insiden lewat tombol Batalkan | Berhasil tanpa bantuan | Berhasil tanpa bantuan | Berhasil tanpa bantuan |
| Hitung mundur selesai, lihat di Riwayat | Berhasil tanpa bantuan | Berhasil tanpa bantuan | Berhasil tanpa bantuan |
| Buka Log Aplikasi | Berhasil tanpa bantuan | Berhasil tanpa bantuan | Berhasil tanpa bantuan |

Skala 1–5 "Alur aplikasi mudah dipahami": 5, 5, 5 (rata-rata 5,0).

Jawaban terbuka:
- User 1: tidak ada yang membingungkan.
- User 2: alur cukup jelas, sederhana, mudah dimengerti pengguna baru.
- User 3: tidak ada yang membingungkan; semua menu ada di satu halaman.

Temuan dan tindak lanjut:
- UAT tidak menemukan kegagalan; tidak ada temuan terbuka.
- Temuan audit internal: B03 (monitoring berhenti setelah insiden pertama), sudah diperbaiki dan dijaga test regresi ([bug-log.md](bug-log.md)).
- Keterbatasan terbuka: SMS harus ditekan kirim manual (kontak tidak menerima pesan jika pengguna tidak mengirim), satu kontak darurat, UAT hanya 3 pengguna.