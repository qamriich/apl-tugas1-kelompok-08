# BAB II. Driver Arsitektur (Langkah 1 ADD)

<!-- PIC: Nur Syifa Ainina (T03, T04, T05), Selma Lia Putri (T10) · target 4 halaman -->
<!-- Pakai ID dan nama dari final/kamus-nama.md -->

## 2.1 Kebutuhan fungsional utama (Primary Functionality)

<!-- PIC: Syifa (T03) -->

Kebutuhan fungsional diturunkan dari hasil wawancara (Lampiran B) dan dirumuskan sebagai sembilan use case. Gambaran hubungan aktor dan use case ada pada use case diagram (subbab 4.1.4).

| ID | Use case | Aktor | Deskripsi singkat |
|---|---|---|---|
| UC-01 | Melihat Katalog Kamar dan Tarif | Calon Penghuni, Penghuni | Melihat kamar kosong, tarif, dan fasilitas per lantai |
| UC-02 | Mendaftar Kamar | Calon Penghuni | Memilih kamar yang tersedia dan mengirim formulir pendaftaran |
| UC-03 | Membayar Sewa | Penghuni, Sistem Keuangan UMI | Melihat tagihan dan membayar; pembayaran diverifikasi Sistem Keuangan UMI |
| UC-04 | Membuat Tiket Pengaduan | Penghuni | Melaporkan kerusakan fasilitas dan menerima nomor tiket |
| UC-05 | Memantau Status Tiket | Penghuni | Melihat status tiket: Diterima, Diproses, atau Selesai |
| UC-06 | Memverifikasi Pendaftaran | Pengelola | Memeriksa data pendaftaran yang masuk |
| UC-07 | Menindaklanjuti Pengaduan | Pengelola | Memproses tiket dan mengubah statusnya |
| UC-08 | Mengelola Data Kamar | Pengelola | Mengubah data kamar, tarif, dan status ketersediaan |
| UC-09 | Login | Semua aktor manusia | Masuk ke sistem sesuai peran |

**Use case utama (*primary functionality*)** adalah use case yang paling memengaruhi struktur, interaksi, atau integrasi sistem:

| Use case | Alasan berdampak pada arsitektur |
|---|---|
| **UC-02** Mendaftar Kamar | Terjadi serentak saat kuota dibuka; menentukan cara sistem menampung lonjakan dan mencegah satu kamar dipesan dua orang (QA-01) |
| **UC-01** Melihat Katalog Kamar dan Tarif | Paling sering diakses, termasuk saat masa pendaftaran; menentukan cara data kamar dibaca dengan cepat (QA-02) |
| **UC-04** Membuat Tiket Pengaduan | Laporan tidak boleh hilang; menentukan cara penyimpanan data yang andal (QA-03) |
| **UC-03** Membayar Sewa | Satu-satunya use case yang melibatkan sistem lain (Sistem Keuangan UMI); menentukan titik integrasi |
| **UC-09** Login | Dipakai semua use case kecuali UC-01; menentukan pemisahan hak akses per peran |

## 2.2 Skenario atribut kualitas

<!-- PIC: Selma (T10) -->

Skenario atribut kualitas menerjemahkan tiga kebutuhan kualitas utama dari hasil wawancara menjadi pernyataan yang dapat diukur. Atribut kualitas mengacu pada model kualitas produk ISO/IEC 25010. Setiap skenario disusun dengan enam elemen dan sengaja **tidak menyebut solusi teknis**. Solusinya baru dipilih pada iterasi ADD di BAB III.

**QA-01: Kinerja pendaftaran serentak** (*Performance Efficiency*: time behaviour, capacity)

| Elemen | Isi |
|---|---|
| Sumber stimulus | Calon Penghuni |
| Stimulus | 500 calon penghuni mengirim formulir pendaftaran kamar secara bersamaan saat kuota dibuka |
| Artefak | Fungsi pendaftaran kamar (UC-02) dan data ketersediaan kamar |
| Lingkungan | Beban puncak, pada hari pembukaan pendaftaran |
| Respons | Sistem menerima semua formulir, memprosesnya tanpa kehilangan data, dan tidak memberikan satu kamar kepada dua pendaftar |
| Ukuran respons | Waktu tanggap halaman pendaftaran < 2 detik; *downtime* 0% selama masa pendaftaran; 0 kasus pemesanan ganda |

**QA-02: Kemudahan akses katalog kamar dan tarif** (*Usability*, disebut *Interaction Capability* pada ISO/IEC 25010:2023: operability, learnability)

