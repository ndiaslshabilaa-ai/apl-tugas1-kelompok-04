# BAB V Evaluasi arsitektur

### 5.1 Evaluasi arsitektur (ATAM/SAAM)

| Aspek | Isian |
| :--- | :--- |
| **Metode dan alasan** | ATAM yang disederhanakan (*desk evaluation*): penelusuran skenario terhadap desain untuk menemukan titik sensitivitas, *trade-off*, risiko, dan non-risiko. ATAM dipilih karena arsitektur harus menyeimbangkan beberapa atribut kualitas sekaligus. |
| **Ruang lingkup** | `QA-01` s.d. `QA-06` serta keputusan `ADR-001` s.d. `ADR-004` (berkas terpisah di `ADR-projek-final/`). |
| **Peserta / tanggal** | Tim perancang Kelompok I-04 / 26-12-2026. |
| **Artefak desain** | Driver (BAB II), catatan iterasi 1–4 (BAB III), *views* dan diagram (BAB IV), bukti wawancara (Lampiran B). |

#### Analisis skenario

| Skenario | Pendekatan | Sensitivitas / *trade-off* | Risiko (R) / non-risiko (NR) |
| :--- | :--- | :--- | :--- |
| `QA-01` Integrasi dokumen & format komentar | Repositori berversi; *sanitized rich text* dengan *renderer* seragam; *endpoint* persetujuan cepat *mobile* (terima/tolak + kerangka pikir) | Keseragaman *sanitizer* dan *renderer* menentukan keutuhan format. *Trade-off*: format dibatasi demi keamanan (XSS). | **R-01:** tampilan web dan *mobile* berbeda bila memakai *renderer* berbeda. **R-02:** dosen tetap memakai WhatsApp bila unggah dan unduh di sistem dirasa lebih lambat. |
| `QA-02` Keandalan input & *pre-submit* | *Auto-save* hibrida; input numerik 0–100; konfirmasi | Interval sinkronisasi memengaruhi beban server dan jumlah isian yang berisiko hilang. *Trade-off*: satu langkah tambahan sebelum *submit*. | **R-03:** konflik versi draf antar-perangkat. **NR-01:** konfirmasi sebelum *submit* menjawab langsung kebutuhan `R-PENG-01`. |
| `QA-03` Beban puncak pendaftaran & unggah | *Presigned URL*; *queue/worker* | Kapasitas *worker*, koneksi basis data, dan ukuran berkas. *Trade-off*: status akhir tidak langsung tersedia (*eventual consistency*). | **R-04:** antrean atau basis data menjadi *bottleneck*. **R-05:** *presigned URL* tidak mengatasi jaringan pengguna yang lambat sehingga perlu *retry*. |
| `QA-04` Keandalan *workflow*, jadwal & notifikasi | Deteksi *time-slot*; *change request* berstatus (SK lama aktif hingga disetujui); *idempotency key*; *retry* notifikasi | Akurasi bergantung pada data jadwal. *Retry* tanpa *idempotency* berisiko menggandakan transaksi atau pesan. | **R-06:** bentrok tidak terdeteksi bila jadwal mengajar/rapat tidak tersedia dari *SIMProdi*. **R-12:** mekanisme *retry* notifikasi belum dirinci di BAB III. **NR-02:** SK lama tetap aktif sampai pergantian disetujui. |
| `QA-05` Keamanan & auditabilitas | RBAC; *presigned URL* berbatas waktu; *append-only audit log* | Masa berlaku URL: makin panjang makin nyaman, tetapi makin berisiko. *Trade-off*: penguncian nilai menambah akuntabilitas dan mengurangi keleluasaan sunting. | **R-07:** `R-PENG-01` menilai kemampuan menyunting nilai setelah *submit* tidak bermasalah; alur buka-kunci yang rumit dapat ditolak pengguna. **R-08:** administrator basis data masih berpotensi mengubah log. |
| `QA-06` Modifikasi aturan akademik | *Rule catalog* di basis data; *Strategy Pattern* | Cakupan aturan yang dapat dikonfigurasi. Aturan jenis baru tetap memerlukan kode. | **R-09:** konfigurasi keliru langsung berdampak pada pengajuan sehingga perlu validasi, versi, dan *rollback*. |

