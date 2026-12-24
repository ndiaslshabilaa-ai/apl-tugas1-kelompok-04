# BAB I. PENDAHULUAN

## 1.1 Latar Belakang

Layanan Tugas Akhir merupakan salah satu layanan akademik inti pada platform *Smart Campus* Universitas Muslim Indonesia (UMI) yang termasuk dalam subsistem *Assignment & Assessment*. Layanan ini mendukung pengelolaan siklus hidup tugas akhir mahasiswa, meliputi:
- pengajuan judul proposal,
- penetapan dosen pembimbing,
- pencatatan kegiatan bimbingan (*logbook*),
- pemantauan perkembangan skripsi,
- pengumpulan dan pemeriksaan berkas persyaratan,
- pengaturan jadwal seminar dan sidang akhir, serta
- pencatatan nilai hasil penilaian.

Pengguna utama layanan ini mencakup mahasiswa tingkat akhir, dosen pembimbing dan penguji, ketua program studi, staf administrasi akademik, serta tim pengelola TI *Smart Campus* UMI.

### Masalah Utama, Dampak, dan Bukti Riil

Sebagai kelanjutan dari Tugas Kelompok I dan UTS, ditemukan **satu masalah utama** yang paling berdampak terhadap keberlangsungan layanan:

> **Masalah Utama:** Lambatnya respons layanan hingga berpotensi terjadi *request timeout* serta kegagalan atau lamanya proses unggah draf skripsi (terutama berkas berukuran besar hingga 25 MB dan banyak gambar) ketika jumlah pengguna meningkat secara bersamaan pada periode puncak pendaftaran seminar/sidang.

Selain masalah utama tersebut, kondisi berjalan juga menunjukkan kendala pendukung berupa pencatatan bimbingan/revisi yang belum terpusat, informasi persyaratan sidang yang kurang jelas, potensi benturan jadwal mengajar maupun ruangan sidang, pemantauan kuota dosen pembimbing, serta pemeriksaan berkas mahasiswa yang masih dilakukan berulang kali.

**Bukti Empiris (Hasil Wawancara Responden):**

| Kode | Peran Responden | Tanggal | Metode | Ringkasan Temuan |
| :--- | :--- | :--- | :--- | :--- |
| **R1** | Mahasiswa Tingkat Akhir | 25 Oktober 2026 | Wawancara | Akses melambat saat pendaftaran ramai, notifikasi persetujuan *logbook* belum otomatis, dan unggah dokumen terkendala ukuran berkas. |
| **R3** | Dosen Pembimbing / Penguji | 26 Oktober 2026 | Wawancara | Pemeriksaan draf dan riwayat bimbingan belum terpusat; jadwal sidang berpotensi berbenturan dengan jadwal mengajar. |
| **R5** | Staf Administrasi Akademik | 27 Oktober 2026 | Wawancara | Berkas persyaratan tidak lengkap atau salah format memicu pemeriksaan berulang; penggunaan ruangan sidang berpotensi bentrok saat periode puncak. |

*Catatan kejujuran bukti:* Rincian data wawancara responden R2 dan R4 (jika disitasi pada laporan UTS) akan dilampirkan dalam bentuk ringkasan teranonimisasi pada **Lampiran B** repositori.

**Dampak Operasional:**
1. Mengganggu kelancaran proses pendaftaran seminar dan sidang pada jam pembukaan kuota.
2. Meningkatkan risiko pengulangan unggah berkas draf skripsi dan ketidakpastian status pendaftaran bagi mahasiswa.
3. Membebani staf administrasi akademik karena pemeriksaan berkas berulang serta koordinasi jadwal/ruang secara manual.

---

## 1.2 Tujuan Desain

