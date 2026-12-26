# Architecture Decision Records (ADR)
# ADR-001: Modular Monolith dengan ACL dan Unggah Asinkron

- **Status:** Diterima, menunggu verifikasi prototipe
- **Tanggal:** 2026-12-23
- **Pengambil Keputusan:** Kelompok-04

## Context

Sistem yang dikembangkan merupakan sistem *brownfield*, kapasitas TI terbatas, dan terdapat asumsi lonjakan penggunaan saat periode pendaftaran.

## Alternatives

- (A) Menggunakan arsitektur *Microservices*.
- (B) Menggunakan *Modular Monolith* dengan ACL (*Anti-Corruption Layer*).
- Untuk unggah berkas: unggah sinkron atau menggunakan *presigned URL* dengan antrean.

## Decision

Menggunakan arsitektur *Modular Monolith* dengan `SIMProdi Adapter` sebagai ACL. Berkas diunggah langsung ke *Object Storage*, sedangkan proses berat dijalankan melalui antrean.

## Rationale

Pendekatan ini lebih sederhana untuk dioperasikan, menjaga transaksi tetap lokal, dan mengurangi beban berkas pada server inti.

## Consequences

- **Dampak positif:** Biaya dan kompleksitas operasional lebih terkendali.
- **Dampak negatif dan *trade-off*:** *Scaling* dilakukan pada tingkat aplikasi. Antrean perlu dipantau dan dilengkapi *dead-letter queue*. Status pemrosesan juga perlu ditampilkan kepada pengguna.

## References

`QA-03`, `CON-01`, `CON-03`, `CRN-01`; Iterasi 1; memperbarui ADR 001 pada laporan UTS (PDF).

---

# ADR-002: Repositori Dokumen Berversi dan Sanitized Rich Text

- **Status:** Diterima, menunggu verifikasi prototipe
- **Tanggal:** 2026-12-25
- **Pengambil Keputusan:** Kelompok-04

## Context

Draf dan revisi dokumen tersebar di WhatsApp, sedangkan format komentar hilang di sisi mahasiswa.

## Alternatives

- Tautan eksternal atau repositori internal.
- *Plain text* tanpa normalisasi atau *structured text*.

## Decision

Metadata dokumen disimpan di basis data, sedangkan berkas disimpan di *Object Storage*. Komentar menggunakan Markdown atau *sanitized HTML*, serta menerapkan katalog template tunggal.

## Rationale

Keputusan ini menyediakan akses yang terkendali, riwayat dokumen yang dapat ditelusuri, dan format komentar yang konsisten.

## Consequences

- **Dampak positif:** Dokumen memiliki satu sumber penyimpanan sehingga lebih mudah dikelola.
- **Dampak negatif dan *trade-off*:** Terdapat biaya penyimpanan, kebutuhan kebijakan retensi, serta pemeliharaan *sanitizer*.

## References

`QA-01`, `UC-01`, `UC-02`, `CRN-02`, `CRN-04`; Iterasi 2; `R-PENG-01`, `R-PEMB-01`.

---

# ADR-003: Auto-save Hibrida, Pre-submit, RBAC, dan Audit Log

- **Status:** Diterima, menunggu verifikasi prototipe
- **Tanggal:** 2026-12-25
- **Pengambil Keputusan:** Kelompok-04

## Context

Kontrol nilai mudah bergeser, belum tersedia konfirmasi sebelum pengiriman, dan isian berisiko hilang.

## Alternatives

- Menggunakan *localStorage* saja atau pendekatan hibrida.
- Menggunakan *range slider* atau input numerik yang disertai konfirmasi.

## Decision

Menerapkan *local cache* dengan sinkronisasi maksimal 30 detik, input numerik 0–100, konfirmasi *pre-submit*, *idempotency key*, RBAC, dan *append-only audit log*.

## Rationale

Keputusan ini bertujuan mengurangi kesalahan input dan transaksi ganda serta menjaga akuntabilitas perubahan nilai.

## Consequences

- **Dampak positif:** Nilai lebih andal dan riwayat perubahan dapat ditelusuri.
- **Dampak negatif dan *trade-off*:** Terdapat langkah tambahan sebelum pengiriman, pengelolaan versi draf, serta kebutuhan alur revisi untuk nilai yang sudah terkunci.

## References

`UC-04`, `QA-02`, `QA-05`, `CON-02`, `CRN-03`; Iterasi 3; melanjutkan ADR 002 pada laporan UTS (PDF): JWT + RBAC.

---

# ADR-004: Deteksi Konflik Jadwal, Change Request, dan Rule Catalog

- **Status:** Diusulkan, menunggu validasi `STK-02`/`STK-03`
- **Tanggal:** 2026-12-26
- **Pengambil Keputusan:** Kelompok-04

## Context

Jadwal sering mengalami bentrok, pergantian penguji masih dilakukan secara manual, dan aturan akademik dapat berubah.

## Alternatives

- Melakukan pemeriksaan jadwal secara manual atau menggunakan deteksi otomatis.
- Menetapkan aturan secara *hardcode* atau menyimpan parameter aturan di basis data.

## Decision

Menerapkan deteksi *time-slot* sebelum publikasi, *workflow* pergantian penguji dengan status, dan *rule catalog*.

## Rationale

Pendekatan ini memungkinkan bentrok diketahui lebih awal dan parameter aturan diperbarui tanpa harus merilis ulang kode inti.

## Consequences

- **Dampak positif:** Riwayat pergantian penguji dapat terekam.
- **Dampak negatif dan *trade-off*:** Sistem bergantung pada ketersediaan data jadwal. Konfigurasi aturan memerlukan validasi dan audit.

## References

`UC-03`, `QA-04`, `QA-06`, `CON-04`, `CRN-04`; Iterasi 4; `R-PENG-01`.
