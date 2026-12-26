# BAB III Peta dan catatan iterasi

### 3.1 Peta iterasi

| Iterasi | Tujuan | Driver | Elemen | Materi / keluaran |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Menetapkan struktur sistem *brownfield* secara keseluruhan dan ketahanan beban puncak pendaftaran/unggah berkas. | `QA-03`, `CON-01`, `CON-03`, `CRN-01` | *API Gateway*, *Modular Monolith Core*, *SIMProdi Adapter*, *Async Queue & Object Storage* | Gaya arsitektur utama, batas integrasi sistem, sketsa Iterasi 1, `ADR-001` |
| **2** | Memusatkan repositori draf/revisi, Berita Acara (BA), *logbook* digital, dan konsistensi format komentar lintas peran. | `UC-01`, `UC-02`, `QA-01`, `CRN-02`, `CRN-04` | *Document & Revision Module*, *Logbook Service*, *Rich Text Sanitizer*, *Mobile Approval API*, *Template Catalog* | Kontrak metadata berkas & *rich text*, sketsa Iterasi 2, `ADR-002` |
| **3** | Menjamin keandalan input (*auto-save*), kontrol nilai presisi, *pre-submit approval*, RBAC, dan *immutable audit log*. | `UC-04`, `QA-02`, `QA-05`, `CRN-03` | *Draft Auto-Save*, *Assessment & Grading Module*, *Pre-Submit Gate*, *RBAC Policy Guard*, *Immutable Audit Log* | Skema *state* nilai, *idempotency key*, matriks RBAC, sketsa Iterasi 3, `ADR-003` |
| **4** | Menangani konflik jadwal, alur pergantian penguji/SK, serta isolasi aturan akademik antar-semester. | `UC-03`, `QA-04`, `QA-06`, `CON-04` | *Scheduling & Conflict Detector*, *Change Request Workflow*, *Configurable Rule Engine* | Kontrak deteksi bentrok jadwal, aturan bidang ilmu/kuota, sketsa Iterasi 4, status akhir *driver* |

---

### 3.2 Catatan iterasi 1
**Tanggal:** 2026-12-23   |   **Rujukan hasil iterasi sebelumnya:** *Baseline* driver pada BAB II (Langkah 1 ADD)

#### Langkah 2. Tujuan iterasi dan driver terpilih

| Aspek | Isian |
| :--- | :--- |
| **Tujuan iterasi** | Menetapkan gaya arsitektur dasar *brownfield* yang terintegrasi aman dengan *SIMProdi* / *tesis app*, proporsional terhadap kapasitas operasional TI kampus, serta mampu menahan lonjakan unggah berkas dan pendaftaran. |
| **ID driver dan alasan pemilihan** | `QA-03` (H,H — risiko *bottleneck* puncak unggah/pendaftaran), `CON-01` (kompatibilitas *brownfield* dengan *SIMProdi*), `CON-03` (anggaran/kapasitas TI terbatas), dan `CRN-01` (*observability* transaksi/antrean). |

#### Langkah 3. Elemen yang disempurnakan

| Elemen | Kondisi awal / alasan dipilih |
| :--- | :--- |
| Keseluruhan Subsistem *Assignment & Assessment* | Layanan eksisting memiliki fragmentasi antara web *tesis app* dan kanal luar; struktur dasar perlu ditentukan lebih dulu sebelum merinci modul internal. |
| *SIMProdi Adapter* (*Anti-Corruption Layer*) | Diperlukan untuk menjaga kompatibilitas data SK, status mahasiswa, dan dosen tanpa melakukan *big-bang rewrite* (`CON-01`). |
| *API Gateway*, *Queue* & *Object Storage* | Diperlukan untuk memisahkan penerimaan metadata pendaftaran dari pemrosesan berkas berat (`QA-03`). |

#### Langkah 4. Konsep desain dan alternatif