**Risiko lintas skenario**
- **R-10:** ketersediaan API *SIMProdi* belum diverifikasi, padahal *SIMProdi Adapter* bergantung padanya (`CON-01`).
- **R-11:** satu unit *deploy* dapat menjadi titik kegagalan tunggal. Mitigasi: instans cadangan, *health check*, dan uji pemulihan *backup*.

#### Bukti dan hasil per skenario

Status **"Terancang"** berarti mekanisme sudah ada dalam desain, bukan bukti bahwa target tercapai. Seluruh target adalah target desain.

| ID | Target | Metode verifikasi & bukti | Hasil / status | Tindak lanjut |
| :--- | :--- | :--- | :--- | :--- |
| `QA-01` | 100% berkas sidang/BA dapat diakses di sistem; format baris/poin terjaga | Telusur desain (Gambar 3.2, 4.2, 4.5, 4.6) | Terancang; belum diuji | Uji tampilan komentar & *mobile approval* di web dan *mobile* |
| `QA-02` | *Auto-save* ≤ 30 detik tanpa kehilangan input saat *reconnect*; 100% nilai melalui konfirmasi | Telusur desain (Gambar 3.3, 4.8, 4.16) | Terancang; belum diuji | Uji putus koneksi, klik ganda, dan dua perangkat |
| `QA-03` | Latensi awal API metadata p95 ≤ 2 detik; kegagalan unggah tervalidasi < 1% | Telusur desain (Gambar 3.1, 4.2, 4.11, 4.12); rencana uji beban bertahap, asumsi 500 pengguna dan berkas ≤ 25 MB dari UTS | Sebagian; belum ada uji beban | Ukur latensi metadata terpisah dari unggah *presigned URL* |
| `QA-04` | 0 transaksi nilai/SK ganda akibat *retry*; pemulihan pengiriman notifikasi ≤ 60 detik | Telusur desain (Gambar 3.4, 4.9, 4.10, 4.15) | Sebagian; *retry* notifikasi belum dirinci | Rancang *retry* dan *dead-letter queue*; uji bentrok, *timeout* notifikasi, dan duplikasi |
| `QA-05` | 100% akses tidak sah ditolak (401/403); 100% *submit*/perubahan nilai dan SK tercatat | Telusur desain (Gambar 3.3, 4.8, 4.10, 4.16) | Terancang; belum diuji | Uji otorisasi negatif per *endpoint* dan kelengkapan *audit log* |
| `QA-06` | Pembaruan aturan/template ≤ 1 hari kerja tanpa *downtime* layanan utama | Telusur desain (Gambar 3.4, 4.7, 4.13, 4.14) | Terancang; belum diuji | Simulasi perubahan kuota, kode, dan template |

**Keterbatasan evaluasi dan mitigasi risiko:**

| Keterbatasan | Mitigasi |
| :--- | :--- |
| Evaluasi dilakukan oleh perancang sendiri sehingga rawan bias. | Tinjau ulang bersama dosen pengampu atau perwakilan pengguna. |
| Ketua Prodi dan Staf Akademik belum diwawancarai (`CON-04`). | Lakukan wawancara susulan, lalu revisi aturan dan prioritas. |
| Belum ada prototipe maupun pengukuran. | Buat prototipe jalur unggah dan *commit* nilai, lalu uji. |
| Mahasiswa yang diwawancarai belum pernah mengalami gagal unggah atau kendala saat jam ramai; beban puncak merupakan asumsi. | Kumpulkan data trafik dan ukuran berkas dari pengelola TI. |

---

# BAB V / LANJUTAN
## Keputusan dan pelacakan

### 5.2 Architecture Decision Record (ADR)

*(Catatan: berkas terpisah `ADR-001.md` s.d. `ADR-004.md` tersimpan di folder `ADR-projek-final/` pada repositori Kelompok I-04 dan digabungkan pada **Lampiran A**.)*

#### ADR-001 — *Modular Monolith* dengan ACL dan unggah asinkron

