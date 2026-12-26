# BAB III. ITERASI ADD 3.0

> **Acuan:** Langkah 2–7 *Attribute-Driven Design* (ADD) 3.0 — Perancangan ulang arsitektur *brownfield* subsistem *Assignment & Assessment* (Layanan Tugas Akhir UMI) secara bertahap berdasarkan *driver* prioritas pada BAB II.

---

## 3.1 Peta Iterasi

Perancangan dibagi ke dalam **4 iterasi** agar keputusan besar pada tingkat struktur keseluruhan diputuskan lebih dulu sebelum menyempurnakan integrasi dokumen, keandalan antarmuka/penilaian, serta penjadwalan dan keamanan operasional[cite: 1].

| Iterasi | Tujuan Utama Iterasi | *Driver* Target | Elemen Arsitektur Utama | Keluaran / Artefak |
| :--- | :--- | :--- | :--- | :--- |
| **Iterasi 1** | Menetapkan struktur sistem *brownfield* secara keseluruhan dan ketahanan beban puncak unggah/pendaftaran. | `QA-03`, `CON-01`, `CON-03`, `CRN-01` | *API Gateway*, *Modular Monolith Core*, *Adaptor SIMProdi*, *Async Queue & Object Storage* | Gaya arsitektur utama, kontrak batas sistem, `ADR-001` |
| **Iterasi 2** | Memusatkan repositori draf/revisi, BA, *logbook* digital, dan konsistensi format komentar lintas peran. | `UC-01`, `UC-02`, `QA-01`, `CRN-02`, `CRN-04` | *Document & Revision Service*, *Logbook Module*, *Rich Text Sanitizer*, *Template Catalog* | Kontrak metadata berkas & *rich text*, alur *mobile approval*, `ADR-002` |
| **Iterasi 3** | Menjamin keandalan input (*auto-save*), kontrol nilai presisi, *pre-submit approval*, dan *audit log*. | `UC-04`, `QA-02`, `QA-05`, `CRN-03` | *Assessment & Grading Module*, *Pre-Submit Gate*, *RBAC Guard*, *Immutable Audit Log* | Skema *state* nilai, *idempotency key*, matriks RBAC, `ADR-003` |
| **Iterasi 4** | Menangani konflik jadwal, pergantian penguji/SK, serta isolasi aturan akademik antar-semester. | `UC-03`, `QA-04`, `QA-06`, `CON-04` | *Scheduling & Conflict Engine*, *Workflow Change Request*, *Validation Rule Engine* | Kontrak deteksi bentrok jadwal, aturan bidang ilmu/kuota, status akhir *driver* |

---

## 3.2 Catatan Setiap Iterasi

### Iterasi 1 — Struktur Keseluruhan *Brownfield* & Ketahanan Beban Puncak

* **Langkah 2 (Tujuan & *Driver*):** Menetapkan gaya arsitektur utama yang kompatibel dengan sistem *SIMProdi* / *tesis app* yang sedang berjalan (`CON-01`), proporsional terhadap anggaran/kapasitas TI kampus (`CON-03`), serta mampu menyerap lonjakan pendaftaran dan unggah dokumen secara asinkron (`QA-03`, `CRN-01`).
* **Langkah 3 (Elemen yang Dipilih):** Keseluruhan subsistem *Assignment & Assessment*, batas integrasi ke *SIMProdi*, jalur *API Gateway*, pemrosesan antrean (*message queue/worker*), dan penyimpanan objek (*object storage*).
* **Langkah 4 (Perbandingan Konsep — Minimal 2 Alternatif per *Driver*):**

