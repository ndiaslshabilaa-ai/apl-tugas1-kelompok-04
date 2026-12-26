# BAB II  /  LANGKAH 1 ADD
## Driver arsitektur

### 2.1 Kebutuhan fungsional utama (Primary Functionality)

| ID | Use case | Deskripsi | Alasan arsitektural |
| :--- | :--- | :--- | :--- |
| **UC-01** | Mengajukan Judul, Validasi Bidang Ilmu/Kuota & *Mobile Approval* | Mahasiswa mengajukan judul; sistem memvalidasi kesesuaian bidang ilmu dan kuota aktif pembimbing; dosen dapat meninjau kerangka pikir dan menekan terima/tolak cepat di perangkat *mobile* hingga penerbitan SK (`R-MHS-01`, `R-MHS-02`, `R-PEMB-01`). | Membutuhkan *workflow state* persetujuan, validasi aturan akademik/kuota, serta antarmuka API ringkas untuk akses *mobile*. |
| **UC-02** | Mengelola Draf, Riwayat Revisi & *Logbook* Terpusat | Mahasiswa mengunggah draf/revisi dan mencatat *logbook* bimbingan; pembimbing memeriksa serta menyetujui di dalam sistem dengan fitur *auto-save* anti-*timeout* (`R-MHS-02`, `R-PEMB-01`). | Menggantikan alur manual via WhatsApp/paraf; memerlukan repositori dokumen berversi, penyimpanan draf berkala, dan pemrosesan unggah asinkron. |
| **UC-03** | Mengakses Dokumen Ujian/BA & Mengelola Jadwal/Pergantian Penguji | Dosen penguji mengakses berkas tugas akhir dan Berita Acara (BA) langsung dari sistem; staf/prodi mengelola jadwal tanpa bentrok serta memproses pergantian penguji (`R-PENG-01`). | Membutuhkan integrasi repositori dokumen ke modul ujian, deteksi konflik *time-slot* otomatis, dan alur *change request* berstatus. |
| **UC-04** | Memvalidasi Kontrol Nilai, *Pre-Submit Approval* & Audit Nilai | Penguji memasukkan nilai dengan kontrol presisi, menulis catatan revisi berformat yang utuh di sisi mahasiswa, mengonfirmasi ringkasan sebelum *submit*, dan sistem mencatat jejak audit (`R-PENG-01`). | Memerlukan validasi input numerik, normalisasi/sanitasi *rich text*, *idempotency key*, RBAC ketat, dan *immutable audit log*. |

---

### 2.2 Skenario atribut kualitas dan utility tree

**ID skenario: QA-01   |   Atribut: *Functional Suitability & Interoperability* (ISO/IEC 25010)   |   Sumber target/asumsi: Wawancara langsung (`R-PENG-01`, `R-PEMB-01`, `R-MHS-02`) — target desain**

| Aspek | Isian |
| :--- | :--- |
| **Sumber** | Dosen penguji (`R-PENG-01`), dosen pembimbing (`R-PEMB-01`), dan mahasiswa tingkat akhir (`R-MHS-02`). |
| **Stimulus** | Penguji membuka berkas tugas akhir/BA sebelum sidang dan menyimpan catatan revisi berformat (baris baru/paragraf/poin) untuk mahasiswa. |
| **Artefak** | Modul repositori dokumen terintegrasi, BA, dan layanan komentar revisi. |
| **Lingkungan** | Operasi normal selama periode bimbingan serta pelaksanaan seminar/sidang aktif. |
| **Respons** | Sistem menyajikan berkas langsung di antarmuka ujian/bimbingan tanpa jalur *chat* luar dan mempertahankan pemformatan teks komentar pada sisi mahasiswa. |
| **Ukuran respons** | 100% berkas sidang/BA dapat diakses melalui repositori sistem; struktur *line-break*/poin komentar terjaga identik (0 kehilangan format) di tampilan mahasiswa (target desain). |

**Metode pengukuran / kondisi pengujian:** Inspeksi skenario *end-to-end* pada prototipe menggunakan berkas PDF contoh dan komentar multi-paragraf/poin lintas klien web dan *mobile*.

---

**ID skenario: QA-02   |   Atribut: *Usability & Operability* (ISO/IEC 25010)   |   Sumber target/asumsi: Wawancara langsung (`R-MHS-02`, `R-PENG-01`) — target desain**