| Aspek | Isian |
| :--- | :--- |
| **Judul dan nomor** | ADR-001: *Modular Monolith* dengan ACL dan unggah asinkron |
| **Status dan tanggal** | Diterima, menunggu verifikasi prototipe; 2026-12-23 |
| **Konteks** | Sistem *brownfield*, kapasitas TI terbatas, dan asumsi lonjakan penggunaan saat pendaftaran (berdasarkan asumsi UTS, bukan keluhan gagal unggah `R-MHS-01`/`R-MHS-02`). |
| **Alternatif** | (A) *Microservices*; (B) *Modular Monolith* + ACL; unggah sinkron vs. *presigned URL* + antrean. |
| **Keputusan** | *Modular Monolith* + `SIMProdi Adapter`; berkas diunggah langsung ke *Object Storage* via *presigned URL*; proses validasi/notifikasi berat melalui antrean asinkron. |
| **Rasional** | Lebih sederhana dioperasikan, transaksi tetap lokal, dan server inti tidak dibebani berkas. |
| **Konsekuensi** | (+) Biaya dan kompleksitas terkendali. (−) *Scaling* per aplikasi; antrean perlu dipantau dan memiliki *dead-letter queue*; status perlu ditampilkan kepada pengguna. |
| **Rujukan** | `QA-03`, `CON-01`, `CON-03`, `CRN-01`; Iterasi 1; `R-MHS-01`, `R-MHS-02`; `ADR-projek-final/ADR-001.md`; memperbarui ADR 001 pada laporan UTS (PDF). |

#### ADR-002 — Repositori dokumen berversi, *sanitized rich text*, dan *mobile approval*

