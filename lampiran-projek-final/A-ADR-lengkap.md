# Lampiran A. ADR lengkap

Seluruh *Architecture Decision Record* (ADR) di bawah ini merupakan salinan gabungan dari berkas terpisah di folder `ADR-projek-final/` pada repositori Kelompok I-04 untuk Subsistem *Assignment & Assessment* (Layanan Tugas Akhir UMI).

| ID ADR | Judul | Status | Tanggal | Berkas Repositori |
| :--- | :--- | :--- | :--- | :--- |
| **ADR-001** | *Modular Monolith* dengan ACL dan Unggah Asinkron | Diterima, menunggu verifikasi prototipe | 2026-12-23 | `ADR-projek-final/ADR-001.md` |
| **ADR-002** | Repositori Dokumen Berversi, *Sanitized Rich Text*, dan *Mobile Approval* | Diterima, menunggu verifikasi prototipe | 2026-12-25 | `ADR-projek-final/ADR-002.md` |
| **ADR-003** | *Auto-save* Hibrida, *Pre-submit*, RBAC, dan *Audit Log* | Diterima, menunggu verifikasi prototipe | 2026-12-25 | `ADR-projek-final/ADR-003.md` |
| **ADR-004** | Deteksi Konflik Jadwal, *Change Request*, dan *Rule Catalog* | Diusulkan, menunggu validasi `STK-02`/`STK-03` | 2026-12-26 | `ADR-004.md` *(di dalam `ADR-projek-final/`)* |

---

## A.1 ADR-001: *Modular Monolith* dengan ACL dan Unggah Asinkron
- **Status:** Diterima, menunggu verifikasi prototipe
- **Tanggal:** 2026-12-23
- **Pengambil Keputusan:** Kelompok I-04
- **Berkas:** `ADR-projek-final/ADR-001.md`

**Konteks (*Context*)**  
Sistem yang dikembangkan merupakan sistem *brownfield* di atas ekosistem *SIMProdi* / *tesis app*, dengan kapasitas operasional TI kampus yang terbatas. Terdapat asumsi lonjakan penggunaan saat periode pendaftaran dan unggah berkas secara serentak (berdasarkan asumsi beban puncak dari laporan UTS, bukan keluhan gagal unggah dari responden `R-MHS-01`/`R-MHS-02`).

**Alternatif (*Alternatives*)**
- **(A)** Menggunakan arsitektur *Microservices*.
- **(B)** Menggunakan *Modular Monolith* dengan ACL (*Anti-Corruption Layer*).
- Untuk unggah berkas: unggah sinkron melalui server inti atau menggunakan *presigned URL* dengan antrean asinkron.

**Keputusan (*Decision*)**  
Menggunakan arsitektur *Modular Monolith* dengan `SIMProdi Adapter` sebagai ACL. Berkas diunggah langsung ke *Object Storage* melalui *presigned URL*, sedangkan proses validasi berkas dan notifikasi berat dijalankan melalui antrean asinkron.

**Rasional (*Rationale*)**  
Pendekatan ini lebih sederhana untuk dioperasikan oleh tim TI kampus, menjaga transaksi basis data tetap lokal, dan mengurangi beban pemrosesan berkas pada server inti.

**Konsekuensi (*Consequences*)**
- **Dampak positif:** Biaya dan kompleksitas operasional lebih terkendali serta migrasi *brownfield* dapat dilakukan bertahap.
- **Dampak negatif dan *trade-off*:** *Scaling* dilakukan pada tingkat unit aplikasi. Antrean perlu dipantau dan dilengkapi *dead-letter queue*, serta status pemrosesan asinkron perlu ditampilkan kepada pengguna.

**Rujukan (*References*)**  
`QA-03`, `CON-01`, `CON-03`, `CRN-01`; Iterasi 1; `R-MHS-01`, `R-MHS-02`; memperbarui ADR 001 pada laporan UTS (PDF).

---

## A.2 ADR-002: Repositori Dokumen Berversi, *Sanitized Rich Text*, dan *Mobile Approval*
- **Status:** Diterima, menunggu verifikasi prototipe
- **Tanggal:** 2026-12-25
- **Pengambil Keputusan:** Kelompok I-04
- **Berkas:** `ADR-projek-final/ADR-002.md`

**Konteks (*Context*)**  
Draf, riwayat revisi, Berita Acara (BA), dan *logbook* masih tersebar di kanal luar seperti WhatsApp, format baris komentar hilang saat tampil di sisi mahasiswa, pencarian template/kode pengajuan membingungkan, dan pembimbing membutuhkan aksi persetujuan cepat di perangkat *mobile*.

