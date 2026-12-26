# BAB II. DRIVER ARSITEKTUR

> **Acuan:** Langkah 1 ADD 3.0 — Identifikasi *Architecturally Significant Requirements* (ASR) berdasarkan bukti wawancara langsung Kelompok I-04 serta pembedaan tegas antara fakta, asumsi, dan target desain.

---

## 2.1 Kebutuhan Fungsional Utama (*Use Case*)

Tidak seluruh fitur layanan tugas akhir memengaruhi struktur arsitektur secara signifikan. Pada bagian ini dipilih *use case* yang paling berdampak pada integrasi modul, alur *state* persetujuan, kontrol akses, atau pemrosesan asinkron.

| ID | Use Case | Aktor Utama | Dampak Arsitektural & Alasan Pemilihan | Rujukan Bukti |
| :--- | :--- | :--- | :--- | :--- |
| **UC-01** | Mengajukan Judul, Menetapkan Pembimbing & Aksi *Mobile* | Mahasiswa, Pembimbing, Prodi | Memerlukan validasi kesesuaian bidang ilmu/kuota, alur status persetujuan (terima/tolak), serta akses kerangka pikir secara cepat dari perangkat *mobile*. | `R-MHS-01`, `R-MHS-02`, `R-PEMB-01` |
| **UC-02** | Mengelola Draf, Riwayat Revisi & *Logbook* Terpusat | Mahasiswa, Pembimbing | Memerlukan penyimpanan dokumen terpusat, *auto-save* draf/input (anti-*timeout*), pelacakan versi revisi, dan persetujuan *logbook* tanpa keluar ke kanal *chat*. | `R-MHS-02`, `R-PEMB-01` |
| **UC-03** | Mengakses Dokumen Ujian & Mengelola Jadwal/Pergantian Penguji | Penguji, Staf Akademik, Prodi | Memerlukan integrasi repositori berkas/BA ke dalam alur ujian, deteksi konflik jadwal, dan alur permintaan/persetujuan pergantian penguji. | `R-PENG-01` |
| **UC-04** | Memvalidasi, Mengonfirmasi (*Pre-Submit*) & Mencatat Nilai Ujian | Penguji, Staf Akademik | Memerlukan kontrol input yang presisi, *preserve formatting* komentar antar-tampilan, gerbang konfirmasi sebelum *submit*, serta *audit trail* perubahan nilai. | `R-PENG-01` |

---

## 2.2 Skenario Atribut Kualitas (ISO/IEC 25010)

Setiap skenario ditulis dengan format enam bagian (sumber, stimulus, artefak, lingkungan, respons, ukuran respons). Nilai ambang batas pada kolom ukuran merupakan **target desain / asumsi perancangan** (bukan hasil pengukuran aktual sistem berjalan) dan wajib diverifikasi pada tahap pengujian/evaluasi.

### QA-01 — *Functional Suitability & Interoperability* (Integrasi Dokumen & Format Komentar)
- **Sumber:** Dosen penguji (`R-PENG-01`) dan mahasiswa/pembimbing (`R-MHS-02`, `R-PEMB-01`).
- **Stimulus:** Penguji mengunggah/membuka berkas sidang serta menyimpan catatan revisi berformat (paragraf/poin) untuk mahasiswa.
- **Artefak:** Layanan *Assignment & Assessment* (repositori dokumen, BA, dan modul penilaian/komentar).
- **Lingkungan:** Operasi normal saat masa ujian/bimbingan aktif.
- **Respons:** Sistem menyajikan dokumen terintegrasi dan mempertahankan struktur format komentar saat tampil di sisi mahasiswa.
- **Ukuran Respons:** 100% berkas sidang/BA dapat diakses melalui antarmuka sistem (tanpa jalur *chat* luar); *formatting* baris/poin terjaga pada tampilan mahasiswa (target desain).

### QA-02 — *Usability / Operability* (Keandalan Input Nilai, *Auto-Save* & *Pre-Submit Approval*)
- **Sumber:** Dosen penguji (`R-PENG-01`) dan mahasiswa (`R-MHS-02`).
- **Stimulus:** Pengguna mengisi formulir panjang atau memasukkan nilai sidang dan menekan tombol kirim.
- **Artefak:** Modul formulir bimbingan/pengajuan dan modul input nilai.
- **Lingkungan:** Koneksi jaringan fluktuatif atau sesi kerja terputus sementara.
- **Respons:** Sistem menyimpan draf secara berkala (*auto-save*), mencegah pergeseran kontrol nilai yang tidak disengaja, dan menampilkan dialog konfirmasi (*pre-submit*) sebelum penguncian.
- **Ukuran Respons:** *Auto-save* setiap ≤ 30 detik tanpa kehilangan input saat *reconnect*; 100% pengiriman nilai melewati konfirmasi eksplisit dengan catatan audit (target desain).

### QA-03 — *Performance Efficiency* (Ketahanan Puncak Pendaftaran & Unggah Dokumen)
- **Sumber:** Asumsi puncak layanan dari proyek UTS/Kelompok I & keluhan latensi/jaringan (`R-MHS-01`, `R-MHS-02`)[cite: 1].
- **Stimulus:** Mahasiswa melakukan pendaftaran seminar/sidang dan mengunggah draf/berkas secara bersamaan pada pembukaan kuota.
- **Artefak:** *API Gateway*, layanan pendaftaran, antrean pemrosesan, dan penyimpanan objek dokumen.
- **Lingkungan:** Beban puncak (*peak hours* pendaftaran akademik).
- **Respons:** Sistem menerima permintaan secara terukur, mengantrekan proses berat secara asinkron, dan meng

![Diagram Utility Tree](../diagram-projek-final/diagram%20Utility%20Tree.drawio.png)