| *Driver* | Alternatif Konsep | Kelebihan (+) | Kekurangan (−) | Pilihan & Rasional |
| :--- | :--- | :--- | :--- | :--- |
| **`CON-01`, `CON-03` (Gaya Arsitektur)** | **A.** *Microservices* penuh (tiap modul *deploy* terpisah) | Skala sangat fleksibel per layanan; isolasi kegagalan tinggi. | Kompleksitas operasi tinggi, *overhead* jaringan/DevOps besar, melebihi kapasitas TI kampus (`CON-03`). | **Dipilih: B (*Modular Monolith* + *Adapter Layer*)**. Seimbang untuk skala *brownfield* prodi/fakultas, mudah dipelihara tim kecil, dan tetap membuka jalur pemisahan layanan di masa depan. |
| | **B.** *Modular Monolith* + *Anti-Corruption Layer (Adapter)* ke *SIMProdi* | Batas modul tegas dalam satu unit *deploy*; transaksi DB lokal sederhana; migrasi bertahap aman. | Skalabilitas horizontal masih per aplikasi (bukan per modul kecil). | |
| **`QA-03` (Unggah & Pendaftaran Puncak)** | **A.** Unggah & pemrosesan sinkron langsung melalui *app server* | Alur kode sederhana, tidak perlu *broker*/antrean tambahan. | Rawan *timeout* dan memblokir *thread* server saat mahasiswa serentak mengunggah PDF/Word. | **Dipilih: B (*Presigned URL Object Storage* + *Async Queue*)**. Memisahkan beban unggah berkas berat dari server aplikasi sehingga latensi metadata tetap rendah (target p95 ≤ 2 detik). |
| | **B.** *Direct upload* ke *Object Storage* (*presigned URL*) + *Async Queue/Worker* untuk validasi & notifikasi | Mengurangi beban server inti; mendukung *retry* aman dan status proses yang jelas (`CRN-01`). | Perlu mekanisme status asinkron dan pemantauan antrean. | |

* **Langkah 5 (Instansiasi Elemen & Kontrak):**
  * `API Gateway`: *Routing*, TLS, *rate limiting*, injeksi *correlation ID* (`CRN-01`).
  * `Core Backend (Modular Monolith)`: Mengatur domain Pengajuan, Bimbingan, Dokumen, Penilaian, Penjadwalan, dan Aturan Akademik.
  * `SIMProdi Adapter`: *REST/JSON wrapper* untuk sinkronisasi SK, status mahasiswa, dan data dosen eksisting.
  * `Object Storage & Queue Worker`: Menyimpan draf/BA/SK via *presigned URL* dan memproses validasi ukuran/format serta notifikasi secara asinkron.
* **Langkah 6 (Sketsa *Views* & Keputusan):** Dicatat pada **`ADR-001`** (*Pemilihan Modular Monolith dengan Anti-Corruption Layer dan Pemrosesan Unggah Asinkron*) serta divisualisasikan pada **BAB IV** (*Context Diagram*, *Component Diagram*, dan *Deployment View*).
* **Langkah 7 (Tinjauan):**
  * *Status driver:* `QA-03`, `CON-01`, `CON-03`, `CRN-01` → **Sebagian Ditangani** (arsitektur siap; angka latensi p95 ≤ 2 detik tetap berupa **target desain** yang memerlukan uji beban prototipe).
  * *Tindak lanjut:* Lanjut ke Iterasi 2 untuk menyatukan repositori draf, revisi, *logbook*, dan format komentar.

---

### Iterasi 2 — Repositori Terpusat, *Logbook* Digital & Konsistensi Format Komentar

* **Langkah 2 (Tujuan & *Driver*):** Menghilangkan fragmentasi dokumen/revisi di luar sistem (WhatsApp/BA terpisah) dengan membangun repositori terpusat (`UC-02`, `QA-01`), mendukung persetujuan *mobile* untuk pengajuan pembimbing (`UC-01`), serta menjamin konsistensi format komentar dan katalog template (`CRN-02`, `CRN-04`).
* **Langkah 3 (Elemen yang Dipilih):** `Document & Revision Module`, `Logbook Service`, `Comment/Rich-Text Formatter`, `Mobile Approval Endpoint`, dan `Template Catalog`.
* **Langkah 4 (Perbandingan Konsep):**

