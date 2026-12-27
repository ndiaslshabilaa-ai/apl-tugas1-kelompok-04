# BAB VI. PENUTUP

## 6.1 Kesimpulan dan Rekomendasi

### Kesimpulan

Perancangan ulang Layanan Tugas Akhir pada subsistem *Assignment & Assessment* UMI dilakukan dengan ADD 3.0 dalam empat iterasi. Masalah yang ditangani terutama berasal dari wawancara primer (`R-MHS-01`, `R-MHS-02`, `R-PENG-01`, dan `R-PEMB-01`, terangkum di Lampiran B): dokumen dan revisi yang tersebar di luar sistem, *logbook* manual, kontrol nilai yang mudah bergeser tanpa konfirmasi, format komentar yang hilang, serta jadwal dan pergantian penguji yang belum tertata. Ketahanan pada beban puncak (`500 pengguna`, berkas `≤ 25 MB`) ditambahkan sebagai asumsi desain dari proyek UTS, bukan temuan yang terbukti dari wawancara.

Arsitektur yang dipilih adalah *Modular Monolith* dengan *Anti-Corruption Layer* (`SIMProdi Adapter`) dan jalur unggah asinkron. Pilihan ini dilengkapi repositori dokumen berversi, *sanitized rich text* beserta *endpoint* persetujuan cepat *mobile*, *auto-save* hibrida, *pre-submit approval*, RBAC, *audit log*, deteksi konflik jadwal, dan katalog aturan (`ADR-001.md` s.d. `ADR-004.md` pada folder `ADR-projek-final/` dan Lampiran A).

Evaluasi ATAM yang disederhanakan menunjukkan bahwa *driver* utama umumnya sudah memiliki mekanisme dalam desain, tetapi target kualitasnya belum dibuktikan. Belum ada prototipe maupun uji beban. Beberapa hal masih terbuka, yaitu *retry* notifikasi, prosedur anonimisasi, ketersediaan API *SIMProdi*, serta validasi kepada Ketua Program Studi (`STK-02`) dan Staf Akademik (`STK-03`).

### Rekomendasi

| No. | Rekomendasi | Driver | Prioritas |
| :---: | :--- | :--- | :---: |
| 1 | Memverifikasi ketersediaan API dan data jadwal *SIMProdi*. | `CON-01`, `QA-04` | Tinggi |
| 2 | Mewawancarai Ketua Program Studi dan Staf Akademik, lalu meninjau ulang aturan dan prioritas. | `CON-04` | Tinggi |
| 3 | Membuat prototipe repositori dokumen, format komentar, *mobile approval*, dan konfirmasi nilai, lalu mengujinya bersama dosen. | `QA-01`, `QA-02` | Tinggi |
| 4 | Melakukan uji beban jalur pendaftaran dan unggah. | `QA-03` | Tinggi |
| 5 | Merinci *retry* notifikasi, *dead-letter queue*, dan alur buka-kunci nilai. | `QA-04`, `QA-05` | Sedang |
| 6 | Menetapkan prosedur anonimisasi, retensi dokumen, serta *backup* dan pemulihan. | `CON-02` | Sedang |
| 7 | Menerapkan bertahap, dimulai dari repositori dokumen dan *logbook*, tanpa mengganti sistem lama sekaligus. | `CON-01`, `CON-03` | Sedang |

---