| Aspek | Isian |
| :--- | :--- |
| **Sumber** | Mahasiswa tingkat akhir (`R-MHS-02`) dan dosen penguji (`R-PENG-01`). |
| **Stimulus** | Mahasiswa mengisi formulir pengajuan panjang pada jaringan tidak stabil, atau penguji memasukkan skor rubrik lalu menekan kirim nilai. |
| **Artefak** | Antarmuka web/*mobile* formulir pengajuan draf dan modul input nilai ujian. |
| **Lingkungan** | Koneksi jaringan fluktuatif atau sesi penilaian sidang yang padat. |
| **Respons** | Sistem menyimpan draf sementara otomatis (*auto-save*), memakai kontrol input nilai presisi (bukan *range slider* sensitif), dan menampilkan dialog konfirmasi (*pre-submit approval*) sebelum nilai dikunci. |
| **Ukuran respons** | *Auto-save* setiap ≤ 30 detik tanpa kehilangan input saat *reconnect*; 100% *submit* nilai melewati layar konfirmasi ringkasan skor (target desain). |

**Metode pengukuran / kondisi pengujian:** Simulasi pemutusan jaringan sementara (*offline/throttling*) saat pengisian formulir serta uji alur klik input dan konfirmasi nilai pada prototipe.

---

**ID skenario: QA-03   |   Atribut: *Performance Efficiency* (ISO/IEC 25010)   |   Sumber target/asumsi: Asumsi puncak UTS & keluhan jaringan/ukuran berkas (`R-MHS-01`, `R-MHS-02`) — target desain**

| Aspek | Isian |
| :--- | :--- |
| **Sumber** | Mahasiswa tingkat akhir yang mengakses sistem secara serentak pada jam sibuk pendaftaran. |
| **Stimulus** | Permintaan pendaftaran seminar/sidang dan unggah dokumen PDF/Word secara bersamaan menjelang batas penutupan kuota. |
| **Artefak** | *API Gateway*, layanan pendaftaran, antrean pemrosesan dokumen, dan *object storage*. |
| **Lingkungan** | Beban puncak (*peak hours* pendaftaran akademik per semester). |
| **Respons** | Sistem memisahkan penerimaan metadata pendaftaran dari unggah/validasi berkas berat secara asinkron dan menampilkan status antrean yang jelas. |
| **Ukuran respons** | Latensi respons awal API metadata p95 ≤ 2 detik dengan tingkat kegagalan unggah tervalidasi < 1% (target desain/asumsi uji). |

**Metode pengukuran / kondisi pengujian:** Simulasi uji beban bertahap (*load test* pada prototipe/staging) untuk memisahkan latensi metadata dari unggah *presigned URL*.

---

**ID skenario: QA-04   |   Atribut: *Reliability & Fault Tolerance* (ISO/IEC 25010)   |   Sumber target/asumsi: Wawancara langsung (`R-PENG-01`, `R-PEMB-01`) — target desain**

| Aspek | Isian |
| :--- | :--- |
| **Sumber** | Dosen penguji (`R-PENG-01`) dan dosen pembimbing (`R-PEMB-01`). |
| **Stimulus** | Terjadi bentrok jadwal mengajar–menguji, pengajuan pergantian penguji, atau kegagalan sementara saat pengiriman notifikasi perubahan jadwal/SK. |
| **Artefak** | Layanan penjadwalan, *workflow engine* pergantian penguji/SK, basis data transaksi, dan layanan notifikasi. |
| **Lingkungan** | Periode puncak ujian dengan perubahan jadwal dinamis. |
| **Respons** | Sistem mendeteksi/menandai konflik secara atomik, menahan perubahan SK lama sebelum persetujuan final, dan melakukan *retry* aman pada notifikasi. |
| **Ukuran respons** | 0 transaksi nilai atau SK terduplikasi akibat *retry*; pemulihan pengiriman notifikasi dalam ≤ 60 detik (target desain). |

**Metode pengukuran / kondisi pengujian:** Uji kasus bentrok slot waktu, simulasi *timeout* pada layanan notifikasi, dan pemeriksaan duplikasi data menggunakan *idempotency key*.

---

**ID skenario: QA-05   |   Atribut: *Security & Auditability* (ISO/IEC 25010)   |   Sumber target/asumsi: Kebutuhan tata kelola penilaian & dokumen (`R-PENG-01`, `R-PEMB-01`) — target desain**

| Aspek | Isian |
| :--- | :--- |
| **Sumber** | Pengguna lintas peran (atau pihak tanpa wewenang) pada akses web dan *mobile*. |
| **Stimulus** | Percobaan mengakses berkas mahasiswa lain, mengubah SK di luar kewenangan, atau menyunting nilai pasca-*submit*. |
| **Artefak** | Lapisan autentikasi/otorisasi (*RBAC Guard*), *endpoint* repositori dokumen, dan *immutable audit log*. |
| **Lingkungan** | Operasi normal maupun puncak lintas perangkat. |
| **Respons** | Sistem menolak akses tidak sah, mengunci perubahan nilai pasca-*submit* sesuai aturan peran, dan mencatat identitas/waktu/nilai lama-baru. |
| **Ukuran respons** | 100% akses tidak sah ditolak (HTTP `401`/`403`) dan 100% aksi *submit*/perubahan nilai maupun SK tercatat di *audit log* (target desain). |

