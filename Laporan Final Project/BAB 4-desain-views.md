# BAB IV Desain arsitektur dan views

### 4.1 Ikhtisar struktur dan views
Arsitektur final subsistem *Assignment & Assessment* (Layanan Tugas Akhir UMI) mengonsolidasikan hasil empat iterasi ADD 3.0 ke dalam pendekatan *brownfield* berbasis ***Modular Monolith*** dengan lapisan ***Anti-Corruption Layer* (`SIMProdi Adapter`)**. Jalur pendaftaran dan unggah berkas dipisahkan melalui *presigned URL* ke *Object Storage* serta antrean asinkron agar respons metadata tetap ringan, sementara repositori dokumen berversi, *logbook* digital, kontrol nilai presisi dengan *pre-submit approval*, deteksi konflik jadwal, dan *immutable audit log* berada di dalam batas modul yang terkelola.

#### 4.1.1 Diagram konteks
![Diagram Konteks Subsistem Assignment & Assessment](../diagrams/exports/04-1-1-context-diagram.png)

*Gambar 4.1 Diagram Konteks Layanan Tugas Akhir (Assignment & Assessment)* • `CON-01`, `UC-01..04`, `QA-01`, `QA-05` • Menunjukkan batas subsistem, aktor manusia (mahasiswa, pembimbing, penguji, ketua prodi, staf akademik, admin TI), serta sistem eksternal (*SIMProdi / Tesis App*, *Object Storage*, *Notification Gateway*)[cite: 1, 2]. *(Sumber: `diagrams/src/04-1-1-context-diagram.puml`.)*

#### 4.1.2 Gambar arsitektur perangkat lunak
![Blueprint Arsitektur Perangkat Lunak Final](../diagrams/exports/04-1-2-architecture-blueprint.png)

*Gambar 4.2 Blueprint Arsitektur Perangkat Lunak Final* • `QA-01..06`, `CON-01..04`, `CRN-01..04` • Memperlihatkan struktur menyeluruh dari *Client Layer*, *API Gateway*, *Security & Idempotency Guard*, *Modular Monolith Core*, *Adapter Layer*, *Queue/Worker*, *Object Storage*, dan *Database/Audit Log*[cite: 1, 2]. *(Sumber: `diagrams/src/04-1-2-architecture-blueprint.puml`.)*

#### 4.1.3 Pemetaan views

| View | Diagram / nomor gambar | Driver / uraian |
| :--- | :--- | :--- |
| **Logical** | Gambar 4.5 (*Class diagram*, 4.1.5) & Diagram Kelas Pola Desain (4.2) | Memodelkan entitas domain (Judul, Draf/Versi, *Logbook*, Jadwal, Penilaian, *AuditEntry*) beserta relasi, kardinalitas, dan realisasi pola desain (`UC-01..04`, `QA-01`, `QA-04`, `QA-05`). |
| **Development** | Gambar 4.6 (*Component diagram*, 4.1.6) & Gambar 4.7 (*Package diagram*, 4.1.7) | Menunjukkan batas modul, antarmuka *provided/required*, dependensi paket, serta isolasi *Rule Engine* dan *SIMProdi Adapter* (`CON-01`, `QA-06`, `CRN-01..04`). |
| **Process** | Gambar 4.8 (*Sequence*, 4.1.8), Gambar 4.9 (*Activity*, 4.1.9) & Gambar 4.10 (*State machine*, 4.1.10) | Menggambarkan *auto-save* hibrida, *pre-submit approval*, deteksi konflik jadwal, *change request* SK, dan siklus status penilaian/pengajuan (`QA-02`, `QA-03`, `QA-04`, `CRN-03`). |
| **Physical** | Gambar 4.11 (*Deployment diagram*, 4.1.11) & Bagian 4.3 | Memetakan *node*, *execution environment*, artefak, jalur komunikasi berprotokol, serta alokasi *cloud* (`CON-03`, `QA-03`, `QA-05`). |
| **+1 Scenario** | Gambar 4.4 (*Use case diagram*, 4.1.4) | Memverifikasi ketercakupan aktor dan skenario utama `UC-01..04` terhadap batas sistem. |

### 4.1 Representasi diagram

#### 4.1.4 Use case diagram
![Use Case Diagram Subsistem Assignment & Assessment](../diagrams/exports/04-1-4-use-case.png)

*Gambar 4.4 Use Case Diagram (UML 2.5.1)* • `UC-01..04` • Seluruh aktor eksternal (manusia dan *SIMProdi*) digambarkan sebagai *stick figure* di luar *boundary* dengan relasi *include/extend* yang sesuai. *(Sumber: `diagrams/src/04-1-4-use-case.puml`.)*