| Driver | Alternatif | Kelebihan | Kekurangan | Pilihan |
| :--- | :--- | :--- | :--- | :--- |
| `CON-01`, `CON-03` | **A.** *Microservices* penuh (tiap modul *deploy* terpisah) | Skala fleksibel per layanan; isolasi kegagalan tinggi. | Kompleksitas DevOps dan *overhead* jaringan tinggi; melampaui kapasitas TI kampus. | Tidak dipilih |
| `CON-01`, `CON-03` | **B.** *Modular Monolith* + *Anti-Corruption Layer* (`SIMProdi Adapter`) | Batas modul tegas dalam satu unit *deploy*; transaksi DB sederhana; migrasi *brownfield* aman. | Skalabilitas horizontal per aplikasi, bukan per modul kecil. | **Dipilih** |
| `QA-03` | **A.** Unggah & validasi berkas sinkron melalui *application server* | Implementasi sederhana tanpa layanan antrean tambahan. | Rawan *timeout* dan memblokir *thread* server saat unggah serentak. | Tidak dipilih |
| `QA-03` | **B.** *Direct upload* ke *Object Storage* (*presigned URL*) + *Async Queue/Worker* | Beban server inti turun drastis; mendukung *retry* aman dan pelacakan status (`CRN-01`). | Perlu mekanisme status asinkron dan pemantauan antrean. | **Dipilih** |

*Rasional pilihan, asumsi, dan dampak terhadap driver lain:* Kombinasi *Modular Monolith*, *Adapter Layer*, dan *presigned URL* + antrean memenuhi batasan `CON-01` dan `CON-03` sekaligus memberi fondasi kuat bagi `QA-03` tanpa menambah beban operasional berlebih. Diasumsikan penyedia *storage* mendukung URL bertanda tangan (*presigned URL*) dan *queue* terkelola sederhana.

#### Langkah 5. Instans elemen, tanggung jawab dan antarmuka

| Elemen | Tanggung jawab | Antarmuka / kontrak |
| :--- | :--- | :--- |
| `API Gateway` | *Routing*, terminasi TLS, *rate limiting*, dan injeksi *correlation ID* (`CRN-01`). | `HTTPS/REST` publik menuju modul inti; header `X-Correlation-Id`. |
| `Core Backend (Modular Monolith)` | Mengoordinasikan domain Pengajuan, Bimbingan, Dokumen, Penilaian, Penjadwalan, dan Aturan Akademik. | *Internal service interfaces* antar-modul dalam satu *process boundary*. |
| `SIMProdi Adapter` | Membungkus integrasi SK, status mahasiswa, dan data dosen dari sistem eksisting. | `REST/JSON` internal (`syncMahasiswa()`, `syncDosen()`, `pushStatusSK()`). |
| `Object Storage & Queue Worker` | Menyimpan draf/BA/SK dan memproses validasi ukuran/format serta notifikasi secara asinkron. | `requestUploadUrl()`, `publishJob(payload)`, `updateJobStatus()`. |

#### Langkah 6. Sketsa view dan keputusan desain

![Diagram Struktur Dasar Modular Monolith & Async Upload](../diagram-projek-final/diagram%20Struktur%20Dasar%20Modular%20Monolith%20%26%20Async%20Upload.drawio.png)

*Gambar 3.1 Sketsa Arsitektur Iterasi 1* • `QA-03`, `CON-01`, `CON-03`, `CRN-01` • Memperlihatkan pemisahan beban unggah via *presigned URL* ke *object storage*, antrean asinkron, dan *adapter* ke *SIMProdi*.

| Keputusan / lokasi | Driver | Rasional / asumsi | ID ADR |
| :--- | :--- | :--- | :--- |
| *Modular Monolith* + *Anti-Corruption Layer* pada *Core Backend* | `CON-01`, `CON-03` | Migrasi *brownfield* realistis untuk tim TI kampus; transaksi lokal tetap sederhana. | `ADR-001` |
| *Presigned URL Object Storage* + *Async Queue/Worker* pada jalur unggah | `QA-03`, `CRN-01` | Menjaga target respons metadata p95 ≤ 2 detik saat lonjakan pendaftaran (perlu uji beban). | `ADR-001` |

#### Langkah 7. Analisis dan tinjauan