**Metode pengukuran / kondisi pengujian:** Pengujian otorisasi negatif berbasis peran (matriks akses per *endpoint*) serta verifikasi kelengkapan baris *audit log* pada setiap transisi nilai/SK.

---

**ID skenario: QA-06   |   Atribut: *Maintainability & Modifiability* (ISO/IEC 25010)   |   Sumber target/asumsi: Temuan template/kode/kuota (`R-MHS-02`, `R-PEMB-01`) & *brownfield* — target desain**

| Aspek | Isian |
| :--- | :--- |
| **Sumber** | Program studi / tim TI pengelola *Smart Campus*. |
| **Stimulus** | Pembaruan daftar template dokumen resmi, format kode pengajuan, batas kuota bimbingan, atau pemetaan bidang ilmu dosen antar-semester. |
| **Artefak** | Modul katalog template, mesin aturan validasi berbasis konfigurasi, dan antarmuka admin. |
| **Lingkungan** | Pemeliharaan antar-semester tanpa menghentikan layanan akademik utama. |
| **Respons** | Perubahan parameter dan aturan dilakukan melalui konfigurasi/modul terisolasi tanpa memodifikasi kode alur inti penilaian dan penjadwalan. |
| **Ukuran respons** | Pembaruan aturan/template tervalidasi dalam ≤ 1 hari kerja siklus rilis internal tanpa *downtime* layanan utama (target asumsi desain). |

**Metode pengukuran / kondisi pengujian:** Walk-through perubahan parameter pada tabel konfigurasi/katalog dan verifikasi tidak ada perubahan pada modul inti penilaian.

---

#### Utility tree

![Diagram Utility Tree](../diagram-projek-final/diagram%20Utility%20Tree.drawio.png)

*Gambar 2.1 Utility Tree Subsistem Assignment & Assessment* • `QA-01`–`QA-06` • Hierarki atribut kualitas ISO/IEC 25010 menuju penyempurnaan dan penentuan ASR utama berdasarkan penilaian Kepentingan Bisnis dan Kesulitan Teknis (`H/M/L`). *(Sumber diagram PlantUML: `diagrams/src/02-utility-tree.puml`.)*

---

# BAB II  /  LANJUTAN
## Prioritas dan daftar driver

### 2.2 Utility tree (prioritas)

| Atribut | Penyempurnaan | ID QA | Penting / sulit | Alasan |
| :--- | :--- | :--- | :--- | :--- |
| *Functional Suitability & Interoperability* | Integrasi repositori dokumen, BA & penilaian | **QA-01** | **H / H** | ASR tertinggi; menutup fragmentasi dokumen/revisi di luar sistem (`R-PENG-01`, `R-PEMB-01`). |
| *Functional Suitability & Interoperability* | Konsistensi format komentar lintas peran | **QA-01** | **H / M** | Menjamin catatan revisi penguji terbaca utuh tanpa kehilangan *line-break* (`R-PENG-01`). |
| *Usability & Operability* | *Auto-save* draf & anti-*timeout* saat input | **QA-02** | **H / M** | Mencegah kehilangan isian saat jaringan fluktuatif (`R-MHS-02`). |
| *Usability & Operability* | Kontrol nilai presisi & *pre-submit approval* | **QA-02** | **H / L** | Mencegah salah geser nilai dan *submit* tanpa konfirmasi (`R-PENG-01`). |
| *Performance Efficiency* | Ketahanan puncak pendaftaran & unggah berkas | **QA-03** | **H / H** | ASR tertinggi; menjaga kestabilan akses metadata saat mahasiswa mengunggah serentak. |
| *Reliability & Fault Tolerance* | Penanganan konflik jadwal & pergantian penguji | **QA-04** | **M / M** | Mengurangi bentrok jadwal mengajar–menguji dan merapikan alur pergantian penguji (`R-PENG-01`). |
| *Security & Auditability* | RBAC/otorisasi dokumen & *immutable audit log* | **QA-05** | **H / M** | Menjaga kerahasiaan berkas dan akuntabilitas perubahan nilai/SK. |
| *Maintainability & Modifiability* | Isolasi aturan validasi, kode & template | **QA-06** | **M / M** | Memudahkan adaptasi template/kode/bidang ilmu antar-semester (`R-MHS-02`, `R-PEMB-01`). |