#### 4.1.5 Class diagram
![Class Diagram Domain Assignment & Assessment](../diagrams/exports/04-1-5-class-diagram.png)

*Gambar 4.5 Class Diagram Domain (UML 2.5.1)* • `UC-01..04`, `QA-01`, `QA-04`, `QA-05` • Memuat kompartemen atribut/operasi, visibilitas, tipe, kardinalitas, komposisi, dan relasi entitas inti[cite: 1, 2]. *(Sumber: `diagrams/src/04-1-5-class-diagram.puml`.)*

#### 4.1.6 Component diagram
![Component Diagram Modular Monolith](../diagrams/exports/04-1-6-component-diagram.png)

*Gambar 4.6 Component Diagram (UML 2.5.1)* • `CON-01`, `QA-01`, `QA-03`, `QA-05`, `QA-06` • Menunjukkan kontrak *provided/required interface* antar-komponen dan konektor menuju *SIMProdi Adapter* serta *Object Storage*. *(Sumber: `diagrams/src/04-1-6-component-diagram.puml`.)*

#### 4.1.7 Package diagram
![Package Diagram Struktur Kode](../diagrams/exports/04-1-7-package-diagram.png)

*Gambar 4.7 Package Diagram (UML 2.5.1)* • `QA-06`, `CRN-02`, `CRN-04` • Menggambarkan dependensi paket putus-putus antar-lapisan (`api`, `application`, `domain`, `infrastructure/adapter`) tanpa mencampuradukkan paket dengan *node*. *(Sumber: `diagrams/src/04-1-7-package-diagram.puml`.)*

### 4.1 Representasi diagram

#### 4.1.8 Sequence diagram
![Sequence Diagram Auto-Save & Pre-Submit Approval](../diagrams/exports/04-1-8-sequence-diagram.png)

*Gambar 4.8 Sequence Diagram — Auto-Save Draf & Commit Nilai dengan Pre-Submit Gate* • `QA-02`, `QA-05`, `CRN-03` • Memuat *lifeline*, *alt/opt* guard, *idempotency key*, dan pencatatan *immutable audit log*.

#### 4.1.9 Activity diagram
![Activity Diagram Penjadwalan & Pergantian Penguji](../diagrams/exports/04-1-9-activity-diagram.png)

*Gambar 4.9 Activity Diagram — Deteksi Konflik Jadwal & Workflow Change Request* • `UC-03`, `QA-04` • Menggunakan *swimlane* lintas peran (Mahasiswa/Dosen, Staf Akademik, Ketua Prodi, Sistem) dengan *guard* keputusan.

#### 4.1.10 State machine diagram
![State Machine Diagram Siklus Penilaian & SK](../diagrams/exports/04-1-10-state-machine.png)

*Gambar 4.10 State Machine Diagram — Siklus Status Pengajuan & Penilaian* • `UC-01`, `UC-04`, `QA-04`, `QA-05` • Membedakan status (`DRAFT`, `DIAJUKAN`, `MENUNGGU_PRODI`, `DISETUJUI`, `TERKUNCI_NILAI`, `REVISI_TERAUDIT`) dari aktivitas serta menjaga SK lama tetap aktif hingga persetujuan final.

#### 4.1.11 Deployment diagram
![Deployment Diagram Infrastruktur Kampus & Cloud](../diagrams/exports/04-1-11-deployment-diagram.png)

*Gambar 4.11 Deployment Diagram (UML 2.5.1)* • `CON-01`, `CON-03`, `QA-03`, `QA-05` • Memetakan *node*, *execution environment*, artefak `.jar`/container, dan jalur komunikasi HTTPS/AMQP/JDBC berlabel protokol.

## Gaya, pola, komponen & cloud

### 4.2 Gaya arsitektur dan pola desain terpilih

| Tingkat | Pilihan | Elemen | Driver / alasan / konsekuensi |
| :--- | :--- | :--- | :--- |
| **Gaya arsitektur** | *Modular Monolith* + *Event-Driven Async Edge* | `Core Backend`, `API Gateway`, `Queue/Worker`, `Object Storage` | `CON-01`, `CON-03`, `QA-03` • Menjaga transaksi lokal dan biaya TI tetap rasional; konsekuensi: *scaling* horizontal masih per unit aplikasi. |
| **Pola arsitektur** | *Layered Architecture* + *Anti-Corruption Layer (Adapter)* | `Presentation`, `Application`, `Domain`, `SIMProdiAdapter` | `CON-01`, `QA-06`, `CRN-02` • Mengisolasi aturan akademik dari skema *SIMProdi*; konsekuensi: ada *overhead* pemetaan DTO/adapter. |
| **Pola desain 1** | *Strategy Pattern* | `RuleEvaluationStrategy`, `QuotaRuleStrategy`, `FieldMatchStrategy` | `QA-06`, `CON-04` • Memungkinkan perubahan aturan validasi kuota/bidang ilmu tanpa mengubah alur inti. |
| **Pola desain 2** | *State Pattern* | `SubmissionState`, `DraftState`, `PendingReviewState`, `LockedScoreState` | `UC-04`, `QA-04`, `QA-05` • Mengontrol transisi sah dan mencegah suntingan nilai/SK di luar *guard*. |
| **Pola desain 3** | *Command / Decorator Pattern* | `SubmitScoreCommand`, `IdempotencyDecorator`, `AuditLogDecorator` | `QA-02`, `QA-05`, `CRN-03` • Menyatukan *idempotency check*, *pre-submit gate*, dan *append-only audit log* secara modular. |

