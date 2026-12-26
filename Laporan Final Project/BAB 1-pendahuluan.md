# BAB I. PENDAHULUAN

---

## 1.1 Latar Belakang

Layanan Tugas Akhir merupakan bagian dari subsistem *Assignment & Assessment* pada ekosistem *Smart Campus* Universitas Muslim Indonesia (UMI). Layanan ini mendukung siklus akademik mahasiswa tingkat akhir mulai dari pengajuan judul proposal, penetapan pembimbing, pencatatan bimbingan (*logbook*), pengelolaan berkas, penjadwalan seminar dan sidang, hingga pencatatan serta verifikasi nilai. Pengguna utamanya meliputi mahasiswa tingkat akhir, dosen pembimbing, dosen penguji, ketua program studi, staf administrasi akademik, dan tim pengelola TI kampus.

Berdasarkan penelusuran lanjutan atas proyek Kelompok I (UTS) dan wawancara langsung yang telah dilaksanakan, **satu masalah utama** yang paling menghambat efektivitas layanan saat ini adalah **fragmentasi alur kerja serta keterbatasan integrasi dokumen dan keandalan antarmuka pada sistem berjalan (*tesis app* / *SIMProdi*)**. Akibatnya, sebagian aktivitas penting—seperti pemeriksaan draf, riwayat revisi, persetujuan *logbook*, penyampaian berkas ujian, serta koordinasi pergantian jadwal/penguji—masih tersebar ke kanal luar sistem (seperti *chat*/WhatsApp, Berita Acara, dan komunikasi manual).

### Ringkasan Bukti Riil (Wawancara Langsung)

Wawancara langsung dilakukan terhadap empat responden riil yang telah dianonimkan sesuai ketentuan laporan:

| Kode Responden | Peran | Metode / Status Bukti | Ringkasan Temuan Utama (Fakta & Kebutuhan) |
| :--- | :--- | :--- | :--- |
| **R-MHS-01** | Mahasiswa Tingkat Akhir | Wawancara langsung | Pengajuan judul melalui web relatif mudah apabila topik sudah siap; kendala unggah sebatas jaringan atau ukuran berkas (PDF umumnya lebih ringkas dibanding Word). Tantangan utama berada pada penentuan *scope* dan *novelty* topik. |
| **R-MHS-02** | Mahasiswa Tingkat Akhir | Wawancara langsung | Belum pernah mengalami kegagalan unggah draf proposal maupun kendala pendaftaran di jam ramai. Hambatan yang dirasakan adalah pencarian template di situs web FIKOM, penempatan kode pengajuan yang membingungkan, serta lamanya terbit SK pembimbing. Responden mengusulkan penyimpanan draf otomatis (*auto-save*) untuk mencegah *timeout*. |
| **R-PENG-01** | Dosen Penguji | Wawancara langsung | Dokumen tugas akhir tidak terintegrasi langsung di sistem (mengandalkan *chat* atau Berita Acara); kontrol input nilai berbasis *range* terlalu sensitif dan mudah bergeser; format baris komentar hilang saat tampil di sisi mahasiswa; jadwal menguji sangat sering bentrok; permintaan pergantian penguji masih manual via prodi; serta belum ada dialog konfirmasi (*approval*) sebelum *submit* nilai. |
| **R-PEMB-01** | Dosen Pembimbing | Wawancara langsung | *Tesis apps* efektif untuk SK, jadwal, dan penilaian ujian, tetapi pemeriksaan draf, riwayat revisi, dan persetujuan *logbook* masih manual melalui WhatsApp/paraf. Informasi kuota bimbingan sudah jelas, namun penetapan SK kerap terhambat bila bidang ilmu tidak sesuai. Responden mengusulkan tombol terima/tolak cepat pada tampilan *mobile* beserta akses kerangka pikir. |

*Catatan status bukti:* Wawancara langsung dengan **Staf Administrasi Akademik (`STK-03`)** dan **Ketua Program Studi (`STK-02`)** belum terlaksana pada penyusunan draf ini. Oleh karena itu, perspektif kedua peran tersebut dicatat secara jujur sebagai **asumsi/triangulasi pra-validasi** (bukan temuan wawancara primer) dan dijadwalkan untuk diverifikasi pada tahap lanjutan sebelum pengumpulan akhir. Angka latensi maupun beban puncak pada bab berikutnya diperlakukan sebagai **target desain/asumsi uji**, bukan klaim pengukuran aktual sistem berjalan.

### Dampak Operasional
1. **Lambatnya koordinasi bimbingan dan ujian:** Draf, revisi, dan *logbook* yang tersebar di luar sistem memperlambat pelacakan progres mahasiswa dan verifikasi kelengkapan berkas.
2. **Risiko kesalahan penilaian dan revisi:** Kontrol nilai yang sensitif, hilangnya pemformatan komentar, serta ketiadaan konfirmasi *pre-submit* berpotensi menurunkan akurasi nilai dan pemahaman mahasiswa atas catatan revisi.
3. **Beban kerja administratif manual:** Penanganan bentrok jadwal, pergantian penguji, dan perubahan SK pembimbing masih mengandalkan koordinasi manual lintas pihak.

---

## 1.2 Tujuan Desain