* **Tujuan Utama:** Merancang ulang arsitektur perangkat lunak subsistem *Assignment & Assessment* (Layanan Tugas Akhir UMI) menggunakan metode **Attribute-Driven Design (ADD) 3.0** sehingga kebutuhan fungsional utama, atribut kualitas (*Performance Efficiency*, *Security & Integrity*, dan *Maintainability*), kendala, serta *concern* dapat terpenuhi secara realistis dan dipertahankan melalui perbandingan alternatif serta evaluasi berbasis bukti.
* **Jenis Proyek:** *Perancangan Ulang / Brownfield* (pengembangan lanjutan dari arsitektur Tugas Kelompok I dan UTS pada lapisan aplikasi, integrasi antrean pesan, dan penyimpanan dokumen).
* **Alasan:** Layanan Tugas Akhir sudah memiliki alur proses dan kebutuhan dasar yang terdokumentasi pada tahap UTS, sehingga perancangan difokuskan pada penyelesaian *bottleneck* trafik puncak, keamanan akses dokumen/nilai, serta keterpeliharaan modul aturan akademik.
* **Kedalaman Desain:** Mencakup perancangan 3–4 iterasi ADD 3.0, perbandingan minimal 2 alternatif konsep per *driver*, penerapan ≥ 3 pola desain, pemodelan *4+1 architectural views* (diagram UML 2.5.1, *context diagram*, *utility tree*, dan *blueprint* arsitektur), pemetaan komponen ke infrastruktur *cloud*, serta evaluasi berbasis ATAM/SAAM dan dokumentasi *Architecture Decision Record* (ADR).
* **Kriteria Keberhasilan:**
  1. Seluruh *Architecturally Significant Requirements* (ASR) dan *driver* prioritas tinggi terlacak dari BAB II hingga evaluasi dan ADR.
  2. Setiap klaim dibedakan secara tegas antara **fakta observasi**, **asumsi**, **target desain**, dan **hasil aktual/uji**.
  3. Artefak dokumentasi, kode sumber diagram, dan ADR tersusun konsisten di repositori kelompok.

---

## 1.3 Ruang Lingkup dan Pemangku Kepentingan (*Stakeholder*)

### A. Ruang Lingkup

| Termasuk (*In-Scope*) | Tidak Termasuk (*Out-of-Scope*) |
| :--- | :--- |
| Alur pengajuan judul, penetapan pembimbing, dan pencatatan *logbook* bimbingan | Perubahan kebijakan kurikulum/akademik resmi di tingkat fakultas/universitas |
| Mekanisme pendaftaran seminar/sidang dan unggah draf skripsi (hingga 25 MB) | Pengolahan pembayaran keuangan/SPP di luar kontrak pengecekan status kelayakan |
| Verifikasi berkas, penjadwalan sidang/ruang, dan pencatatan nilai ujian | Uji penetrasi aktif pada sistem produksi *Smart Campus* UMI |
| Kontrol akses berbasis peran (RBAC/JWT), jejak audit, dan pemetaan deployment *cloud* | Pengumpulan atau publikasi data pribadi mentah tanpa proses anonimisasi |

### B. Pemetaan Pemangku Kepentingan (*Stakeholder*)

| ID | Stakeholder | Peran | Power / Interest | Concern Utama | Alasan Penempatan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **STK-01** | Dosen Pembimbing & Penguji | Memeriksa judul dan draf, membimbing, serta menilai seminar/sidang | **Tinggi / Tinggi** (*Key Player*) | Riwayat bimbingan terpusat, akses draf cepat, jadwal bebas bentrok | Memiliki kewenangan akademik langsung atas mutu bimbingan dan penilaian. |
| **STK-02** | Ketua Program Studi | Menetapkan pembimbing, memantau perkembangan, mengawasi kelulusan | **Tinggi / Tinggi** (*Key Player*) | Pemantauan kuota pembimbing, integritas data dan riwayat kelulusan | Memegang otoritas keputusan struktural dan tata kelola program studi. |
| **STK-03** | Staf Administrasi Akademik | Memeriksa berkas, mengatur jadwal dan ruang sidang, mengelola data nilai | **Rendah / Tinggi** (*Keep Informed*) | Validasi berkas agar tidak berulang, pencegahan bentrok ruang, kemudahan rekap | Terdampak langsung secara operasional harian pada periode puncak pendaftaran. |
| **STK-04** | Mahasiswa Tingkat Akhir | Mengajukan judul, mengisi *logbook*, mengunggah draf, mendaftar sidang | **Rendah / Tinggi** (*Keep Informed*) | Kecepatan akses saat ramai, kejelasan syarat, kepastian unggah berkas dan notifikasi | Kelompok pengguna terbesar yang memicu lonjakan beban pada *peak hours*. |
| **STK-05** | Tim TI / Operasi *Smart Campus* | Menjaga ketersediaan, keamanan, *deployment*, dan pemeliharaan sistem | **Tinggi / Rendah** (*Keep Satisfied*) | Stabilitas *broker/storage*, biaya *cloud*, kemudahan pemantauan dan *maintenance* | Menentukan kelayakan teknis, operasional, dan keamanan infrastruktur kampus. |

---

> **Status Pengerjaan:** Draf **BAB I** selesai. Selanjutnya: **BAB II — Driver Arsitektur (`UC-01`, `QA-01`, Utility Tree, `CON-01`, `CRN-01`, dan Daftar Driver)**.