| Driver | Status | Bukti / alasan | Risiko / tindak lanjut |
| :--- | :--- | :--- | :--- |
| `QA-03` | Sebagian | Jalur unggah asinkron sudah terpisah dari *core backend*. | Latensi p95 ≤ 2 detik masih berupa target desain; wajib diuji beban pada prototipe. |
| `CON-01`, `CON-03` | Selesai dirancang | *Adapter layer* dan *modular monolith* selaras dengan kondisi *brownfield* dan kapasitas TI. | Pastikan skema API *SIMProdi* terdokumentasi saat integrasi aktual. |
| `CRN-01` | Sebagian | *Correlation ID* ditetapkan di *API Gateway*. | Rinci format *structured logging* dan pemantauan antrean pada BAB IV. |

*Kesimpulan iterasi:* Struktur makro dan jalur unggah telah siap; iterasi berikutnya menyempurnakan repositori dokumen terpusat, *logbook*, *mobile approval*, dan konsistensi format komentar.

---

### 3.2 Catatan iterasi 2
**Tanggal:** 2026-12-25   |   **Rujukan hasil iterasi sebelumnya:** Hasil Iterasi 1 (`ADR-001`, *Modular Monolith* & *Object Storage*)

#### Langkah 2. Tujuan iterasi dan driver terpilih

| Aspek | Isian |
| :--- | :--- |
| **Tujuan iterasi** | Menghilangkan ketergantungan pada WhatsApp/kanal luar untuk draf, revisi, *logbook*, dan Berita Acara (BA), menyediakan *mobile approval* pengajuan pembimbing, serta menjaga konsistensi format komentar dan katalog template. |
| **ID driver dan alasan pemilihan** | `QA-01` (H,H / H,M — integrasi dokumen & format komentar), `UC-01` (pengajuan & *mobile approval*), `UC-02` (repositori draf, revisi & *logbook*), `CRN-02` (*rich text contract*), dan `CRN-04` (katalog template terpusat). |

#### Langkah 3. Elemen yang disempurnakan

| Elemen | Kondisi awal / alasan dipilih |
| :--- | :--- |
| `Document & Revision Module` | Pada sistem berjalan, berkas dan BA masih sering dibagikan lewat *chat* (`R-PENG-01`, `R-PEMB-01`). |
| `Logbook Service` & `Mobile Approval API` | Dibutuhkan untuk menggantikan paraf manual dan mendukung aksi cepat terima/tolak disertai kerangka pikir (`R-PEMB-01`). |
| `Comment Formatter` & `Template Catalog` | Mengatasi hilangnya baris baru komentar di sisi mahasiswa (`R-PENG-01`) dan tersebarnya template/kode pengajuan (`R-MHS-02`). |

#### Langkah 4. Konsep desain dan alternatif