| Elemen | Isi |
|---|---|
| Sumber stimulus | Calon Penghuni dan Penghuni |
| Stimulus | Pengguna mencari kamar kosong dan tarif sewa di setiap lantai |
| Artefak | Halaman utama dan katalog kamar (UC-01) |
| Lingkungan | Operasi normal maupun masa pendaftaran; diakses dari komputer atau smartphone |
| Respons | Sistem menampilkan ketersediaan kamar dan tarif per lantai tanpa perlu menghubungi staf |
| Ukuran respons | Informasi ditemukan dalam maksimal 3 klik dari halaman utama; waktu muat < 1,5 detik |

**QA-03: Keandalan pencatatan tiket pengaduan** (*Reliability*: fault tolerance, recoverability)

| Elemen | Isi |
|---|---|
| Sumber stimulus | Penghuni |
| Stimulus | Penghuni mengirim laporan kerusakan fasilitas |
| Artefak | Fungsi pembuatan tiket pengaduan (UC-04) dan data tiket |
| Lingkungan | Operasi normal, beberapa penghuni aktif bersamaan; termasuk kondisi ketika terjadi gangguan server saat penyimpanan |
| Respons | Sistem menyimpan laporan secara utuh, memberi nomor tiket dan status awal, atau memberi tahu penghuni bahwa pengiriman gagal sehingga dapat dikirim ulang. Tidak ada laporan yang tersimpan setengah. |
| Ukuran respons | Keberhasilan pencatatan ≥ 99,99%; 0% laporan yang sudah dikonfirmasi hilang |

**Status angka pada skenario**

Sesuai ketentuan untuk membedakan fakta, asumsi, dan target:

| Angka | Status | Keterangan |
|---|---|---|
| Layanan saat ini lewat staf dan WhatsApp, laporan sulit dilacak | **Fakta** | Hasil wawancara (Lampiran B, `/bukti-data`) |
| 500 pendaftar serentak | **Asumsi** | Perkiraan beban puncak; belum ada data jumlah pendaftar per periode. Akan diperbarui berdasarkan data lapangan (T01). |
| < 2 detik, *downtime* 0%, 0 pemesanan ganda | **Target** | Ditetapkan tim sebagai batas layanan yang dapat diterima |
| ≤ 3 klik, < 1,5 detik | **Target** | Ditetapkan tim |
| ≥ 99,99%, 0% laporan hilang | **Target** | Ditetapkan tim |

Belum ada angka yang berstatus **hasil aktual**, karena sistem belum dibangun. Cara pembuktiannya dibahas pada evaluasi (BAB V).

### 2.2.1 Utility tree (prioritas)

![Gambar 2.x Utility tree Sistem Informasi Layanan Rusunawa Terpadu](../diagram/03-utility-tree.png)

*Gambar 2.x Utility tree Sistem Informasi Layanan Rusunawa Terpadu.*

Utility tree menyusun atribut kualitas menjadi penyempurnaan (*refinement*) dan skenario. Setiap skenario diberi nilai (kepentingan bisnis, kesulitan teknis) dengan skala H (tinggi), M (sedang), L (rendah).

| Skenario | Kepentingan bisnis | Kesulitan teknis | Alasan |
|---|---|---|---|
| QA-01 | **H** | **H** | Jika sistem gagal saat pendaftaran dibuka, layanan utama Rusunawa lumpuh dan calon penghuni dirugikan. Menangani ratusan permintaan serentak tanpa pemesanan ganda membutuhkan rancangan khusus. |
| QA-02 | **M** | **H** | Katalog yang lambat mengganggu, tetapi tidak menghentikan layanan; pengguna masih dapat mencoba lagi. Sulit karena katalog harus tetap cepat saat masa pendaftaran dan datanya harus selalu sesuai ketersediaan kamar sebenarnya. |
| QA-03 | **H** | **M** | Laporan yang hilang mengulang masalah utama layanan saat ini (laporan tenggelam di WhatsApp). Teknik penyimpanan yang andal sudah tersedia dan umum dipakai, sehingga kesulitannya sedang. |

**Urutan prioritas:** QA-01 (H,H) → QA-03 (H,M) → QA-02 (M,H). Skenario dengan kepentingan bisnis tinggi didahulukan. Urutan ini dipakai sebagai urutan penanganan driver pada iterasi ADD (BAB III).

## 2.3 Kendala (Constraints)

<!-- PIC: Syifa (T04) -->

Kendala adalah batasan yang tidak dapat dipilih atau ditawar oleh tim perancang. Preferensi tim, misalnya pemakaian framework tertentu, tidak dimasukkan sebagai kendala, tetapi dicatat sebagai asumsi pada iterasi ADD.