**Alternatif (*Alternatives*)**
- Tautan eksternal (*Google Drive*/WhatsApp) atau repositori dokumen internal berversi.
- *Plain text* tanpa normalisasi atau *structured text* (Markdown/*sanitized HTML*).

**Keputusan (*Decision*)**  
Metadata dokumen disimpan di basis data, sedangkan berkas disimpan di *Object Storage* sebagai repositori internal berversi. Komentar revisi menggunakan Markdown atau *sanitized HTML* dengan *renderer* seragam, menerapkan katalog template tunggal, serta menyediakan *endpoint* ringkas untuk persetujuan cepat (terima/tolak) beserta kerangka pikir di perangkat *mobile*.

**Rasional (*Rationale*)**  
Keputusan ini menyediakan akses dokumen yang terkendali, riwayat revisi dan *logbook* yang dapat ditelusuri, format komentar yang konsisten lintas perangkat, serta mempercepat respons dosen pembimbing.

**Konsekuensi (*Consequences*)**
- **Dampak positif:** Dokumen dan template memiliki satu sumber kebenaran (*single source of truth*) sehingga lebih mudah dikelola dan diaudit.
- **Dampak negatif dan *trade-off*:** Terdapat biaya penyimpanan *Object Storage*, kebutuhan kebijakan retensi/kompresi PDF, serta pemeliharaan pustaka *sanitizer* di *backend* dan *frontend*.

**Rujukan (*References*)**  
`QA-01`, `UC-01`, `UC-02`, `CRN-02`, `CRN-04`; Iterasi 2; `R-MHS-02`, `R-PENG-01`, `R-PEMB-01`.

---

## A.3 ADR-003: *Auto-save* Hibrida, *Pre-submit*, RBAC, dan *Audit Log*
- **Status:** Diterima, menunggu verifikasi prototipe
- **Tanggal:** 2026-12-25
- **Pengambil Keputusan:** Kelompok I-04
- **Berkas:** `ADR-projek-final/ADR-003.md`

**Konteks (*Context*)**  
Kontrol nilai berbasis *range slider* terlalu sensitif sehingga mudah bergeser, belum tersedia konfirmasi/*approval* sebelum pengiriman nilai, dan isian formulir panjang berisiko hilang saat jaringan tidak stabil atau terjadi *timeout*.

**Alternatif (*Alternatives*)**
- Menggunakan *localStorage* saja atau pendekatan hibrida (*local cache* + sinkronisasi server).
- Menggunakan *range slider* atau input numerik yang disertai layar konfirmasi *pre-submit*.

**Keputusan (*Decision*)**  
Menerapkan *local cache* dengan sinkronisasi berkala ke server maksimal 30 detik, input numerik 0–100, dialog konfirmasi *pre-submit*, *idempotency key*, penegakan RBAC (`401`/`403`), dan *append-only audit log*.

**Rasional (*Rationale*)**  
Keputusan ini bertujuan mengurangi risiko salah input dan transaksi ganda akibat klik ulang/*retry*, mencegah kehilangan draf formulir, serta menjaga akuntabilitas perubahan nilai dan SK.

**Konsekuensi (*Consequences*)**
- **Dampak positif:** Proses penilaian lebih presisi, tahan gangguan koneksi, dan seluruh riwayat perubahan dapat ditelusuri.
- **Dampak negatif dan *trade-off*:** Terdapat satu langkah konfirmasi tambahan sebelum pengiriman nilai, pengelolaan versi draf untuk mencegah konflik dua tab/perangkat, serta kebutuhan alur buka-kunci/revisi yang teraudit untuk nilai yang sudah terkunci.

**Rujukan (*References*)**  
`UC-04`, `QA-02`, `QA-05`, `CON-02`, `CRN-03`; Iterasi 3; `R-MHS-02`, `R-PENG-01`; melanjutkan ADR 002 pada laporan UTS (PDF): JWT + RBAC.

---

## A.4 ADR-004: Deteksi Konflik Jadwal, *Change Request*, dan *Rule Catalog*
- **Status:** Diusulkan, menunggu validasi `STK-02`/`STK-03`
- **Tanggal:** 2026-12-26
- **Pengambil Keputusan:** Kelompok I-04
- **Berkas:** `ADR-projek-final/ADR-004.md`

**Konteks (*Context*)**  
Jadwal menguji sering mengalami bentrok dengan jadwal mengajar, pergantian penguji masih dilakukan secara manual, kesesuaian bidang ilmu menghambat penerbitan SK pembimbing, dan aturan akademik antar-semester dapat berubah.

**Alternatif (*Alternatives*)**
- Melakukan pemeriksaan jadwal secara manual setelah publikasi atau menggunakan deteksi bentrok otomatis.
- Menetapkan aturan kuota, bidang ilmu, dan kode pengajuan secara *hardcode* atau menyimpannya sebagai parameter di basis data.

**Keputusan (*Decision*)**  
Menerapkan deteksi *time-slot* otomatis sebelum publikasi jadwal, *workflow* pergantian penguji berbasis status (dengan SK lama tetap aktif hingga persetujuan final), serta *rule catalog* berbasis basis data yang dipisahkan dari kode inti melalui *Strategy Pattern*.

**Rasional (*Rationale*)**  
Pendekatan ini memungkinkan bentrok jadwal diketahui lebih awal, menjaga riwayat pergantian penguji tetap rapi, dan memungkinkan parameter aturan akademik diperbarui tanpa harus merilis ulang kode inti.

**Konsekuensi (*Consequences*)**
- **Dampak positif:** Riwayat pergantian penguji terekam jelas dan sistem fleksibel menyesuaikan hasil wawancara susulan Ketua Prodi/Staf Akademik (`CON-04`).
- **Dampak negatif dan *trade-off*:** Sistem bergantung pada ketersediaan dan kesegaran data jadwal mengajar dari *SIMProdi*. Perubahan konfigurasi aturan juga memerlukan validasi rentang nilai, pencatatan versi, dan audit.

**Rujukan (*References*)**  
`UC-03`, `QA-04`, `QA-06`, `CON-04`, `CRN-04`; Iterasi 4; `R-PENG-01`, `R-PEMB-01`, `R-MHS-02`.