| *Driver* | Alternatif Konsep | Kelebihan (+) | Kekurangan (−) | Pilihan & Rasional |
| :--- | :--- | :--- | :--- | :--- |
| **`QA-01`, `UC-02` (Akses Dokumen & Revisi)** | **A.** Tautan eksternal (*Google Drive*/WhatsApp) ditempel pada formulir | Cepat dibangun tanpa biaya *storage* tambahan. | Tidak terpusat, rawan izin akses rusak, riwayat versi sulit dilacak (*audit* lemah). | **Dipilih: B (*Internal Versioned Document Repository*)**. Memastikan 100% berkas sidang/BA terintegrasi, terkendali RBAC, dan memiliki riwayat revisi per versi. |
| | **B.** Repositori internal berversi (*versioned metadata* di DB + berkas di *Object Storage*) | Terpusat, akses terkontrol RBAC, riwayat revisi jelas untuk pembimbing dan penguji. | Membutuhkan pengelolaan *storage* dan batas ukuran berkas (`PDF` diutamakan). | |
| **`QA-01`, `CRN-02` (Format Komentar Revisi)** | **A.** *Plain text* mentah tanpa normalisasi *newline*/HTML | Penyimpanan sangat sederhana. | Berisiko menghilangkan *enter*/baris baru dan struktur poin di sisi mahasiswa (sesuai keluhan `R-PENG-01`). | **Dipilih: B (Markdown / *Sanitized HTML*)**. Menjaga *line-break*, paragraf, dan poin revisi tetap identik lintas klien web dan *mobile* sekaligus aman dari XSS. |
| | **B.** Skema *structured text* (Markdown atau *sanitized HTML*) dengan *renderer* seragam | Menjaga *line-break*, poin, dan paragraf secara konsisten di web/*mobile* tanpa celah skrip. | Memerlukan pustaka *sanitizer* pada *backend* dan *frontend*. | |

* **Langkah 5 (Instansiasi Elemen & Kontrak):**
  * `Document & Revision Module`: Operasi `requestUploadUrl()`, `confirmUpload(versionTag)`, `getAuthorizedDownloadUrl(docId)`.
  * `Logbook Service`: Operasi `addEntry()`, `approveLogbook(entryId, note)` untuk menggantikan paraf manual.
  * `Mobile Approval View/API`: Menyediakan ringkasan judul, kerangka pikir (*read-only preview*), serta tombol aksi cepat `TERIMA` / `TOLAK` (`R-PEMB-01`).
  * `Template Catalog`: Menyimpan satu daftar resmi template FIKOM/prodi dan kode pengajuan (`R-MHS-02`, `CRN-04`).
* **Langkah 6 (Sketsa *Views* & Keputusan):** Dicatat pada **`ADR-002`** (*Repositori Dokumen Berversi Internal dan Standarisasi Komentar Sanitized Rich-Text*).
* **Langkah 7 (Tinjauan):**
  * *Status driver:* `UC-01`, `UC-02`, `QA-01`, `CRN-02`, `CRN-04` → **Sebagian Ditangani** (menunggu integrasi RBAC dan *audit log* pada Iterasi 3).
  * *Risiko tersisa:* Ketergantungan ukuran berkas pada koneksi mahasiswa (`R-MHS-01`); dimitigasi dengan validasi ukuran maksimum dan anjuran format PDF di UI.

---

### Iterasi 3 — Keandalan Input (*Auto-Save*), Kontrol Nilai Presisi & *Audit Trail*

* **Langkah 2 (Tujuan & *Driver*):** Mencegah kehilangan isian formulir saat jaringan terputus (*auto-save*), mengganti kontrol nilai sensitif dengan input presisi disertai konfirmasi *pre-submit* (`UC-04`, `QA-02`), mencegah duplikasi transaksi (`CRN-03`), serta mengunci otorisasi dan jejak perubahan nilai/SK (`QA-05`).
* **Langkah 3 (Elemen yang Dipilih):** `Draft Auto-Save Client/API`, `Assessment & Grading Module`, `Pre-Submit Approval Gate`, `RBAC Policy Guard`, dan `Immutable Audit Log`.
* **Langkah 4 (Perbandingan Konsep):**

| *Driver* | Alternatif Konsep | Kelebihan (+) | Kekurangan (−) | Pilihan & Rasional |
| :--- | :--- | :--- | :--- | :--- |
| **`QA-02` (*Auto-Save* Draf & Input)** | **A.** Hanya *localStorage* di peramban pengguna | Tidak membebani *server*/API. | Data hilang bila pengguna ganti perangkat atau *clear cache*. | **Dipilih: B (Hibrida: *Local* + *Server Sync*)**. Memastikan draf aman walau jaringan putus sementara maupun saat berpindah perangkat (target ≤ 30 detik). |
| | **B.** Hibrida: *local draft cache* + *periodic server sync* setiap ≤ 30 detik (*debounce*) | Tahan *timeout*/jaringan fluktuatif sekaligus tersinkron antar-perangkat. | Memerlukan manajemen versi draf dan *idempotency key* (`CRN-03`). | |
| **`QA-02`, `UC-04` (Kontrol Nilai & Konfirmasi)** | **A.** *Range slider* dengan penyimpanan langsung saat berubah | Interaksi cepat di layar sentuh. | Terlalu sensitif dan rawan bergeser tanpa disadari (`R-PENG-01`). | **Dipilih: B (*Numeric Input* + *Pre-Submit Modal*)**. Menjamin presisi skor, mencegah klik ganda dengan *idempotency key*, dan memenuhi kebutuhan *approval* sebelum *submit*. |
| | **B.** *Numeric input* bervalidasi (0–100) + layar konfirmasi ringkasan (*pre-submit approval*) sebelum *lock* | Presisi tinggi, mencegah *submit* tidak sengaja, dan jelas bagi penguji. | Menambah satu klik konfirmasi sebelum nilai terkunci. | |