| Driver | Alternatif | Kelebihan | Kekurangan | Pilihan |
| :--- | :--- | :--- | :--- | :--- |
| `QA-01`, `UC-02` | **A.** Tautan eksternal (*Google Drive*/WhatsApp) di formulir | Cepat dibangun tanpa biaya *storage* tambahan. | Tidak terpusat, izin akses rawan rusak, dan riwayat revisi tidak terlacak. | Tidak dipilih |
| `QA-01`, `UC-02` | **B.** Repositori internal berversi (*metadata* di DB + berkas di *Object Storage*) | Terpusat, terkendali RBAC, riwayat versi jelas untuk pembimbing dan penguji. | Membutuhkan kuota *storage* dan pembatasan ukuran berkas (anjuran PDF). | **Dipilih** |
| `QA-01`, `CRN-02` | **A.** *Plain text* mentah tanpa normalisasi *newline*/markup | Penyimpanan teks paling sederhana. | Berisiko menghilangkan *enter*/paragraf dan poin revisi di tampilan mahasiswa. | Tidak dipilih |
| `QA-01`, `CRN-02` | **B.** *Structured text* (Markdown / *sanitized HTML*) dengan *renderer* seragam | Menjaga *line-break*, paragraf, dan poin identik di web/*mobile* serta aman dari XSS. | Memerlukan pustaka *sanitizer* di *backend* dan *frontend*. | **Dipilih** |

*Rasional pilihan, asumsi, dan dampak terhadap driver lain:* Repositori berversi internal menutup celah fragmentasi dokumen sekaligus mempermudah audit pada Iterasi 3 (`QA-05`). *Sanitized rich-text* menjaga keutuhan pesan penguji tanpa membuka risiko keamanan skrip.

#### Langkah 5. Instansiasi elemen, tanggung jawab dan antarmuka

| Elemen | Tanggung jawab | Antarmuka / kontrak |
| :--- | :--- | :--- |
| `Document & Revision Module` | Mengelola versi draf, revisi, dan Berita Acara terhubung ke ID tugas akhir. | `requestUploadUrl(meta)`, `confirmUpload(versionTag)`, `getAuthorizedDownloadUrl(docId)`. |
| `Logbook Service` | Mencatat bimbingan digital dan status persetujuan pembimbing. | `addLogbookEntry(payload)`, `approveLogbook(entryId, note)`. |
| `Comment Formatter` | Sanitasi dan normalisasi teks komentar revisi (Markdown/*sanitized HTML*). | `saveComment(richTextPayload)`, `renderComment(commentId)`. |
| `Mobile Approval API` & `Template Catalog` | Menyajikan ringkasan judul/kerangka pikir untuk aksi `TERIMA`/`TOLAK` cepat serta daftar tunggal template/kode resmi. | `GET /mobile/proposals/{id}`, `POST /mobile/proposals/{id}/decision`, `GET /templates`. |

#### Langkah 6. Sketsa view dan keputusan desain

![Diagram Repositori Berversi, Logbook & Rich-Text](../diagram-projek-final/diagram%20Repositori%20Berversi,%20Logbook%20%26%20Rich-Text.drawio.png)

*Gambar 3.2 Sketsa Arsitektur Iterasi 2* • `UC-01`, `UC-02`, `QA-01`, `CRN-02`, `CRN-04` • Memperlihatkan penyatuan repositori dokumen, *logbook*, *rich-text sanitizer*, dan katalog template dalam *modular monolith*. *(Sumber diagram: `diagrams/src/03b-iterasi-2.puml`.)*

| Keputusan / lokasi | Driver | Rasional / asumsi | ID ADR |
| :--- | :--- | :--- | :--- |
| Repositori dokumen berversi internal + *sanitized rich-text* untuk komentar | `QA-01`, `UC-02`, `CRN-02` | Menghilangkan ketergantungan *chat* luar dan menjaga *line-break* komentar lintas peran. | `ADR-002` |
| *Single Source of Truth* untuk template & kode pengajuan | `CRN-04`, `UC-01` | Mengurangi kebingungan mahasiswa mencari template di halaman web terpisah. | `ADR-002` |

#### Langkah 7. Analisis dan tinjauan

| Driver | Status | Bukti / alasan | Risiko / tindak lanjut |
| :--- | :--- | :--- | :--- |
| `QA-01`, `CRN-02` | Selesai dirancang | Skema repositori berversi dan *sanitizer* teks sudah didefinisikan. | Uji tampilan *line-break* di perangkat *mobile* dan web pada prototipe. |
| `UC-01`, `UC-02`, `CRN-04` | Sebagian | Alur utama dan katalog template telah terdefinisi. | Perlu integrasi RBAC dan *audit log* pada Iterasi 3. |

*Kesimpulan iterasi:* Integrasi dokumen dan komentar telah selesai secara struktural; Iterasi 3 fokus pada *auto-save*, kontrol nilai presisi, *pre-submit approval*, RBAC, dan *audit log*.

---

### 3.2 Catatan iterasi 3
**Tanggal:** 2026-12-25   |   **Rujukan hasil iterasi sebelumnya:** Hasil Iterasi 2 (`ADR-002`, repositori berversi & *logbook*)

#### Langkah 2. Tujuan iterasi dan driver terpilih

| Aspek | Isian |
| :--- | :--- |
| **Tujuan iterasi** | Mencegah kehilangan draf saat jaringan fluktuatif (*auto-save*), mengganti kontrol nilai sensitif dengan input presisi + konfirmasi *pre-submit*, mencegah duplikasi transaksi, serta mengunci otorisasi dan jejak audit nilai/SK. |
| **ID driver dan alasan pemilihan** | `UC-04` (validasi & pencatatan nilai), `QA-02` (H,M / H,L — *auto-save*, kontrol nilai & *pre-submit*), `QA-05` (H,M — RBAC & *immutable audit log*), dan `CRN-03` (*idempotency*). |

#### Langkah 3. Elemen yang disempurnakan

| Elemen | Kondisi awal / alasan dipilih |
| :--- | :--- |
| `Draft Auto-Save Client/API` | Menjawab kebutuhan mahasiswa mencegah hilangnya isian formulir akibat *timeout* (`R-MHS-02`). |
| `Assessment & Grading Module` & `Pre-Submit Gate` | Menjawab keluhan penguji atas *range slider* yang sensitif dan belum adanya konfirmasi sebelum *submit* (`R-PENG-01`). |
| `RBAC Policy Guard` & `Immutable Audit Log` | Mengamankan akses berkas lintas peran dan menjaga akuntabilitas perubahan nilai/SK. |

#### Langkah 4. Konsep desain dan alternatif

| Driver | Alternatif | Kelebihan | Kekurangan | Pilihan |
| :--- | :--- | :--- | :--- | :--- |
| `QA-02` (*Auto-Save*) | **A.** Hanya *localStorage* peramban pengguna | Tidak menambah beban *request* ke server. | Data hilang jika pengguna berganti perangkat atau menghapus *cache*. | Tidak dipilih |
| `QA-02` (*Auto-Save*) | **B.** Hibrida: *local draft cache* + *periodic server sync* (≤ 30 detik) | Tahan *timeout*/putus koneksi sekaligus sinkron antar-perangkat. | Memerlukan manajemen versi draf dan *idempotency key*. | **Dipilih** |
| `QA-02`, `UC-04` (Kontrol Nilai) | **A.** *Range slider* dengan penyimpanan langsung saat berubah | Interaksi cepat di layar sentuh. | Terlalu sensitif dan rawan bergeser tanpa disadari (`R-PENG-01`). | Tidak dipilih |
| `QA-02`, `UC-04` (Kontrol Nilai) | **B.** *Numeric input* bervalidasi (0–100) + layar konfirmasi (*pre-submit*) + *idempotency key* | Presisi tinggi, mencegah *submit* tidak sengaja dan klik ganda (`CRN-03`). | Menambah satu langkah konfirmasi sebelum nilai terkunci. | **Dipilih** |

