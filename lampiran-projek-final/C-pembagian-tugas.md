# Lampiran C. Lembar Pembagian Tugas Anggota Final Project

| ID | Item/Topik | PIC | Status | Bukti/Keluaran | Alasan/Tidak lanjut |
| :-: | :-: | :--- | :-: | :--- | :-: |
| | | B.Nadia Salsabila (13020240260) | | | | 
| | | Artika Milad Arhidayah (13020240049) | | | | 
| | | Andi Naqia Aura WR (13020240279) | | | |
| | | Annisa Rezky Ashriani (13020240332) | | | | 
```

# Lampiran C. Matriks Tugas (T01–T30) & Indeks Artefak

Lampiran ini merekap keterlacakan tugas (`T01–T30`), struktur repositori artefak, serta pemetaan diagram untuk perancangan ulang *brownfield* Subsistem *Assignment & Assessment* (Layanan Tugas Akhir UMI) oleh **Kelompok I-04** menggunakan ADD 3.0.

## C.1 Indeks Struktur Repositori & Artefak

- **ADR terpisah:** `ADR-projek-final/` (`README.md`, `ADR-001.md`, `ADR-002.md`, `ADR-003.md`, `ADR-004.md` — disalin lengkap pada **Lampiran A**).
- **Bukti wawancara & catatan kesenjangan:** `bukti-data-final/` (`README.md`, `wawancara-01.md` s.d. `wawancara-06.md` — dirangkum pada **Lampiran B**).
- **Sumber diagram PlantUML:** `diagrams/src/` (skrip iterasi `03a–03d` pada BAB III dan *4+1 Views* `04-1-1` s.d. `04-2` pada BAB IV).
- **Dokumen rujukan internal:** Laporan UTS Perancangan Arsitektur Perangkat Lunak Kelompok I-04 (sumber asumsi beban puncak `500 pengguna`, berkas `≤ 25 MB`, serta dasar lanjutan `ADR-001`–`ADR-003`).

## C.2 Matriks Tugas (T01–T30)

Status pada matriks ini membedakan secara tegas antara pekerjaan yang sudah selesai di tingkat desain/dokumentasi (**Selesai**) dan pekerjaan yang bergantung pada validasi eksternal, prototipe, atau pengujian (**Tertunda / Menunggu Validasi**).

| ID | Tugas | Bab / Artefak Terkait | Driver / ADR | Status |
| :---: | :--- | :--- | :--- | :--- |
| `T01` | Penetapan ruang lingkup *brownfield* Subsistem *Assignment & Assessment* | BAB I | `CON-01`, `CON-03` | Selesai |
| `T02` | Anonimisasi responden wawancara primer (`R-MHS-01..02`, `R-PENG-01`, `R-PEMB-01`) | BAB I, Lampiran B (`bukti-data-final/`) | `CON-02` | Selesai |
| `T03` | Pemisahan fakta wawancara vs. asumsi/target beban puncak UTS | BAB I, BAB V, Lampiran B | `QA-03`, `CON-04` | Selesai |
| `T04` | Identifikasi pemangku kepentingan & kesenjangan wawancara (`STK-02`/`STK-03`) | BAB II, `wawancara-05.md`, `wawancara-06.md` | `CON-04` | Selesai |
| `T05` | Penyusunan *use case* (`UC-01`–`UC-04`) dan *quality attribute scenarios* (`QA-01`–`QA-06`) | BAB II | `UC-01..04`, `QA-01..06` | Selesai |
| `T06` | Penetapan *constraints* (`CON-01`–`CON-04`) dan *concerns* (`CRN-01`–`CRN-04`) | BAB II | `CON-01..04`, `CRN-01..04` | Selesai |
| `T07` | Perancangan Iterasi 1: *Modular Monolith*, ACL `SIMProdi Adapter`, unggah asinkron | BAB III (`03a`), `ADR-001.md` | `QA-03`, `CON-01`, `CON-03`, `CRN-01` | Selesai |
| `T08` | Perancangan Iterasi 2: repositori dokumen berversi, *sanitized rich text*, *mobile approval* | BAB III (`03b`), `ADR-002.md` | `QA-01`, `UC-01`, `UC-02`, `CRN-02`, `CRN-04` | Selesai |
| `T09` | Perancangan Iterasi 3: *auto-save* hibrida, *pre-submit*, RBAC, *append-only audit log* | BAB III (`03c`), `ADR-003.md` | `UC-04`, `QA-02`, `QA-05`, `CON-02`, `CRN-03` | Selesai |
| `T10` | Perancangan Iterasi 4: deteksi *time-slot*, *change request* SK, *rule catalog* | BAB III (`03d`), `ADR-004.md` | `UC-03`, `QA-04`, `QA-06`, `CON-04`, `CRN-04` | Selesai |
| `T11` | Pemodelan *Logical View* & *Component/Module View* | BAB IV | `ADR-001..004` | Selesai |
| `T12` | Pemodelan *Process/Concurrency View* & *Development View* | BAB IV | `QA-03`, `QA-04`, `CRN-01` | Selesai |
| `T13` | Pemodelan *Physical/Deployment View* & *Scenarios* | BAB IV | `CON-01`, `CON-03`, `R-11` | Selesai |
| `T14` | Evaluasi ATAM ringan & pemetaan skenario `QA-01`–`QA-06` | BAB V (5.1) | `QA-01..06` | Selesai |
| `T15` | Identifikasi risiko `R-01`–`R-12` dan non-risiko `NR-01`–`NR-02` | BAB V (5.1.1) | `ADR-001..004` | Selesai |
| `T16` | Penyelarasan & pemisahan berkas `ADR-001.md` s.d. `ADR-004.md` | `ADR-projek-final/`, Lampiran A | `ADR-001..004` | Selesai |
| `T17` | Penyusunan kesimpulan, tabel rekomendasi prioritas, dan Daftar Pustaka IEEE | BAB VI | Seluruh driver | Selesai |
| `T18` | Pengemasan berkas wawancara teranonimisasi (`wawancara-01.md`–`04.md`) & catatan `05–06` | `bukti-data-final/`, Lampiran B | `CON-02`, `CON-04` | Selesai |
| `T19` | Sinkronisasi nomor gambar BAB III–V & sitasi `[1]–[11]` lintas bab | Seluruh laporan | Konsistensi dokumen | Selesai |
| `T20` | Pemeriksaan akhir bebas *placeholder* & keseragaman ID | Naskah final | Kualitas naskah | Selesai |
| `T21` | Wawancara susulan Ketua Program Studi (`STK-02`) | `wawancara-05.md`, `ADR-004.md` | `CON-04`, `QA-06` | Tertunda |
| `T22` | Wawancara susulan Staf Akademik (`STK-03`) & verifikasi data jadwal | `wawancara-06.md`, `ADR-004.md` | `CON-01`, `CON-04`, `QA-04` | Tertunda |
| `T23` | Verifikasi kontrak API, autentikasi, dan *rate limit* *SIMProdi* | BAB V (`R-10`), BAB VI | `CON-01`, `ADR-001` | Tertunda |
| `T24` | Perancangan detail *retry* eksponensial & *dead-letter queue* notifikasi | BAB V (`R-12`), BAB VI | `QA-04`, `CRN-01` | Tertunda |
| `T25` | Prototipe unggah *presigned URL* & repositori dokumen berversi | `ADR-001.md`, `ADR-002.md` | `QA-01`, `QA-03` | Tertunda |
| `T26` | Prototipe *auto-save* hibrida, *pre-submit*, RBAC, dan *audit log* | `ADR-003.md` | `QA-02`, `QA-05` | Tertunda |
| `T27` | Uji konsistensi *renderer* Markdown/*sanitized HTML* & *mobile approval* | BAB V (`R-01`, `R-02`) | `QA-01`, `ADR-002` | Tertunda |
| `T28` | Uji beban bertahap (verifikasi asumsi 500 pengguna & berkas ≤ 25 MB) | BAB V (`R-04`, `R-05`) | `QA-03`, `ADR-001` | Tertunda |
| `T29` | Penetapan kebijakan retensi, *backup/restore*, & mitigasi akses DBA (`R-08`) | BAB V (`R-07`, `R-08`), BAB VI | `CON-02`, `QA-05` | Tertunda |
| `T30` | Validasi skema *Rule Catalog*, *rollback*, & rencana *rollout* bertahap | `ADR-004.md`, BAB VI | `QA-06`, `CON-01`, `CON-03` | Tertunda |

## C.3 Cek Konsistensi Pra-Pengumpulan

- **ID konsisten:** `UC-01..04`, `QA-01..06`, `CON-01..04`, `CRN-01..04`, `ADR-001..004`, `R-01..12`, `NR-01..02`.
- **Jalur folder sinkron:** `ADR-projek-final/` (Lampiran A) dan `bukti-data-final/` (Lampiran B).
- **Tanpa *placeholder*:** Seluruh sel tabel terisi eksplisit; item yang belum terverifikasi ditandai sebagai asumsi, *Terancang*, atau *Tertunda*.