* **Langkah 5 (Instansiasi Elemen & Kontrak):**
  * `Assessment & Grading Module`: Operasi `saveDraftScore()`, `previewSubmission()`, `commitScore(idempotencyKey)`.
  * `RBAC Policy Guard`: Memvalidasi peran (`MAHASISWA`, `PEMBIMBING`, `PENGUJI`, `KAPRODI`, `STAF`, `ADMIN`) terhadap kepemilikan berkas/nilai (`HTTP 401/403`).
  * `Immutable Audit Log`: Menyimpan *event* `actorId`, `role`, `entityType`, `oldValue`, `newValue`, `timestamp`, `reason`, tanpa mengizinkan operasi `UPDATE/DELETE`.
* **Langkah 6 (Sketsa *Views* & Keputusan):** Dicatat pada **`ADR-003`** (*Kontrol Penilaian Presisi dengan Pre-Submit Approval, Idempotency Key, dan Immutable Audit Log*) dan dirinci pada *Sequence* & *State Machine Diagram* di BAB IV.
* **Langkah 7 (Tinjauan):**
  * *Status driver:* `UC-04`, `QA-02`, `QA-05`, `CRN-03` → **Selesai Dirancang** (perlu verifikasi *edge case* pada evaluasi ATAM/SAAM BAB V).

---

### Iterasi 4 — Konflik Jadwal, Pergantian Penguji/SK & Isolasi Aturan Akademik

* **Langkah 2 (Tujuan & *Driver*):** Mengurangi bentrokan jadwal mengajar–menguji dan merapikan alur pergantian penguji/SK di dalam sistem (`UC-03`, `QA-04`), sekaligus mengisolasi perubahan aturan bidang ilmu, kuota, kode pengajuan, dan template antar-semester (`QA-06`, `CON-04`).
* **Langkah 3 (Elemen yang Dipilih):** `Scheduling & Conflict Detector`, `Change Request Workflow`, dan `Configurable Rule Engine`.
* **Langkah 4 (Perbandingan Konsep):**

