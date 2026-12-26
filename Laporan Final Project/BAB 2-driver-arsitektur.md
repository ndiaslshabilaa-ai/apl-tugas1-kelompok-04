# BAB II. DRIVER ARSITEKTUR (LANGKAH 1 ADD 3.0)

> **Acuan:** Langkah 1 ADD 3.0 — Identifikasi *Architecturally Significant Requirements* (ASR) berdasarkan bukti wawancara langsung Kelompok I-04 (`R-MHS-01`, `R-MHS-02`, `R-PENG-01`, `R-PEMB-01`) serta pembedaan tegas antara fakta lapangan, asumsi perancangan, dan target desain.

---

## 2.1 Kebutuhan Fungsional Utama (*Use Case*)

Tidak seluruh fungsi pada Layanan Tugas Akhir memengaruhi struktur arsitektur secara signifikan. Pada bagian ini dipilih empat *use case* inti yang paling berdampak pada integrasi lintas layanan, alur *state* persetujuan, kontrol akses, dan ketahanan pemrosesan asinkron.

| ID | *Use Case* Utama | Aktor Utama | Alasan Pemilihan & Dampak Arsitektural | Rujukan Bukti |
| :--- | :--- | :--- | :--- | :--- |
| **UC-01** | Mengajukan Judul, Validasi Bidang Ilmu/Kuota & Penetapan Pembimbing (*Mobile Approval*) | Mahasiswa, Dosen Pembimbing, Ketua Prodi | Memerlukan validasi kesesuaian bidang ilmu dan kuota aktif, alur status persetujuan (terima/tolak) beserta akses kerangka pikir secara cepat dari perangkat *mobile*, serta manajemen penerbitan/perubahan SK. | `R-MHS-01`, `R-MHS-02`, `R-PEMB-01` |
| **UC-02** | Mengelola Repositori Draf, Riwayat Revisi & *Logbook* Bimbingan Terpusat | Mahasiswa, Dosen Pembimbing | Memerlukan penyimpanan dokumen terpusat (menggantikan alur manual via WhatsApp), mekanisme *auto-save* formulir/draf untuk mencegah *timeout*, pelacakan versi revisi, dan persetujuan *logbook* digital. | `R-MHS-02`, `R-PEMB-01` |
| **UC-03** | Mengakses Dokumen Ujian/BA & Mengelola Jadwal serta Pergantian Penguji | Dosen Penguji, Staf Akademik, Ketua Prodi | Memerlukan integrasi langsung repositori berkas tugas akhir/Berita Acara (BA) pada modul ujian, deteksi benturan jadwal mengajar–menguji, dan alur permintaan/persetujuan pergantian penguji di dalam sistem. | `R-PENG-01` |
| **UC-04** | Memvalidasi Kontrol Nilai, Konfirmasi (*Pre-Submit Approval*) & Mencatat Audit Nilai | Dosen Penguji, Staf Akademik | Memerlukan kontrol input nilai yang presisi (tidak mudah bergeser seperti *range slider*), *preserve formatting* catatan revisi lintas tampilan, dialog konfirmasi sebelum *submit*, serta *audit trail* perubahan nilai. | `R-PENG-01` |

---

## 2.2 Skenario Atribut Kualitas (ISO/IEC 25010)

Skenario atribut kualitas disusun dengan format **enam bagian** (Sumber, Stimulus, Artefak, Lingkungan, Respons, dan Ukuran Respons)[cite: 1]. Seluruh angka ambang batas pada bagian *Ukuran Respons* merupakan **target desain / asumsi perancangan** (bukan hasil pengukuran aktual sistem berjalan) dan akan diverifikasi melalui penalaran desain maupun pengujian prototipe pada tahap evaluasi.