- **Tujuan Utama:** Merancang ulang arsitektur subsistem *Assignment & Assessment* (Layanan Tugas Akhir UMI) menggunakan metode ***Attribute-Driven Design* (ADD) 3.0** sehingga kebutuhan fungsional inti (`UC-xx`), atribut kualitas (`QA-xx`), kendala (`CON-xx`), dan *concern* (`CRN-xx`) terpenuhi secara realistis serta dapat dipertahankan melalui perbandingan alternatif dan evaluasi berbasis bukti.
- **Jenis Proyek:** **Perancangan ulang (*brownfield*)** — melanjutkan artefak proyek Kelompok I pada tahap UTS (U1–U7) dengan fokus menutup celah integrasi dokumen, keandalan formulir/penilaian, kontrol akses berbasis peran, dan kesiapan *deployment*.
- **Alasan Pemilihan Pendekatan:** Fondasi proses akademik sudah berjalan pada sistem eksisting, sehingga pendekatan *brownfield* memungkinkan integrasi bertahap melalui adaptor tanpa memutus layanan akademik yang sedang aktif (*big-bang rewrite*).
- **Kedalaman Desain:** Mencakup 3–4 iterasi ADD 3.0, perbandingan minimal dua alternatif konsep per *driver* terpilih, penerapan minimal tiga pola desain, pemetaan *4+1 architectural views* berbasis UML 2.5.1, *context diagram*, *utility tree*, *blueprint* arsitektur, pemetaan *cloud*, evaluasi ATAM/SAAM, serta *Architecture Decision Record* (ADR).
- **Kriteria Keberhasilan:** Konsistensi ID (`UC-01`, `QA-01`, `CON-01`, `CRN-01`, `ADR-001`) di seluruh bab dan diagram, pembedaan tegas antara fakta, asumsi, target, dan hasil aktual, keterlacakan penuh *driver* prioritas tinggi, serta kelengkapan paket PDF dan repositori GitHub.

---

## 1.3 Ruang Lingkup dan Pemangku Kepentingan (*Stakeholder*)

### A. Ruang Lingkup Perancangan

| Termasuk (*In-Scope*) | Tidak Termasuk (*Out-of-Scope*) |
| :--- | :--- |
| Pengajuan judul, validasi bidang ilmu/kuota, penetapan pembimbing, dan aksi persetujuan *mobile* | Perubahan regulasi akademik, kurikulum, atau kebijakan SK fakultas di luar sistem |
| Repositori draf/revisi terpusat, *logbook* digital, dan *auto-save* formulir | Integrasi penuh sistem keuangan/SPP di luar pengecekan status kelayakan dasar |
| Integrasi dokumen ujian/BA, deteksi konflik jadwal, dan alur pergantian penguji | Pengujian penetrasi aktif terhadap infrastruktur produksi kampus |
| Validasi kontrol input nilai, konsistensi format komentar, konfirmasi *pre-submit*, dan *audit log* | Publikasi data pribadi narasumber atau mahasiswa tanpa anonimisasi |
| Pemodelan *4+1 views* (UML 2.5.1), pemetaan *cloud*, evaluasi ATAM/SAAM, serta dokumentasi ADR | Pembangunan penuh (*full production coding*) seluruh layanan kampus |

### B. Pemetaan Pemangku Kepentingan (*Stakeholder*)

| ID | Stakeholder | Peran | *Power / Interest* | Status Bukti | *Concern* Utama | Alasan Penempatan |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **STK-01** | Dosen Pembimbing & Penguji | Membimbing, memeriksa draf, menguji, dan memberi nilai | **Tinggi / Tinggi** (*Key Player*) | Wawancara langsung (`R-PEMB-01`, `R-PENG-01`) | Integrasi dokumen/BA, kontrol nilai presisi & *pre-submit approval*, format komentar rapi, dan aksi cepat *mobile* | Berpengaruh langsung terhadap mutu bimbingan, objektivitas penilaian, dan kelancaran sidang. |
| **STK-02** | Ketua Program Studi | Menetapkan pembimbing, memantau kuota & kelulusan | **Tinggi / Tinggi** (*Key Player*) | Asumsi/triangulasi (belum diwawancarai) | Kesesuaian bidang ilmu pembimbing, kecepatan penerbitan SK, mitigasi bentrok jadwal, dan akuntabilitas data | Pemegang kewenangan kebijakan akademik dan tata kelola kelulusan di tingkat prodi. |
| **STK-03** | Staf Administrasi Akademik | Memverifikasi berkas, jadwal/ruang, dan rekap nilai | **Sedang–Tinggi / Tinggi** | Asumsi/triangulasi (belum diwawancarai) | Kejelasan template dan kode pengajuan, pengurangan koordinasi manual perubahan SK/jadwal, serta audit rekap nilai | Operator harian yang paling terdampak *bottleneck* administratif. |
| **STK-04** | Mahasiswa Tingkat Akhir | Mengajukan judul, *logbook*, unggah draf, dan daftar sidang | **Rendah–Sedang / Tinggi** | Wawancara langsung (`R-MHS-01`, `R-MHS-02`) | Kejelasan template dan kode pengajuan, pencegahan *timeout* (*auto-save* draf), kejelasan status SK & revisi | Pengguna akhir dengan volume transaksi terbesar sepanjang siklus tugas akhir. |
| **STK-05** | Tim TI / Operasi *Smart Campus* | *Deployment*, keamanan, *backup*, dan *monitoring* | **Tinggi / Sedang** | Asumsi teknis / ruang lingkup | Stabilitas penyimpanan dan antrean, RBAC/*audit log*, kemudahan pemeliharaan, serta efisiensi biaya *cloud* | Menentukan kelayakan operasional, keamanan, dan keberlanjutan infrastruktur sistem. |