*Rasional pilihan, asumsi, dan dampak terhadap driver lain:* Kombinasi sinkronisasi draf hibrida dan input numerik berkonfirmasi meningkatkan keandalan pengguna sekaligus selaras dengan `QA-05` dan `CRN-03`. Penambahan *idempotency key* membutuhkan sedikit kapasitas tabel metadata, tetapi mencegah duplikasi nilai/SK yang fatal.

#### Langkah 5. Instansiasi elemen, tanggung jawab dan antarmuka

| Elemen | Tanggung jawab | Antarmuka / kontrak |
| :--- | :--- | :--- |
| `Draft Auto-Save API` | Menyimpan draf formulir berkala (≤ 30 detik) dan memulihkan saat *reconnect*. | `PUT /drafts/{id}` dengan `draftVersion` & `idempotencyKey`. |
| `Assessment & Grading Module` | Validasi input numerik 0–100, pratinjau ringkasan, dan penguncian nilai. | `saveDraftScore()`, `previewSubmission()`, `commitScore(idempotencyKey)`. |
| `RBAC Policy Guard` | Menegakkan hak akses peran (`MAHASISWA`, `PEMBIMBING`, `PENGUJI`, `KAPRODI`, `STAF`, `ADMIN`). | *Middleware* `authorize(role, resourceOwner)` → `HTTP 401/403`. |
| `Immutable Audit Log` | Mencatat seluruh transaksi nilai/SK secara *append-only*. | `appendEvent(actorId, role, entity, oldVal, newVal, timestamp, reason)`. |

#### Langkah 6. Sketsa view dan keputusan desain

