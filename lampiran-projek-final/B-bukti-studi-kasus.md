# Lampiran B. Ringkasan Bukti Wawancara Primer & Dokumen Pendukung

Lampiran ini merangkum bukti wawancara primer teranonimisasi yang digunakan dalam perancangan ulang Subsistem *Assignment & Assessment* (Layanan Tugas Akhir UMI) oleh **Kelompok I-04** dengan pendekatan ADD 3.0, sekaligus memisahkan secara tegas antara **fakta wawancara** dan **asumsi/target desain**.

## B.1 Daftar Narasumber Teranonimisasi

| Kode Responden | Peran / Konteks | Pemangku Kepentingan Terkait | Cakupan Bukti |
| :--- | :--- | :--- | :--- |
| `R-MHS-01` | Mahasiswa tugas akhir | `STK-01` (Mahasiswa) | Pengalaman penggunaan alur tugas akhir; rujukan awal untuk asumsi `ADR-001` (bukan keluhan gagal unggah). |
| `R-MHS-02` | Mahasiswa tugas akhir | `STK-01` (Mahasiswa) | Fragmentasi draf/revisi di kanal luar, kehilangan *line-break* komentar, pencarian template/kode, dan kebutuhan kejelasan status. |
| `R-PENG-01` | Dosen penguji / penilai | Dosen Penguji & Penilai | Sensitivitas *range slider*, kebutuhan konfirmasi *pre-submit*, konsistensi komentar, dan pandangan terkait penyuntingan nilai setelah *submit*. |
| `R-PEMB-01` | Dosen pembimbing | Dosen Pembimbing | Kebutuhan persetujuan cepat di perangkat *mobile* (terima/tolak + kerangka pikir), riwayat bimbingan, dan keterkaitan pergantian penguji. |

> **Catatan anonimisasi:** Nama asli, NIM/NIDN, nomor kontak, serta tangkapan layar percakapan mentah tidak dicantumkan pada dokumen publik agar kerahasiaan responden tetap terjaga (`CON-02`).

## B.2 Pemetaan Temuan Wawancara ke Driver dan ADR

| Kode Responden | Temuan Utama (Fakta Wawancara) | Driver Terkait | Keputusan / ADR Terkait |
| :--- | :--- | :--- | :--- |
| `R-MHS-01` | Tidak melaporkan kegagalan unggah massal saat jam puncak; masuk pada rujukan konteks awal `ADR-001`. | `QA-03`, `CON-01`, `CRN-01` | `ADR-001` |
| `R-MHS-02` | Draf, BA, dan *logbook* tersebar; format baris komentar hilang di sisi mahasiswa; pencarian template/kode membingungkan; perlu kejelasan status revisi. | `UC-01`, `UC-02`, `QA-01`, `QA-02`, `CRN-02`, `CRN-04` | `ADR-002`, `ADR-003`, `ADR-004` |
| `R-PENG-01` | Kontrol nilai berbasis *range slider* mudah bergeser; belum ada konfirmasi sebelum kirim; menilai revisi nilai setelah *submit* tidak bermasalah (perlu alur buka-kunci yang terkendali). | `UC-04`, `QA-02`, `QA-05`, `CRN-03` | `ADR-003`, `ADR-004` |
| `R-PEMB-01` | Membutuhkan aksi persetujuan cepat di perangkat *mobile* (terima/tolak beserta kerangka pikir) dan kejelasan riwayat pergantian penguji. | `UC-02`, `UC-03`, `QA-01`, `QA-04`, `CRN-04` | `ADR-002`, `ADR-004` |

## B.3 Pemisahan Tegas: Fakta Wawancara vs. Asumsi / Target UTS

- **Fakta wawancara (bukti primer):**
  - Penyebaran draf/revisi/BA/logbook di luar sistem (`R-MHS-02`, `R-PEMB-01`).
  - Hilangnya format baris komentar dan kebingungan pencarian template/kode (`R-MHS-02`, `R-PENG-01`).
  - Sensitivitas *range slider* dan belum adanya konfirmasi *pre-submit* (`R-PENG-01`).
  - Kebutuhan persetujuan cepat di *mobile* (`R-PEMB-01`).
- **Asumsi / target desain (bukan temuan wawancara):**
  - Beban puncak serentak (`500 pengguna`) dan batas ukuran berkas (`≤ 25 MB`) berasal dari asumsi laporan UTS.
  - Target kuantitatif pada BAB V (`p95 ≤ 2 detik`, kegagalan unggah `< 1%`, pemulihan notifikasi `≤ 60 detik`) merupakan target desain yang belum terverifikasi prototipe/uji beban.

## B.4 Kesenjangan Wawancara & Dokumen Pendukung

- **Pemangku kepentingan belum diwawancarai:** Ketua Program Studi (`STK-02`) dan Staf Akademik (`STK-03`) belum dimintai keterangan langsung terkait `CON-04` (aturan kuota, bidang ilmu, kode pengajuan, dan alur pergantian penguji).
- **Dokumen rujukan internal terkait:**
  - Laporan UTS Perancangan Arsitektur Perangkat Lunak Kelompok I-04 (sumber asumsi beban puncak dan dasar lanjutan `ADR-001`–`ADR-003`).
  - Berkas ADR terpisah di folder `ADR-projek-final/` (`README.md`, `ADR-001.md` s.d. `ADR-004.md`, disalin lengkap pada **Lampiran A**).
  - Artefak pemodelan dan diagram pada BAB III–IV (sumber skrip PlantUML di repositori kelompok).
