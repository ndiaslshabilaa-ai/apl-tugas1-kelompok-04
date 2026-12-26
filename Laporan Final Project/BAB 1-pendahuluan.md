# BAB I. PENDAHULUAN
---

## 1.1 Latar Belakang

Layanan Tugas Akhir merupakan bagian dari subsistem *Assignment & Assessment* pada platform *Smart Campus* Universitas Muslim Indonesia (UMI). Layanan ini mendukung pengelolaan siklus tugas akhir mahasiswa mulai dari pengajuan judul proposal, penetapan pembimbing, pencatatan bimbingan (*logbook*), pengelolaan berkas, penjadwalan seminar/sidang, hingga pencatatan dan verifikasi nilai. Pengguna utamanya meliputi mahasiswa tingkat akhir, dosen pembimbing, dosen penguji, ketua program studi, staf administrasi akademik, serta tim pengelola TI kampus.

Berdasarkan penelusuran awal dan wawancara langsung yang telah dilakukan kelompok, **masalah utama** yang paling memengaruhi efektivitas layanan saat ini adalah **fragmentasi alur kerja serta keterbatasan integrasi dan keandalan antarmuka pada sistem berjalan (*tesis app* / *SIMProdi*)**, sehingga dokumen bimbingan/ujian, riwayat revisi, persetujuan, dan proses penjadwalan masih banyak bergantung pada kanal di luar sistem (seperti *chat*/WhatsApp, Berita Acara, dan koordinasi manual).

### Ringkasan Bukti Empiris (Wawancara Langsung)