![Diagram Auto-Save, Pre-Submit Gate & Audit Log](../diagram-projek-final/diagram%20Auto-Save,%20Pre-Submit%20Gate%20%26%20Audit%20Log.drawio.png)

*Gambar 3.3 Sketsa Arsitektur Iterasi 3* • `UC-04`, `QA-02`, `QA-05`, `CRN-03` • Memperlihatkan mekanisme *auto-save* hibrida, *pre-submit confirmation*, *RBAC Guard*, dan *append-only audit log*.

| Keputusan / lokasi | Driver | Rasional / asumsi | ID ADR |
| :--- | :--- | :--- | :--- |
| Kontrol numerik + *pre-submit approval* + *idempotency key* + *immutable audit log* | `QA-02`, `QA-05`, `CRN-03` | Menghilangkan risiko salah geser nilai dan menjamin akuntabilitas perubahan nilai/SK. | `ADR-003` |

#### Langkah 7. Analisis dan tinjauan

| Driver | Status | Bukti / alasan | Risiko / tindak lanjut |
| :--- | :--- | :--- | :--- |
| `UC-04`, `QA-02`, `QA-05`, `CRN-03` | Selesai dirancang | Mekanisme *auto-save*, input presisi, konfirmasi, RBAC, dan *audit log* telah terdefinisi. | Pastikan skenario *edge case* (revisi nilai pasca-sidang dengan izin prodi) dicatat pada *State Machine* BAB IV. |

*Kesimpulan iterasi:* Keandalan transaksi dan keamanan nilai sudah tertangani; Iterasi 4 melengkapi penanganan konflik jadwal, pergantian penguji, dan fleksibilitas aturan antar-semester.

---

### 3.2 Catatan iterasi 4
**Tanggal:** 2026-12-26   |   **Rujukan hasil iterasi sebelumnya:** Hasil Iterasi 3 (`ADR-003`, *RBAC Guard* & *Audit Log*)

#### Langkah 2. Tujuan iterasi dan driver terpilih

| Aspek | Isian |
| :--- | :--- |
| **Tujuan iterasi** | Mengurangi bentrokan jadwal mengajar–menguji, memindahkan proses pergantian penguji/SK ke dalam alur kerja terpantau, serta mengisolasi aturan bidang ilmu, kuota, dan kode pengajuan agar mudah diubah antar-semester. |
| **ID driver dan alasan pemilihan** | `UC-03` (jadwal & pergantian penguji), `QA-04` (M,M — konsistensi *workflow* & konflik jadwal), `QA-06` (M,M — modularitas aturan akademik), dan `CON-04` (fleksibilitas saat validasi susulan `STK-02`/`STK-03` masuk). |

#### Langkah 3. Elemen yang disempurnakan

| Elemen | Kondisi awal / alasan dipilih |
| :--- | :--- |
| `Scheduling & Conflict Detector` | Menjawab temuan seringnya jadwal menguji bentrok dengan jadwal mengajar/rapat (`R-PENG-01`). |
| `Change Request Workflow` | Menggantikan permintaan pergantian penguji/SK yang masih manual lewat *chat*/prodi. |
| `Configurable Rule Engine` | Memungkinkan penyesuaian kuota, pemetaan bidang ilmu, dan format kode tanpa mengubah kode inti (`R-MHS-02`, `R-PEMB-01`). |

#### Langkah 4. Konsep desain dan alternatif

| Driver | Alternatif | Kelebihan | Kekurangan | Pilihan |
| :--- | :--- | :--- | :--- | :--- |
| `QA-04`, `UC-03` | **A.** Pengecekan bentrok manual oleh staf setelah jadwal terbit | Tidak perlu integrasi data jadwal mengajar. | Bentrokan tetap berulang dan pergantian penguji memakan waktu. | Tidak dipilih |
| `QA-04`, `UC-03` | **B.** Deteksi konflik otomatis (*time-slot check*) + alur *Change Request* berstatus | Konflik terdeteksi sebelum jadwal dipublikasikan; riwayat pergantian terekam. | Membutuhkan sinkronisasi slot jadwal dosen dari *SIMProdi*. | **Dipilih** |
| `QA-06`, `CON-04` | **A.** Aturan kuota, kode, dan bidang ilmu di-*hardcode* pada kode | Eksekusi sangat cepat tanpa tabel konfigurasi. | Perubahan aturan memaksa rilis kode ulang dan rawan *downtime*. | Tidak dipilih |
| `QA-06`, `CON-04` | **B.** *Database-driven Rule & Parameter Catalog* dikelola *Admin/Prodi* | Fleksibel antar-semester (target ≤ 1 hari kerja) tanpa mengubah kode inti. | Memerlukan validasi skema konfigurasi dan UI admin sederhana. | **Dipilih** |