### QA-01 — *Functional Suitability & Interoperability* (Integrasi Dokumen & Format Komentar)
| Komponen | Deskripsi |
| :--- | :--- |
| **Sumber** | Dosen penguji (`R-PENG-01`), dosen pembimbing (`R-PEMB-01`), dan mahasiswa (`R-MHS-02`). |
| **Stimulus** | Penguji membuka draf/berkas pendukung serta Berita Acara (BA) sebelum sidang, lalu menyimpan catatan revisi berformat (paragraf/baris baru/poin) untuk dibaca mahasiswa. |
| **Artefak** | Layanan *Assignment & Assessment* (modul repositori dokumen, BA, dan layanan komentar revisi). |
| **Lingkungan** | Operasi normal selama periode bimbingan dan pelaksanaan seminar/sidang aktif. |
| **Respons** | Sistem menyajikan berkas secara langsung di dalam antarmuka ujian/bimbingan tanpa jalur *chat* luar, serta mempertahankan struktur pemformatan teks komentar saat ditampilkan pada sisi mahasiswa. |
| **Ukuran Respons** | **Target desain:** 100% berkas sidang/BA dapat diakses melalui repositori terintegrasi sistem; struktur baris/enter/poin komentar tetap terjaga identik (0 kehilangan format *line-break*) pada antarmuka mahasiswa. |

### QA-02 — *Usability & Operability* (*Auto-Save* Draf, Kontrol Nilai Presisi & *Pre-Submit Approval*)
| Komponen | Deskripsi |
| :--- | :--- |
| **Sumber** | Dosen penguji (`R-PENG-01`) dan mahasiswa tingkat akhir (`R-MHS-02`). |
| **Stimulus** | Mahasiswa mengisi formulir pengajuan/draf pada jaringan tidak stabil, atau dosen penguji memasukkan skor rubrik dan menekan tombol kirim nilai. |
| **Artefak** | Antarmuka web/*mobile* formulir pengajuan dan modul input penilaian ujian. |
| **Lingkungan** | Kondisi koneksi jaringan fluktuatif atau sesi kerja penguji yang tergesa-gesa saat sidang. |
| **Respons** | Sistem menyimpan draf sementara secara otomatis (*auto-save*), mengganti/mengunci kontrol input nilai agar tidak mudah bergeser tidak sengaja, dan memunculkan dialog konfirmasi (*pre-submit approval*) sebelum nilai dikunci. |
| **Ukuran Respons** | **Target desain:** *Auto-save* berjalan setiap ≤ 30 detik tanpa kehilangan input ketika *reconnect*; 100% aksi *submit* nilai melewati layar konfirmasi eksplisit yang menampilkan ringkasan skor sebelum disimpan. |

### QA-03 — *Performance Efficiency* (Ketahanan Puncak Pendaftaran & Unggah Dokumen)
| Komponen | Deskripsi |
| :--- | :--- |
| **Sumber** | Beban puncak akademik (asumsi proyek lanjutan UTS) serta kendala jaringan/ukuran berkas (`R-MHS-01`, `R-MHS-02`). |
| **Stimulus** | Mahasiswa secara serentak mengakses formulir pendaftaran seminar/sidang dan mengunggah draf dokumen (PDF/Word) menjelang batas waktu penutupan. |
| **Artefak** | *API Gateway*, layanan pendaftaran, antrean pemrosesan dokumen, dan *object storage*. |
| **Lingkungan** | Periode puncak (*peak hours* pendaftaran akademik per semester). |
| **Respons** | Sistem memisahkan penerimaan metadata pendaftaran dari pemrosesan/penyimpanan berkas berat secara asinkron, serta memberikan umpan balik status unggah yang jelas. |
| **Ukuran Respons** | **Target desain:** Latensi respons awal API metadata p95 ≤ 2 detik pada beban simulasi puncak (asumsi desain yang wajib diuji pada prototipe) dengan tingkat kegagalan unggah berkas tervalidasi < 1%. |

### QA-04 — *Reliability & Fault Tolerance* (Konsistensi *Workflow* Jadwal & Transisi Status)
| Komponen | Deskripsi |
| :--- | :--- |
| **Sumber** | Dosen penguji (`R-PENG-01`) dan dosen pembimbing (`R-PEMB-01`). |
| **Stimulus** | Terjadi bentrokan jadwal menguji dengan jadwal mengajar/rapat, pengajuan pergantian penguji, atau gangguan parsial ketika notifikasi perubahan jadwal/SK dikirim. |
| **Artefak** | Layanan penjadwalan, *workflow engine* pergantian penguji/SK, basis data transaksi, dan layanan notifikasi. |
| **Lingkungan** | Masa puncak ujian dengan perubahan jadwal dinamis. |
| **Respons** | Sistem mendeteksi dan menandai potensi konflik jadwal secara atomik, menyimpan status permintaan pergantian tanpa mengubah SK lama sebelum disetujui, serta melakukan *retry* aman pada notifikasi. |
| **Ukuran Respons** | **Target desain:** 0 duplikasi transaksi nilai atau SK akibat *retry*; pemulihan/pengiriman ulang notifikasi perubahan jadwal ≤ 60 detik. |

### QA-05 — *Security & Auditability* (Kontrol Akses Berbasis Peran & Jejak Audit Nilai/SK)
| Komponen | Deskripsi |
| :--- | :--- |
| **Sumber** | Kebutuhan tata kelola akademik dan akuntabilitas penilaian (`R-PENG-01`, `R-PEMB-01`). |
| **Stimulus** | Pengguna mencoba membuka berkas tugas akhir mahasiswa di luar hak bimbingan/ujiannya, mengubah SK tanpa wewenang, atau menyunting nilai pasca-*submit*. |
| **Artefak** | Lapisan autentikasi/otorisasi (*RBAC*), *endpoint* repositori dokumen, dan tabel *immutable audit log*. |
| **Lingkungan** | Akses lintas peran melalui web maupun perangkat *mobile*. |
| **Respons** | Sistem menolak akses tidak sah, mencatat seluruh percobaan akses serta riwayat perubahan nilai (identitas pengubah, *timestamp*, nilai lama, nilai baru, alasan), dan membatasi suntingan sesuai aturan peran. |
| **Ukuran Respons** | **Target desain:** 100% akses tidak sah ditolak (HTTP `401`/`403`) dan 100% aksi *submit*/perubahan nilai maupun SK terekam lengkap pada *audit log*. |