| Aspek | Isian |
| :--- | :--- |
| **Judul dan nomor** | ADR-002: Repositori dokumen berversi, *sanitized rich text*, dan *mobile approval* |
| **Status dan tanggal** | Diterima, menunggu verifikasi prototipe; 2026-12-25 |
| **Konteks** | Draf dan revisi tersebar di WhatsApp; format komentar hilang di sisi mahasiswa; pencarian template/kode membingungkan; pembimbing perlu persetujuan cepat di *mobile*. |
| **Alternatif** | Tautan eksternal vs. repositori internal; *plain text* tanpa normalisasi vs. *structured text*. |
| **Keputusan** | Metadata di basis data, berkas di *Object Storage*, komentar berupa Markdown/*sanitized HTML*, katalog template tunggal, serta *endpoint* persetujuan cepat di *mobile*. |
| **Rasional** | Akses terkendali, riwayat terlacak, format konsisten, dan respons pembimbing lebih cepat. |
| **Konsekuensi** | (+) Satu sumber dokumen. (−) Biaya penyimpanan, kebijakan retensi, dan pemeliharaan *sanitizer*. |
| **Rujukan** | `QA-01`, `UC-01`, `UC-02`, `CRN-02`, `CRN-04`; Iterasi 2; `R-MHS-02`, `R-PENG-01`, `R-PEMB-01`; `ADR-projek-final/ADR-002.md`. |

#### ADR-003 — *Auto-save* hibrida, *pre-submit*, RBAC, dan *audit log*

| Aspek | Isian |
| :--- | :--- |
| **Judul dan nomor** | ADR-003: *Auto-save* hibrida, *pre-submit*, RBAC, dan *audit log* |
| **Status dan tanggal** | Diterima, menunggu verifikasi prototipe; 2026-12-25 |
| **Konteks** | Kontrol nilai mudah bergeser, belum ada konfirmasi, dan isian berisiko hilang saat *timeout*. |
| **Alternatif** | *localStorage* saja vs. hibrida; *range slider* vs. input numerik berkonfirmasi. |
| **Keputusan** | *Local cache* + sinkronisasi ≤ 30 detik; input 0–100; *pre-submit*; *idempotency key*; RBAC; *append-only audit log*. |
| **Rasional** | Mengurangi salah input dan transaksi ganda serta menjaga akuntabilitas. |
| **Konsekuensi** | (+) Nilai lebih andal dan tertelusur. (−) Langkah tambahan, pengelolaan versi draf, dan perlunya alur revisi nilai terkunci. |
| **Rujukan** | `UC-04`, `QA-02`, `QA-05`, `CON-02`, `CRN-03`; Iterasi 3; `R-MHS-02`, `R-PENG-01`; `ADR-projek-final/ADR-003.md`; melanjutkan ADR 002 pada laporan UTS (PDF): JWT + RBAC. |

#### ADR-004 — Deteksi konflik jadwal, *change request*, dan *rule catalog*

| Aspek | Isian |
| :--- | :--- |
| **Judul dan nomor** | ADR-004: Deteksi konflik jadwal, *change request*, dan *rule catalog* |
| **Status dan tanggal** | Diusulkan, menunggu validasi `STK-02`/`STK-03`; 2026-12-26 |
| **Konteks** | Jadwal sering bentrok, pergantian penguji manual, bidang ilmu menghambat SK, dan aturan akademik dapat berubah. |
| **Alternatif** | Cek manual vs. deteksi otomatis; aturan *hardcode* vs. parameter di basis data. |
| **Keputusan** | Deteksi *time-slot* sebelum publikasi, *workflow* pergantian berstatus (SK lama aktif hingga disetujui), dan *rule catalog* via *Strategy Pattern*. |
| **Rasional** | Bentrok diketahui lebih awal dan parameter dapat diubah tanpa rilis kode inti. |
| **Konsekuensi** | (+) Riwayat pergantian terekam. (−) Bergantung pada data jadwal; konfigurasi perlu validasi dan audit. |
| **Rujukan** | `UC-03`, `QA-04`, `QA-06`, `CON-04`, `CRN-04`; Iterasi 4; `R-PENG-01`, `R-PEMB-01`, `R-MHS-02`; `ADR-projek-final/ADR-004.md`. |

---

### 5.3 Pelacakan driver ke keputusan

| Driver | Iterasi | Keputusan / ADR | Diagram (Gambar) | Evaluasi / status |
| :--- | :---: | :--- | :--- | :--- |
| `UC-01` | 2 | ADR-002 | 3.2, 4.1, 4.4, 4.5 | Terancang |
| `UC-02` | 2 | ADR-002 | 3.2, 4.1, 4.4, 4.5 | Terancang |
| `UC-03` | 4 | ADR-004 | 3.4, 4.1, 4.4, 4.5, 4.9 | Terancang; data jadwal belum pasti |
| `UC-04` | 3 | ADR-003 | 3.3, 4.1, 4.4, 4.5, 4.8 | Terancang |
| `QA-01` | 2 | ADR-002 | 3.2, 4.1, 4.2, 4.5, 4.6 | Belum diuji |
| `QA-02` | 3 | ADR-003 | 3.3, 4.2, 4.8, 4.16 | Belum diuji |
| `QA-03` | 1 | ADR-001 | 3.1, 4.2, 4.6, 4.11, 4.12 | Sebagian; perlu uji beban |
| `QA-04` | 4 | ADR-004, ADR-003 | 3.4, 4.2, 4.5, 4.9, 4.10, 4.15 | Sebagian; *retry* notifikasi belum dirinci |
| `QA-05` | 3 | ADR-003 | 3.3, 4.1, 4.2, 4.5, 4.6, 4.8, 4.10, 4.16 | Belum diuji |
| `QA-06` | 4 | ADR-004 | 3.4, 4.2, 4.6, 4.7, 4.13, 4.14 | Belum diuji |
| `CON-01` | 1 | ADR-001 | 3.1, 4.1, 4.2, 4.6, 4.11 | API *SIMProdi* belum diverifikasi |
| `CON-02` | 3 | ADR-003 | 3.3, 4.2, 4.8 | RBAC dan *audit log* terancang; prosedur anonimisasi belum dirinci |
| `CON-03` | 1 | ADR-001 | 3.1, 4.2, 4.11, 4.12 | Terancang; estimasi biaya belum ada |
| `CON-04` | 4 | ADR-004 | 3.4, 4.2, 4.14 | Menunggu validasi |
| `CRN-01` | 1 | ADR-001 | 3.1, 4.2, 4.11 | Sebagian; format *log* dan pemantauan belum dirinci |
| `CRN-02` | 2 | ADR-002 | 3.2, 4.2, 4.7 | Terancang |
| `CRN-03` | 3 | ADR-003 | 3.3, 4.2, 4.8, 4.16 | Belum diuji |
| `CRN-04` | 2 | ADR-002 | 3.2, 4.2, 4.7 | Terancang |

Rujukan bukti wawancara primer dan dokumen pendukung tersedia pada **Lampiran B**, sedangkan salinan lengkap seluruh ADR berada pada **Lampiran A** dan folder `ADR-projek-final/`.
