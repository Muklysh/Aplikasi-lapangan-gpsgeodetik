# Aplikasi Lapangan GPS Geodetik

Kerangka repository untuk aplikasi GNSS geodetik dan dokumentasi pengukuran lapangan. Kode aplikasi dan dataset belum diunggah; tambahkan sesuai struktur di bawah.

## Struktur folder

```text
.
├── src/                 # Kode sumber aplikasi
├── docs/                # Panduan penggunaan, spesifikasi, dan catatan alat
├── data/
│   ├── raw/              # Observasi mentah (mis. RINEX, NMEA)
│   └── processed/        # Hasil olahan (mis. CSV/TXT)
└── tests/                # Pengujian aplikasi
```

Folder yang belum berisi file sudah disiapkan dengan `.gitkeep`.

## Menambahkan berkas

Unggah kode proyek ke `src/`, dokumentasi ke `docs/`, dan data pengukuran ke folder `data/` yang sesuai. Sertakan catatan singkat tentang receiver, antena, sistem koordinat/datum, waktu pengamatan, dan format file; jangan mengasumsikan nilai tersebut dari nama berkas.

Untuk mulai, gunakan **Add file → Upload files** di halaman repository, pilih berkas/folder proyek Anda, lalu commit perubahan.

## Perlindungan data

File GNSS dapat memuat koordinat lokasi sensitif. Repository ini dibuat **private**, tetapi periksa akses kolaborator sebelum mengunggah. Hapus atau samarkan data yang tidak boleh dibagikan. Jangan unggah kata sandi, token, berkas `.env`, atau kredensial receiver.

## Status

Kerangka saja. Bahasa pemrograman, platform, dependensi, cara menjalankan, dan format dataset belum ditentukan; lengkapi README setelah kode proyek tersedia.