### QA-06 — *Maintainability & Modifiability* (Isolasi Aturan Akademik, Kode & Template)
| Komponen | Deskripsi |
| :--- | :--- |
| **Sumber** | Perubahan berkala template/aturan prodi (`R-MHS-02`, `R-PEMB-01`) dan kebutuhan pemeliharaan *brownfield*. |
| **Stimulus** | Program studi memperbarui daftar template dokumen resmi, format kode pengajuan, batas kuota bimbingan, atau pemetaan bidang ilmu dosen. |
| **Artefak** | Modul katalog template, mesin aturan validasi (*validation rules*), dan konfigurasi admin. |
| **Lingkungan** | Pemeliharaan antar-semester tanpa menghentikan layanan akademik utama. |
| **Respons** | Perubahan parameter dan aturan dilakukan melalui konfigurasi/modul terisolasi tanpa memodifikasi kode alur inti penilaian maupun penjadwalan. |
| **Ukuran Respons** | **Target desain:** Pembaruan template, kode pengajuan, atau parameter aturan dapat diterapkan dan diverifikasi dalam ≤ 1 hari kerja siklus rilis internal tanpa *downtime* layanan utama. |

---

## 2.3 *Utility Tree*

*Utility Tree* memetakan hierarki dari atribut kualitas ISO/IEC 25010 menuju penyempurnaan spesifik dan skenario `QA-xx`. Setiap skenario dinilai berdasarkan **Kepentingan Bisnis** dan **Kesulitan Teknis** dengan skala **H** (*High*), **M** (*Medium*), dan **L** (*Low*). Pasangan **(H, H)** dan **(H, M)** ditetapkan sebagai *Architecturally Significant Requirements* (ASR) utama pada iterasi ADD 3.0[cite: 1].

![Utility Tree Subsistem Assignment & Assessment](../diagrams/exports/02-utility-tree.png)

*(Catatan: File sumber PlantUML disimpan di `diagrams/src/02-utility-tree.puml` dan hasil ekspor gambar di `diagrams/exports/02-utility-tree.png`.)*