---

### 2.3 Kendala (Constraints)

| ID | Kendala | Sumber | Dampak desain |
| :--- | :--- | :--- | :--- |
| **CON-01** | Kompatibilitas *brownfield* dengan *Smart Campus* / *SIMProdi* UMI | Kelanjutan proyek UTS & sistem berjalan (`tesis app`) | Mewajibkan lapisan adaptor/API dan migrasi bertahap, bukan penggantian total (*big-bang rewrite*). |
| **CON-02** | Kepatuhan peran akademik, anonimisasi data & jejak audit | Kebijakan tata kelola kampus & ketentuan laporan | Mewajibkan pemisahan hak akses tegas (RBAC) dan *audit log* tanpa mengekspos data pribadi mentah. |
| **CON-03** | Keterbatasan anggaran & kapasitas operasional TI kampus | Konteks infrastruktur perguruan tinggi | Mendorong arsitektur dan layanan *cloud* yang proporsional (hindari *over-engineering*). |
| **CON-04** | Staf administrasi & ketua prodi belum terwawancarai langsung | Pelaksanaan wawancara Kelompok I-04 | Asumsi/triangulasi pra-validasi ditandai jelas dan aturan akademik dibuat dapat dikonfigurasi. |

---

### 2.4 Concern arsitektural

| ID | Concern | Jenis | Catatan |
| :--- | :--- | :--- | :--- |
| **CRN-01** | *Observability & Error Handling* | Operasional / Lintas-modul | Pencatatan *error*, *correlation ID* per transaksi unggah/penilaian, dan diagnostik antrean (`QA-03`, `QA-04`, `CON-03`). |
| **CRN-02** | Konsistensi Kontrak Data & *Rich Text* | Teknis / Integrasi | Standar skema JSON dan sanitasi Markdown/HTML agar komentar revisi identik di web dan *mobile* (`QA-01`, `QA-02`, `CON-01`). |
| **CRN-03** | *Idempotency & Retry Safety* | Teknis / Keandalan | Penggunaan *idempotency key* untuk mencegah duplikasi pengajuan, SK, maupun *submit* nilai (`QA-02`, `QA-03`, `QA-04`, `QA-05`). |
| **CRN-04** | Manajemen Katalog Template & Aturan | Teknis / Pemeliharaan | Pemusatan template resmi FIKOM/prodi, kode pengajuan, dan parameter kuota pada satu katalog (`QA-06`, `CON-01`). |

---

### 2.5 Daftar driver terpilih

| ID | Jenis | Ringkasan | Prioritas | Status |
| :--- | :--- | :--- | :--- | :--- |
| **UC-01** | Fungsional | Pengajuan judul, validasi bidang ilmu/kuota & *mobile approval* | Tinggi | Belum dirancang |
| **UC-02** | Fungsional | Repositori draf, riwayat revisi & *logbook* terpusat | Tinggi | Belum dirancang |
| **UC-03** | Fungsional | Akses dokumen ujian/BA, jadwal & pergantian penguji | Tinggi | Belum dirancang |
| **UC-04** | Fungsional | Validasi kontrol nilai, *pre-submit approval* & audit nilai | Tinggi | Belum dirancang |
| **QA-01** | Kualitas | Integrasi repositori dokumen/BA & format komentar | Sangat Tinggi (H,H / H,M) | Belum dirancang |
| **QA-02** | Kualitas | *Auto-save* draf, kontrol nilai presisi & konfirmasi *submit* | Tinggi (H,M / H,L) | Belum dirancang |
| **QA-03** | Kualitas | Ketahanan puncak pendaftaran & unggah berkas | Sangat Tinggi (H,H) | Belum dirancang |
| **QA-04** | Kualitas | Penanganan konflik jadwal & transisi status aman | Sedang (M,M) | Belum dirancang |
| **QA-05** | Kualitas | RBAC/otorisasi dokumen & *immutable audit log* | Tinggi (H,M) | Belum dirancang |
| **QA-06** | Kualitas | Isolasi aturan akademik, kode & template | Sedang (M,M) | Belum dirancang |
| **CON-01..04** | Kendala | *Brownfield*, tata kelola/audit, biaya TI, celah wawancara | Tetap | Aktif dipantau |
| **CRN-01..04** | *Concern* | *Observability*, *rich text*, *idempotency*, katalog aturan | Menengah–Tinggi | Aktif dipantau |