| *Driver* | Alternatif Konsep | Kelebihan (+) | Kekurangan (−) | Pilihan & Rasional |
| :--- | :--- | :--- | :--- | :--- |
| **`QA-04`, `UC-03` (Konflik Jadwal & Pergantian)** | **A.** Validasi manual oleh staf setelah jadwal diumumkan | Tidak membutuhkan integrasi jadwal mengajar. | Bentrokan tetap sering terjadi (`R-PENG-01`) dan pergantian penguji lambat. | **Dipilih: B (*Automated Conflict Check* + *Workflow*).** Mengurangi bentrokan sejak pembuatan jadwal dan menjaga jejak audit saat pergantian penguji/SK. |
| | **B.** Deteksi konflik otomatis (*time-slot check* terhadap beban mengajar/menguji) + alur *Change Request* berstatus | Mencegah bentrok sebelum terbit dan mencatat riwayat pergantian secara transparan. | Memerlukan data slot jadwal dosen yang sinkron dari *SIMProdi*. | |
| **`QA-06` (Aturan Bidang Ilmu, Kuota & Kode)** | **A.** Aturan di-*hardcode* pada *source code* layanan | Eksekusi sangat cepat, tidak perlu tabel aturan. | Setiap perubahan kuota/template/kode memaksa rilis kode ulang dan rawan *downtime*. | **Dipilih: B (*Database-driven Rule & Catalog*).** Memungkinkan penyesuaian cepat saat aturan prodi diperbarui atau saat hasil wawancara susulan `STK-02`/`STK-03` masuk (`CON-04`). |
| | **B.** Parameter konfigurasi berbasis basis data (*Rule & Template Catalog*) yang dikelola *Admin/Prodi* | Fleksibel antar-semester (target ≤ 1 hari kerja) tanpa mengubah kode inti. | Perlu antarmuka admin dan validasi skema konfigurasi. | |

* **Langkah 5 (Instansiasi Elemen & Kontrak):**
  * `Scheduling & Conflict Detector`: Operasi `checkConflicts(dosenIds, timeSlot, roomId)` sebelum jadwal disimpan.
  * `Change Request Workflow`: Status `DIAJUKAN` → `MENUNGGU_PRODI` → `DISETUJUI` / `DITOLAK` (SK lama tetap aktif hingga status `DISETUJUI`).
  * `Configurable Rule Engine`: Menyimpan parameter `maxKuotaPembimbing`, `mappingBidangIlmu`, dan `formatKodePengajuan`.
* **Langkah 6 (Sketsa *Views* & Keputusan):** Keputusan diintegrasikan pada *Activity Diagram*, *State Machine*, dan *Component View* di BAB IV.
* **Langkah 7 (Tinjauan & Status Akhir *Driver*):**
  * `QA-04`, `QA-06`, `UC-03`, `CON-04` → **Selesai Dirancang** (keterbatasan data jadwal mengajar riil dan belum terwawancarainya `STK-02`/`STK-03` dicatat sebagai risiko terbuka untuk diverifikasi pada evaluasi BAB V).

| Ringkasan *Driver* | Iterasi Penangan | Status Akhir Desain |
| :--- | :--- | :--- |
| `QA-03`, `CON-01`, `CON-03`, `CRN-01` | Iterasi 1 | Selesai dirancang (target p95 perlu uji beban) |
| `UC-01`, `UC-02`, `QA-01`, `CRN-02`, `CRN-04` | Iterasi 2 | Selesai dirancang |
| `UC-04`, `QA-02`, `QA-05`, `CRN-03` | Iterasi 3 | Selesai dirancang |
| `UC-03`, `QA-04`, `QA-06`, `CON-04` | Iterasi 4 | Selesai dirancang (menunggu validasi jadwal/staf/prodi) |