![Diagram Gaya Arsitektur Terpilih](../diagrams/exports/04-2-arch-style.png)

*Gambar 4.12 Gaya Arsitektur Terpilih* • `CON-01`, `CON-03`, `QA-03` • Sumber: acuan ADD 3.0 & *brownfield* UMI • Legenda: batas *modular monolith*, jalur sinkron vs. asinkron.

![Diagram Pola Arsitektur Terpilih](../diagrams/exports/04-2-arch-pattern.png)

*Gambar 4.13 Pola Arsitektur Terpilih (Layered + ACL)* • `CON-01`, `QA-06` • Arah dependensi satu arah ke dalam (`UI/API → Application → Domain ← Adapter`).

![Diagram Kelas Pola Desain 1 - Strategy](../diagrams/exports/04-2-dp-strategy.png)

*Gambar 4.14 Diagram Kelas Pola Desain 1 (Strategy)* • `QA-06`, `CON-04` • Isolasi aturan validasi akademik, kuota, dan kode pengajuan.

![Diagram Kelas Pola Desain 2 - State](../diagrams/exports/04-2-dp-state.png)

*Gambar 4.15 Diagram Kelas Pola Desain 2 (State)* • `UC-04`, `QA-04`, `QA-05` • Pengendalian transisi status pengajuan, pergantian penguji, dan penguncian nilai.

![Diagram Kelas Pola Desain 3 - Command Decorator](../diagrams/exports/04-2-dp-decorator.png)

*Gambar 4.16 Diagram Kelas Pola Desain 3 (Command + Decorator)* • `QA-02`, `QA-05`, `CRN-03` • Penegakan *idempotency*, *pre-submit approval*, dan pencatatan *audit log*.

## Komponen dan alokasi cloud

### 4.3 Rancangan berbasis komponen dan cloud

| Komponen | Disediakan (*Provided*) | Dibutuhkan (*Required*) | Node / model layanan |
| :--- | :--- | :--- | :--- |
| `Submission & Mobile Approval Component` | `submitProposal()`, `getMobileSummary()`, `decideProposal()` | `RuleEnginePort`, `RBACGuard`, `SIMProdiAdapter` | App Node (PaaS / VM terkelola) |
| `Document & Revision Component` | `requestUploadUrl()`, `confirmUpload()`, `getDownloadUrl()` | `ObjectStoragePort`, `QueuePublisher`, `RBACGuard` | App Node + Object Storage (SaaS/PaaS) |
| `Assessment & Grading Component` | `saveDraftScore()`, `previewSubmission()`, `commitScore()` | `IdempotencyStore`, `AuditLogPort`, `RichTextSanitizer` | App Node + Managed RDBMS (PaaS) |
| `Scheduling & Change Request Component` | `checkConflicts()`, `submitChangeRequest()`, `decideChangeRequest()` | `SIMProdiAdapter`, `NotificationPort` | App Node + Managed RDBMS (PaaS) |

| Aspek | Isian |
| :--- | :--- |
| **Model penerapan cloud** | *Hybrid / Private-first Brownfield*: *Core Backend* dan *SIMProdi Adapter* berjalan pada lingkungan kampus/VM terkelola (IaaS/PaaS), dipadukan dengan *Managed Object Storage* dan *Managed Queue* terukur untuk puncak pendaftaran (target desain; belum diuji beban aktual). |
| **Dampak kualitas & biaya** | Menghindari biaya berlebih *microservices* (`CON-03`); *object storage* berjenjang menekan biaya berkas PDF/BA, sementara *auto-save* hibrida mengurangi *request* gagal saat jaringan fluktuatif (`QA-02`, `QA-03`). |
| **Keamanan & operasi** | TLS 1.3, RBAC (`401/403`), *presigned URL* berwaktu terbatas, *correlation ID* (`CRN-01`), *backup* DB berkala, dan *append-only audit log* tanpa akses *update/delete* dari aplikasi (`QA-05`). |