*Rasional pilihan, asumsi, dan dampak terhadap driver lain:* Deteksi konflik otomatis menurunkan beban revisi jadwal, sedangkan parameter berbasis basis data menjaga sistem tetap adaptif ketika hasil wawancara susulan Ketua Prodi dan Staf Akademik tersedia (`CON-04`).

#### Langkah 5. Instansiasi elemen, tanggung jawab dan antarmuka

| Elemen | Tanggung jawab | Antarmuka / kontrak |
| :--- | :--- | :--- |
| `Scheduling & Conflict Detector` | Memeriksa tabrakan slot waktu dosen/ruang sebelum jadwal disimpan. | `checkConflicts(dosenIds, timeSlot, roomId)` → `ConflictReport`. |
| `Change Request Workflow` | Mengelola status pergantian penguji/SK (`DIAJUKAN` → `MENUNGGU_PRODI` → `DISETUJUI`/`DITOLAK`). | `submitChangeRequest()`, `decideChangeRequest(reqId, status)`. |
| `Configurable Rule Engine` | Menyediakan parameter kuota pembimbing, pemetaan bidang ilmu, dan format kode pengajuan. | `getActiveRules(prodiId)`, `updateRules(payload)` (khusus peran `ADMIN`/`KAPRODI`). |

#### Langkah 6. Sketsa view dan keputusan desain

![Diagram Penjadwalan, Change Request & Rule Engine](../diagram-projek-final/diagram%20Penjadwalan,%20Change%20Request%20%26%20Rule%20Engine.drawio.png)

*Gambar 3.4 Sketsa Arsitektur Iterasi 4* • `UC-03`, `QA-04`, `QA-06`, `CON-04` • Memperlihatkan deteksi bentrok jadwal, *workflow* pergantian penguji dengan perlindungan SK lama, serta *rule engine* terisolasi.

| Keputusan / lokasi | Driver | Rasional / asumsi | ID ADR |
| :--- | :--- | :--- | :--- |
| Deteksi konflik *time-slot* otomatis & *workflow* pergantian berbasis status | `UC-03`, `QA-04` | SK lama tetap berlaku hingga persetujuan final agar tidak ada celah data yatim. | (Terintegrasi di `ADR-001` & BAB IV) |
| *Database-driven Rule Catalog* untuk kuota/bidang ilmu/kode | `QA-06`, `CON-04` | Memisahkan perubahan aturan akademik dari siklus rilis kode inti. | (Terintegrasi di `ADR-002` & BAB IV) |

#### Langkah 7. Analisis dan tinjauan

| Driver | Status | Bukti / alasan | Risiko / tindak lanjut |
| :--- | :--- | :--- | :--- |
| `UC-03`, `QA-04` | Selesai dirancang | Kontrak deteksi bentrok dan alur *change request* sudah ditetapkan. | Bergantung pada kelengkapan data jadwal mengajar dari *SIMProdi*. |
| `QA-06`, `CON-04` | Selesai dirancang | Parameter aturan telah terisolasi pada *rule catalog*. | Lakukan verifikasi akhir begitu wawancara `STK-02` & `STK-03` terlaksana. |

*Kesimpulan iterasi:* Seluruh *driver* utama (`UC-01..04`, `QA-01..06`, `CON-01..04`, `CRN-01..04`) telah dirancang ke dalam arsitektur terpadu. Tahap selanjutnya adalah mengonsolidasikan seluruh *view* dan diagram UML 2.5.1 pada **BAB IV**.
