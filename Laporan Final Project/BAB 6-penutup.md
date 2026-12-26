# BAB VI. PENUTUP

## 6.1 Kesimpulan dan Rekomendasi

### Kesimpulan

Perancangan ulang Layanan Tugas Akhir pada subsistem *Assignment & Assessment* UMI dilakukan dengan ADD 3.0 dalam empat iterasi. Masalah yang ditangani terutama berasal dari wawancara: dokumen dan revisi yang tersebar di luar sistem, *logbook* manual, kontrol nilai yang mudah bergeser tanpa konfirmasi, format komentar yang hilang, serta jadwal dan pergantian penguji yang belum tertata. Ketahanan pada beban puncak ditambahkan sebagai asumsi desain dari proyek UTS, bukan temuan yang terbukti dari wawancara.

Arsitektur yang dipilih adalah *Modular Monolith* dengan *Anti-Corruption Layer* ke *SIMProdi* dan jalur unggah asinkron. Pilihan ini dilengkapi repositori dokumen berversi, *auto-save*, *pre-submit approval*, RBAC, *audit log*, deteksi konflik jadwal, dan katalog aturan (`ADR-001` s.d. `ADR-004`).

Evaluasi ATAM yang disederhanakan menunjukkan bahwa *driver* utama umumnya sudah memiliki mekanisme dalam desain, tetapi target kualitasnya belum dibuktikan. Belum ada prototipe maupun uji beban. Beberapa hal masih terbuka, yaitu *retry* notifikasi, prosedur anonimisasi, ketersediaan API *SIMProdi*, serta validasi kepada Ketua Program Studi dan Staf Akademik.

### Rekomendasi

| No. | Rekomendasi | Driver | Prioritas |
| :---: | :--- | :--- | :--- |
| 1 | Memverifikasi ketersediaan API dan data jadwal *SIMProdi*. | `CON-01`, `QA-04` | Tinggi |
| 2 | Mewawancarai Ketua Program Studi dan Staf Akademik, lalu meninjau ulang aturan dan prioritas. | `CON-04` | Tinggi |
| 3 | Membuat prototipe repositori dokumen, format komentar, dan konfirmasi nilai, lalu mengujinya bersama dosen. | `QA-01`, `QA-02` | Tinggi |
| 4 | Melakukan uji beban jalur pendaftaran dan unggah. | `QA-03` | Tinggi |
| 5 | Merinci *retry* notifikasi, *dead-letter queue*, dan alur buka-kunci nilai. | `QA-04`, `QA-05` | Sedang |
| 6 | Menetapkan prosedur anonimisasi, retensi dokumen, serta *backup* dan pemulihan. | `CON-02` | Sedang |
| 7 | Menerapkan bertahap, dimulai dari repositori dokumen dan *logbook*, tanpa mengganti sistem lama sekaligus. | `CON-01`, `CON-03` | Sedang |

---