**Alasan Penetapan Prioritas:**
- **QA-01 (H, H) dan QA-03 (H, H):** Menjadi ASR tertinggi karena fragmentasi dokumen/komentar (`R-PENG-01`, `R-PEMB-01`) serta risiko bottleneck pendaftaran/unggah berkas langsung memengaruhi kelancaran proses kelulusan mahasiswa dan memicu beban kerja manual berulang.
- **QA-01 (H, M), QA-02 (H, M), dan QA-05 (H, M):** Diprioritaskan pada lapisan kedua karena berdampak langsung pada akurasi penilaian, pencegahan kehilangan draf akibat *timeout*, serta akuntabilitas data akademik (RBAC dan *audit log*).
- **QA-02 (H, L), QA-04 (M, M), dan QA-06 (M, M):** Tetap dirancang sebagai bagian dari kualitas antarmuka dan keberlanjutan *brownfield*, dengan tingkat kesulitan implementasi relatif terukur menggunakan komponen/pola standar.

---

## 2.4 Kendala (*Constraints*)

Kendala merupakan batasan tetap yang membatasi ruang pilihan arsitektur dan harus dibedakan dari preferensi fitur:

| ID | Kendala | Sumber / Konteks | Dampak pada Arsitektur |
| :--- | :--- | :--- | :--- |
| **CON-01** | Kompatibilitas *brownfield* dengan ekosistem *Smart Campus* / *SIMProdi* UMI | Kelanjutan proyek UTS & sistem berjalan (`tesis app`) | Mengharuskan penggunaan adaptor integrasi/API dan migrasi bertahap, bukan penggantian total (*big-bang rewrite*). |
| **CON-02** | Kepatuhan peran akademik, anonimisasi data, dan jejak audit | Kebijakan tata kelola kampus & ketentuan laporan | Mewajibkan pemisahan hak akses tegas (RBAC) serta *audit log* yang tidak memaparkan data pribadi mentah tanpa hak. |
| **CON-03** | Keterbatasan anggaran & kapasitas operasional tim TI kampus | Konteks infrastruktur perguruan tinggi | Memilih layanan *cloud*/penyimpanan yang proporsional untuk skala fakultas/prodi dan menghindari arsitektur *over-engineered*. |
| **CON-04** | Keterbatasan cakupan wawancara awal (Staf & Kaprodi belum terwawancara) | Pelaksanaan bukti lapangan Kelompok I-04 | Mewajibkan pelabelan jujur atas asumsi/triangulasi pra-validasi dan menyediakan mekanisme konfigurasi fleksibel saat aturan final diverifikasi. |

---

## 2.5 *Concern* Teknis & Operasional

*Concern* mencakup aspek lintas-modul dan kebutuhan internal yang memengaruhi keterpeliharaan serta kualitas implementasi:

| ID | *Concern* | Deskripsi | Kaitan *Driver* |
| :--- | :--- | :--- | :--- |
| **CRN-01** | *Observability & Error Handling* | Pencatatan *error*, *correlation ID* pada tiap transaksi unggah/penilaian, dan log diagnostik agar tim TI mudah melacak gangguan. | `QA-03`, `QA-04`, `CON-03` |
| **CRN-02** | Konsistensi Kontrak Data & *Rich Text* | Standarisasi skema JSON dan sanitasi HTML/Markdown aman agar format baris komentar revisi konsisten antara klien web dan *mobile*. | `QA-01`, `QA-02`, `CON-01` |
| **CRN-03** | *Idempotency & Retry Safety* | Penerapan *idempotency key* untuk mencegah duplikasi pengajuan judul, SK, maupun *submit* nilai saat terjadi klik ganda atau *retry* jaringan. | `QA-02`, `QA-03`, `QA-04`, `QA-05` |
| **CRN-04** | Manajemen Katalog Template & Aturan | Pemusatan template dokumen resmi, kode pengajuan, dan parameter kuota pada satu sumber kebenaran agar tidak tersebar di portal berbeda. | `QA-06`, `CON-01` |

---

## 2.6 Daftar *Driver* Awal (*Baseline* Iterasi ADD 3.0)

Tabel berikut menjadi dasar pelacakan perubahan status *driver* dari satu iterasi ke iterasi berikutnya pada **BAB III**:

| ID | Kategori | Ringkasan *Driver* | Prioritas Awal | Status Awal |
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
