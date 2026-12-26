# BAB I
## Pendahuluan

### 1.1 Latar belakang dan masalah utama
Layanan Tugas Akhir merupakan bagian dari subsistem *Assignment & Assessment* pada ekosistem *Smart Campus* Universitas Muslim Indonesia (UMI). Layanan ini mendukung siklus akademik mahasiswa tingkat akhir mulai dari pengajuan judul proposal, penetapan pembimbing, pencatatan bimbingan (*logbook*), pengelolaan berkas, penjadwalan seminar/sidang, hingga pencatatan serta verifikasi nilai. Pengguna utamanya meliputi mahasiswa tingkat akhir, dosen pembimbing, dosen penguji, ketua program studi, staf administrasi akademik, dan tim pengelola TI kampus.

Melanjutkan proyek Kelompok I pada tahap UTS, **satu masalah utama** yang paling menghambat layanan saat ini adalah **fragmentasi alur kerja serta keterbatasan integrasi dokumen dan keandalan antarmuka pada sistem berjalan (*tesis app* / *SIMProdi*)**. Pemeriksaan draf, riwayat revisi, persetujuan *logbook*, akses berkas ujian, serta koordinasi jadwal/penguji masih banyak berpindah ke kanal di luar sistem (WhatsApp/*chat*, Berita Acara, dan komunikasi manual).

Dampaknya terasa langsung pada operasional: koordinasi revisi melambat, kontrol nilai yang sensitif dan hilangnya format baris komentar berisiko menurunkan akurasi penilaian, serta perubahan jadwal/SK/penguji menambah beban manual.

Bukti empiris dikumpulkan melalui wawancara langsung terhadap empat responden anonim pada tahap ini:
- **R-MHS-01** (Mahasiswa Tingkat Akhir): Pengajuan web relatif mudah setelah topik siap; kendala unggah sebatas jaringan/ukuran berkas (PDF umumnya lebih ringkas dibanding Word); tantangan utama pada penentuan *scope* dan *novelty*.
- **R-MHS-02** (Mahasiswa Tingkat Akhir): Belum mengalami kegagalan unggah draf atau *crash* pendaftaran; hambatan berada pada pencarian template di situs FIKOM, penempatan kode pengajuan, serta lamanya terbit SK pembimbing; mengusulkan *auto-save* draf untuk mencegah *timeout*.
- **R-PENG-01** (Dosen Penguji): Dokumen ujian belum terintegrasi penuh di sistem (mengandalkan *chat*/Berita Acara); kontrol nilai berbasis *range* mudah bergeser; format baris komentar hilang di sisi mahasiswa; jadwal menguji sering bentrok; pergantian penguji masih manual; belum ada konfirmasi/*approval* sebelum *submit* nilai.
- **R-PEMB-01** (Dosen Pembimbing): *Tesis apps* efektif pada SK, jadwal, dan penilaian ujian, tetapi pemeriksaan draf, riwayat revisi, dan *logbook* masih manual/tersebar; kuota terlihat jelas, namun kesesuaian bidang ilmu menghambat penetapan SK; mengusulkan tombol terima/tolak cepat di *mobile* beserta kerangka pikir.

*Catatan bukti & batasan:* Wawancara langsung dengan staf administrasi akademik dan ketua program studi belum terlaksana pada draf ini; catatan terkait keduanya diperlakukan sebagai **asumsi/triangulasi pra-validasi** (bukan temuan wawancara primer). Angka latensi atau beban puncak pada bab berikutnya merupakan **target desain/asumsi uji**, bukan hasil pengukuran aktual.

### 1.2 Tujuan desain dan jenis proyek (Design Purpose)

| Aspek | Isian |
| :--- | :--- |
| **Tujuan desain** | Merancang ulang arsitektur subsistem *Assignment & Assessment* (Layanan Tugas Akhir UMI) dengan metode *Attribute-Driven Design* (ADD) 3.0 agar kebutuhan fungsional inti (`UC-xx`), atribut kualitas (`QA-xx`), kendala (`CON-xx`), dan *concern* (`CRN-xx`) terpenuhi secara realistis serta terdukung perbandingan alternatif dan evaluasi berbasis bukti. |
| **Jenis proyek** | Perancangan ulang / *brownfield* (kelanjutan Kelompok I dan UTS pada alur aplikasi, integrasi dokumen/penilaian, kontrol akses, dan *deployment*). |
| **Kedalaman desain** | 4 iterasi ADD 3.0, ≥ 2 alternatif konsep per *driver* terpilih, ≥ 3 pola desain, pemetaan *4+1 views* (UML 2.5.1, *context diagram*, *utility tree*, *blueprint*, dan diagram kelas ≥ 3 pola), pemetaan *cloud*, evaluasi ATAM/SAAM, ADR (di laporan dan `/adr`), serta matriks pelacakan. |
| **Kriteria keberhasilan** | Konsistensi ID (`UC-01`, `QA-01`, `CON-01`, `CRN-01`, `ADR-001`) lintas bab/diagram; pembedaan tegas fakta, asumsi, target, dan hasil aktual; anonimisasi data sensitif; tanpa *placeholder*; paket PDF (maks. 30 halaman BAB I–VI) dan repositori lengkap. |

### 1.3 Ruang lingkup dan stakeholder

**Termasuk (*In-Scope*):**
- Pengajuan judul, validasi bidang ilmu/kuota, penetapan pembimbing, dan aksi persetujuan *mobile* (`UC-01`)[cite: 1, 2].
- Repositori draf/revisi terpusat, *logbook* digital, dan *auto-save* formulir (`UC-02`).
- Integrasi dokumen ujian/Berita Acara, deteksi bentrok jadwal, dan alur pergantian penguji (`UC-03`).
- Kontrol input nilai presisi, *preserve formatting* komentar, konfirmasi *pre-submit*, dan *audit log* (`UC-04`).
- Pemodelan *4+1 views*, pemetaan *cloud*, evaluasi ATAM/SAAM, dan dokumentasi ADR.

**Tidak Termasuk (*Out-of-Scope*):**
- Perubahan regulasi akademik, kurikulum, atau kebijakan SK fakultas di luar sistem.
- Integrasi penuh sistem keuangan/SPP di luar pengecekan status kelayakan dasar.
- Pengujian penetrasi aktif terhadap infrastruktur produksi kampus.
- Publikasi data pribadi mentah tanpa anonimisasi serta implementasi produksi penuh seluruh layanan kampus.

| Stakeholder | Peran | Power | Interest | Concern utama |
| :--- | :--- | :--- | :--- | :--- |
| Dosen Pembimbing & Penguji (`STK-01`) | Membimbing, memeriksa draf, menguji, menilai (bukti wawancara langsung: `R-PEMB-01`, `R-PENG-01`) | Tinggi | Tinggi | Integrasi dokumen/BA, kontrol nilai & *pre-submit approval*, format komentar, aksi cepat *mobile* |
| Ketua Program Studi (`STK-02`) | Menetapkan pembimbing, memantau kuota & kelulusan (asumsi/triangulasi; belum diwawancarai)[cite: 1, 2] | Tinggi | Tinggi | Kesesuaian bidang ilmu, kecepatan SK, mitigasi bentrok jadwal, integritas data |
| Staf Administrasi Akademik (`STK-03`) | Verifikasi berkas, jadwal/ruang, rekap nilai (asumsi/triangulasi; belum diwawancarai) | Sedang–Tinggi | Tinggi | Konsistensi template/kode, pengurangan cek ulang, alur perubahan SK/jadwal |
| Mahasiswa Tingkat Akhir (`STK-04`) | Mengajukan judul, *logbook*, unggah draf, daftar sidang (bukti wawancara langsung: `R-MHS-01`, `R-MHS-02`) | Rendah–Sedang | Tinggi | Kejelasan template/kode, *auto-save*/anti-*timeout*, kejelasan status SK & revisi |
| Tim TI / Operasi *Smart Campus* (`STK-05`) | *Deployment*, keamanan, *backup*, *monitoring* (asumsi teknis/ruang lingkup) | Tinggi | Sedang | Stabilitas penyimpanan/antrean, RBAC/*audit log*, biaya & pemeliharaan |

**Peta power/interest dan uraian:** `STK-01` dan `STK-02` berada pada kuadran *Key Player* (Tinggi/Tinggi) karena memengaruhi mutu bimbingan, objektivitas penilaian, kebijakan SK, dan kelulusan. `STK-03` dan `STK-04` memiliki *interest* tinggi pada keandalan alur harian, sedangkan `STK-05` memegang kendali infrastruktur dan biaya operasional (*brownfield*).