| Kode | Peran | Status Bukti | Temuan Utama (Fakta & Kebutuhan Responden) |
| :--- | :--- | :--- | :--- |
| **R-MHS-01** | Mahasiswa Tingkat Akhir | Wawancara langsung | Pengajuan judul via web relatif mudah setelah topik siap; kendala unggah sebatas jaringan/ukuran berkas (PDF umumnya lebih ringkas dari Word). Tantangan terbesar ada pada penentuan *scope* dan *novelty* topik. |
| **R-MHS-02** | Mahasiswa Tingkat Akhir | Wawancara langsung | Belum mengalami kegagalan unggah draf proposal atau *crash* pendaftaran; kendala terasa pada pencarian template di web FIKOM, penempatan kode pengajuan, lamanya SK pembimbing, serta kebutuhan *auto-save* draf agar tidak rawan *timeout*. |
| **R-PENG-01** | Dosen Penguji | Wawancara langsung | Dokumen tugas akhir belum terintegrasi penuh di sistem (mengandalkan *chat*/BA); kontrol input nilai berbasis *range* mudah bergeser; pemformatan baris komentar hilang di sisi mahasiswa; jadwal menguji sering bentrok; pergantian penguji masih manual; belum ada konfirmasi/*approval* sebelum *submit* nilai. |
| **R-PEMB-01** | Dosen Pembimbing | Wawancara langsung | Sistem berjalan kuat pada SK, jadwal, dan penilaian ujian, namun pemeriksaan draf, riwayat revisi, dan persetujuan *logbook* masih manual/tersebar. Kuota bimbingan terlihat jelas, tetapi kesesuaian bidang ilmu menghambat penetapan SK; dibutuhkan aksi cepat terima/tolak beserta kerangka pikir saat *mobile*. |

*Catatan pemisahan bukti:* Wawancara langsung untuk **Staf Administrasi Akademik (`STK-03`)** dan **Ketua Program Studi (`STK-02`)** belum terlaksana pada tahap ini; catatan terkait kedua peran tersebut pada laporan ini diperlakukan sebagai **asumsi/triangulasi pra-validasi** (bukan temuan wawancara primer) dan akan diperbarui di **Lampiran B** bila wawancara susulan selesai sebelum pengumpulan akhir. Angka beban puncak/latensi pada bab berikutnya ditetapkan sebagai **target desain/asumsi uji**, bukan klaim pengukuran aktual.

### Dampak Operasional
- Memperlambat koordinasi revisi dan verifikasi kelengkapan berkas antara mahasiswa, pembimbing, dan penguji.
- Meningkatkan risiko kesalahan input nilai, hilangnya format catatan revisi, serta keraguan saat *submit* tanpa konfirmasi.
- Menambah beban koordinasi manual pada perubahan jadwal, pergantian penguji, dan penerbitan SK.

---

## 1.2 Tujuan Desain

- **Tujuan:** Merancang ulang arsitektur subsistem *Assignment & Assessment* (Layanan Tugas Akhir UMI) menggunakan **ADD 3.0** agar kebutuhan fungsional inti, atribut kualitas, kendala, dan *concern* terpenuhi secara realistis serta dapat dipertahankan melalui perbandingan alternatif dan evaluasi berbasis bukti.
- **Jenis Proyek:** Perancangan ulang / *brownfield* (kelanjutan proyek Kelompok I dan UTS pada alur aplikasi, integrasi dokumen/penilaian, kontrol akses, dan *deployment*).
- **Alasan:** Fondasi proses akademik sudah ada pada sistem berjalan, sehingga perancangan difokuskan menutup celah integrasi, keandalan transaksi/form, ketertelusuran audit, dan keterpeliharaan modul.
- **Kedalaman Desain:** Mencakup 3–4 iterasi ADD 3.0, ≥ 2 alternatif konsep per *driver* terpilih, ≥ 3 pola desain, pemetaan *4+1 views* (diagram UML 2.5.1, *context diagram*, *utility tree*, dan *blueprint* arsitektur), pemetaan *cloud*, evaluasi ATAM/SAAM, serta ADR.
- **Kriteria Keberhasilan:** Konsistensi ID (`UC-xx`, `QA-xx`, `CON-xx`, `CRN-xx`, `ADR-xxx`) lintas bab/diagram, pembedaan tegas antara fakta/asumsi/target/hasil, serta kelengkapan paket PDF dan repositori.

---

## 1.3 Ruang Lingkup dan Pemangku Kepentingan (*Stakeholder*)

### A. Ruang Lingkup

| Termasuk (*In-Scope*) | Tidak Termasuk (*Out-of-Scope*) |
| :--- | :--- |
| Pengajuan judul, penetapan pembimbing, *logbook* bimbingan, dan repositori draf/revisi terpusat | Perubahan regulasi akademik, kurikulum, atau SK fakultas di luar sistem |
| Pendaftaran seminar/sidang, validasi berkas dasar, penjadwalan, dan penanganan pergantian/konflik | Integrasi penuh sistem keuangan/SPP di luar pengecekan status kelayakan |
| Input nilai dengan validasi kontrol, *preserve formatting* komentar, konfirmasi *pre-submit*, dan jejak audit | Pengujian penetrasi aktif terhadap infrastruktur produksi kampus |
| Kontrol akses berbasis peran, *4+1 views*, pemetaan *cloud*, evaluasi ATAM/SAAM, dan ADR | Publikasi data pribadi mentah tanpa anonimisasi |

### B. Pemetaan Pemangku Kepentingan

| ID | Stakeholder | Peran | Power / Interest | Status Bukti | Concern Utama | Alasan Penempatan |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **STK-01** | Dosen Pembimbing & Penguji | Membimbing, memeriksa draf, menguji, menilai | **Tinggi / Tinggi** (*Key Player*) | Tervalidasi (`R-PENG-01`, `R-PEMB-01`) | Integrasi dokumen, kontrol nilai & *approval*, format komentar, *mobile review* | Menentukan mutu bimbingan, objektivitas penilaian, dan kelancaran sidang. |
| **STK-02** | Ketua Program Studi | Menetapkan pembimbing, memantau kuota & kelulusan | **Tinggi / Tinggi** (*Key Player*) | Asumsi/triangulasi (belum diwawancarai) | Kesesuaian bidang ilmu, kecepatan SK, mitigasi bentrok jadwal, integritas data | Memiliki kewenangan struktural atas kebijakan prodi dan kelulusan. |
| **STK-03** | Staf Administrasi Akademik | Verifikasi berkas, jadwal/ruang, rekap nilai | **Sedang–Tinggi / Tinggi** | Asumsi/triangulasi (belum diwawancarai) | Konsistensi template/kode, pengurangan cek ulang, alur perubahan SK/jadwal | Operator harian yang paling terdampak *bottleneck* administratif. |
| **STK-04** | Mahasiswa Tingkat Akhir | Mengajukan judul, *logbook*, unggah draf, daftar sidang | **Rendah–Sedang / Tinggi** | Tervalidasi (`R-MHS-01`, `R-MHS-02`) | Kejelasan template/kode, *auto-save*/anti-*timeout*, status pengajuan & SK | Pengguna dengan volume transaksi terbesar sepanjang siklus tugas akhir. |
| **STK-05** | Tim TI / Operasi *Smart Campus* | *Deployment*, keamanan, *backup*, *monitoring* | **Tinggi / Sedang** | Asumsi teknis/ruang lingkup | Stabilitas penyimpanan/antrean, RBAC/audit log, biaya & pemeliharaan | Menentukan kelayakan operasional, keamanan, dan biaya infrastruktur. |