| ID | Kendala | Sumber | Status | Dampak pada desain |
|---|---|---|---|---|
| CON-01 | Sistem harus berbasis web dan dapat diakses dari komputer maupun smartphone | Wawancara: mahasiswa meminta platform online; akses informasi selama ini lewat smartphone | Fakta | Antarmuka Web Frontend yang responsif; tidak ada aplikasi mobile native |
| CON-02 | Pembayaran harus diverifikasi melalui Sistem Keuangan UMI yang sudah ada | Kebijakan pengelolaan keuangan kampus | Fakta; ketersediaan API **belum dikonfirmasi** | Payment Service terhubung ke Sistem Keuangan UMI; dirancang dengan cadangan verifikasi manual |
| CON-03 | Sistem dijalankan di server sewaan, karena UMI belum memiliki pusat data sendiri | Keterangan informal; layanan kampus lain juga memakai server sewaan | Asumsi, belum diverifikasi IT UMI | Model penerapan public cloud (IaaS) pada subbab 4.3 |
| CON-04 | Data pribadi mahasiswi harus dilindungi | UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi | Fakta | Hak akses per peran, enkripsi koneksi, akses terbatas ke data pribadi (4.3.4) |

## 2.4 Concern arsitektural

<!-- PIC: Syifa (T04) -->

Concern adalah kebutuhan desain yang tidak muncul sebagai use case atau skenario kualitas tertentu, tetapi tetap harus ditangani oleh arsitektur.

| ID | Concern | Alasan | Ditangani pada |
|---|---|---|---|
| CRN-01 | Hak akses per peran (Calon Penghuni, Penghuni, Pengelola) | Data pendaftaran, pembayaran, dan pengaduan hanya boleh diakses pihak yang berwenang | Iterasi 1: Auth Service (IAuth) |
| CRN-02 | Pencatatan log dan pemantauan sistem | Alur pendaftaran yang asinkron sulit ditelusuri tanpa log; panjang antrean perlu dipantau | Subbab 4.3.5 |
| CRN-03 | Penanganan kesalahan dan pemberitahuan kegagalan ke pengguna | Pengguna harus tahu jika pendaftaran ditolak atau pengiriman laporan gagal agar dapat mengulang | Iterasi 2 dan 3 (notifikasi hasil, pembatalan transaksi) |
| CRN-04 | Pencadangan dan pemulihan data | Data pendaftaran, pembayaran, dan pengaduan tidak boleh hilang jika server bermasalah | Subbab 4.3.5 |

## 2.5 Daftar driver terpilih

<!-- PIC: Syifa (T05) -->

Seluruh driver dikumpulkan menjadi satu daftar. Prioritas skenario kualitas mengikuti utility tree (subbab 2.2.1). Status awal adalah status sebelum iterasi ADD dimulai; status akhir dirangkum pada subbab 3.5 dan matriks pelacakan (5.3).

| ID | Driver | Jenis | Prioritas | Status awal | Direncanakan pada |
|---|---|---|---|---|---|
| QA-01 | Kinerja pendaftaran serentak | Skenario kualitas | Tinggi (H,H) | Belum ditangani | Iterasi 2 |
| QA-03 | Keandalan pencatatan tiket pengaduan | Skenario kualitas | Tinggi (H,M) | Belum ditangani | Iterasi 3 |
| QA-02 | Kemudahan akses katalog kamar dan tarif | Skenario kualitas | Sedang (M,H) | Belum ditangani | Iterasi 4 |
| UC-02 | Mendaftar Kamar | Use case utama | Tinggi | Belum ditangani | Iterasi 1–2 |
| UC-01 | Melihat Katalog Kamar dan Tarif | Use case utama | Tinggi | Belum ditangani | Iterasi 1, 4 |
| UC-04 | Membuat Tiket Pengaduan | Use case utama | Tinggi | Belum ditangani | Iterasi 1, 3 |
| UC-03 | Membayar Sewa | Use case utama | Tinggi | Belum ditangani | Iterasi 1, 3 |
| UC-09 | Login | Use case utama | Tinggi | Belum ditangani | Iterasi 1 |
| UC-05, UC-06, UC-07, UC-08 | Use case pendukung | Use case | Sedang | Belum ditangani | Iterasi 1, 3, 4 |
| CON-01 | Berbasis web dan responsif | Kendala | Wajib | Belum ditangani | Iterasi 1 |
| CON-02 | Verifikasi pembayaran melalui Sistem Keuangan UMI | Kendala | Wajib | Belum ditangani | Iterasi 3 |
| CON-03 | Server sewaan | Kendala (asumsi) | Wajib | Belum ditangani | Subbab 4.3 |
| CON-04 | Pelindungan data pribadi | Kendala | Wajib | Belum ditangani | Iterasi 1, subbab 4.3.4 |
| CRN-01 | Hak akses per peran | Concern | Tinggi | Belum ditangani | Iterasi 1 |
| CRN-02 | Log dan pemantauan | Concern | Sedang | Belum ditangani | Subbab 4.3.5 |
| CRN-03 | Penanganan kesalahan | Concern | Sedang | Belum ditangani | Iterasi 2–3 |
| CRN-04 | Pencadangan dan pemulihan | Concern | Tinggi | Belum ditangani | Subbab 4.3.5 |
