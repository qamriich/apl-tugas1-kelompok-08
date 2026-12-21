# BAB III. Iterasi ADD 3.0 (Langkah 2–7)

<!-- PIC: Selma Lia Putri (T11, T12) · target 5 halaman -->

## 3.1 Peta iterasi

<!-- PIC: Selma (T11) -->

Rancangan disusun dengan metode Attribute-Driven Design (ADD) 3.0. Karena layanan Rusunawa belum memiliki sistem informasi, proyek ini termasuk jenis ***greenfield***: rancangan dimulai dari nol. Langkah 1 ADD (meninjau masukan dan menetapkan driver) sudah dilakukan pada BAB II. Langkah 2–7 diulang dalam empat iterasi:

- **Langkah 2:** menetapkan tujuan iterasi dan driver yang ditangani.
- **Langkah 3:** memilih elemen sistem yang dirancang.
- **Langkah 4:** memilih konsep desain, dengan membandingkan minimal dua alternatif.
- **Langkah 5:** menginstansiasi elemen, yaitu menentukan komponen, tanggung jawab, dan antarmukanya.
- **Langkah 6:** membuat sketsa *views* dan mencatat keputusan.
- **Langkah 7:** meninjau status driver (sudah, sebagian, atau belum tertangani).

Iterasi pertama membentuk struktur keseluruhan sistem. Iterasi berikutnya menangani skenario kualitas sesuai urutan prioritas pada utility tree (subbab 2.2.1): QA-01, lalu QA-03, lalu QA-02.

| Iterasi | Tujuan | Driver | Elemen yang dirancang | Konsep desain yang dipertimbangkan | Keluaran |
|---|---|---|---|---|---|
| **1** | Menetapkan struktur keseluruhan sistem | UC-01–UC-09; kendala sistem berbasis web dan integrasi Sistem Keuangan UMI; concern hak akses | Sistem secara keseluruhan | Gaya arsitektur: Monolithic, Microservices, Modular monolith; pola Layered | Pembagian lapisan dan modul, Web Frontend dan enam komponen layanan, Auth Service (IAuth), sketsa awal blueprint |
| **2** | Menangani pendaftaran serentak | **QA-01**, UC-02 | Alur pendaftaran: Registration Service dan penyimpanan pendaftaran | Taktik *Manage Demand* (antrean); alternatif: tulis langsung dengan penguncian baris, antrean Redis, antrean RabbitMQ; pola Event-Driven | RabbitMQ, Registration Worker, antarmuka IRoom untuk cek kamar, **ADR-004** |
| **3** | Menjamin tiket pengaduan dan pembayaran tercatat andal | **QA-03**, UC-03, UC-04, UC-05; kendala integrasi Sistem Keuangan UMI | Ticket Service, Payment Service, MySQL Database | Taktik transaksi; alternatif: transaksi ACID MySQL, basis data NoSQL, antrean asinkron; integrasi: REST API vs unggah bukti bayar manual | Transaksi ACID untuk tiket dan pembayaran, ITicket, IPayment, INotification, sambungan REST API ke Sistem Keuangan UMI, **ADR-005** (bagian tiket) |
| **4** | Mempercepat akses katalog kamar dan tarif | **QA-02**, UC-01, UC-08 | Room Service dan penyimpanan data kamar | Taktik *Maintain Multiple Copies of Data* (cache); alternatif: baca langsung MySQL dengan indeks, cache Redis, halaman statis berkala | Redis Cache dengan pola *cache-aside* dan pembaruan cache, **ADR-005** (bagian katalog), blueprint final |

Hasil akhir keempat iterasi digambarkan pada BAB IV: blueprint (4.1.2), component diagram (4.1.6), dan deployment diagram (4.1.11). Status setiap driver setelah iterasi terakhir dirangkum pada matriks pelacakan (5.3).

<!-- ID kendala (CON) dan concern (CRN) menunggu BAB II (Syifa, T04). Setelah ada, ganti deskripsi kendala/concern pada kolom Driver dengan ID-nya. -->

## 3.2 Catatan iterasi 1: struktur keseluruhan sistem

<!-- PIC: Selma (T12) -->

**Langkah 2 – Tujuan dan driver.** Menetapkan struktur awal sistem yang mampu menampung semua use case utama (UC-01–UC-09), memenuhi kendala sistem berbasis web dan integrasi dengan Sistem Keuangan UMI, serta menangani concern hak akses per peran. Struktur ini juga harus menyisakan ruang untuk menangani QA-01, QA-02, dan QA-03 pada iterasi berikutnya.

**Langkah 3 – Elemen.** Sistem secara keseluruhan (proyek *greenfield*).

**Langkah 4 – Konsep desain.**

| Alternatif | Kelebihan | Kekurangan |
|---|---|---|
| A. Monolithic biasa (satu aplikasi, tanpa pembagian modul yang tegas) | Paling sederhana untuk dibangun dan dipasang | Kode cepat saling bergantung; sulit menambah pemrosesan khusus untuk pendaftaran serentak tanpa mengubah seluruh aplikasi |
| B. Microservices (setiap layanan menjadi aplikasi dan server terpisah) | Setiap layanan dapat diskalakan sendiri | Terlalu rumit dan mahal untuk skala Rusunawa: banyak server, komunikasi antarlayanan lewat jaringan, pemantauan lebih sulit |
| **C. Modular monolith + Event-Driven untuk alur tertentu** | Satu aplikasi yang mudah dipasang, tetapi modulnya terpisah jelas lewat antarmuka; alur yang berat (pendaftaran) dapat dipisah ke pemrosesan asinkron | Disiplin pembagian modul harus dijaga; perlu komponen tambahan untuk alur asinkron |

**Pilihan: C.** Rasional: kebutuhan kualitas yang berat hanya ada pada alur tertentu (pendaftaran), sehingga tidak perlu memecah seluruh sistem menjadi microservices. Pembagian modul yang tegas menjaga *loose coupling*, dan pemrosesan asinkron dapat ditambahkan khusus untuk pendaftaran pada iterasi 2. Setiap modul memakai pola **Layered** (presentasi, logika bisnis, akses data).

**Asumsi:** aplikasi dibangun dengan framework Laravel (PHP) karena umum dipakai dan mendukung antrean serta cache. Asumsi ini dapat diganti framework lain tanpa mengubah struktur arsitektur.

**Langkah 5 – Instansiasi elemen.**

| Elemen | Tanggung jawab | Antarmuka |
|---|---|---|
| Web Frontend | Antarmuka pengguna untuk Calon Penghuni, Penghuni, Pengelola | Membutuhkan antarmuka semua layanan |
| Auth Service | Login dan pemeriksaan hak akses per peran (concern hak akses) | Menyediakan IAuth |
| Room Service | Data kamar, lantai, tarif, ketersediaan | Menyediakan IRoom |
| Registration Service | Pendaftaran kamar | Menyediakan IRegistration |
| Ticket Service | Tiket pengaduan | Menyediakan ITicket |
| Payment Service | Tagihan dan pembayaran | Menyediakan IPayment |
| Notification Service | Pemberitahuan perubahan status | Menyediakan INotification |
| MySQL Database | Penyimpanan data utama | – |

**Langkah 6 – Views dan keputusan.** Struktur lapisan dan modul menjadi dasar blueprint (Gambar 4.2) dan component diagram (4.1.6). Keputusan: gaya modular monolith dengan pola Layered; seluruh modul dipasang sebagai satu artefak aplikasi (lihat deployment diagram 4.1.11).

**Langkah 7 – Status driver.**

| Driver | Status | Keterangan |
|---|---|---|
| UC-01–UC-09 | Sebagian | Setiap use case sudah punya komponen penanggung jawab; detail alur dirancang di iterasi berikutnya |
| Kendala berbasis web | Tertangani | Web Frontend diakses lewat browser |
| Kendala integrasi Sistem Keuangan UMI | Belum | Dirancang pada iterasi 3 |
| Concern hak akses | Tertangani | Auth Service (IAuth) |
| QA-01, QA-02, QA-03 | Belum | Dirancang pada iterasi 2, 3, dan 4 |

## 3.3 Catatan iterasi 2: pendaftaran serentak (QA-01)

**Langkah 2 – Tujuan dan driver.** Menjamin sistem tetap responsif (< 2 detik, *downtime* 0%) dan tidak terjadi pemesanan ganda ketika 500 calon penghuni mendaftar serentak (QA-01, UC-02).

**Langkah 3 – Elemen.** Alur pendaftaran: Registration Service dan penyimpanan data pendaftaran.

**Langkah 4 – Konsep desain.** Taktik yang dipakai adalah *Manage Demand* dengan antrean, yaitu menampung lonjakan permintaan lalu memprosesnya bertahap.

| Alternatif | Kelebihan | Kekurangan |
|---|---|---|
| A. Tulis langsung ke MySQL dengan penguncian baris kamar | Paling sederhana; konfirmasi langsung | Semua permintaan menunggu basis data; risiko *timeout* saat beban puncak |
| B. Antrean di Redis | Web Server langsung merespons; tidak perlu server baru | Pesan dapat hilang jika Redis berhenti sebelum data tersimpan ke disk; mengganggu peran Redis sebagai cache |
| **C. Antrean RabbitMQ (pola Event-Driven)** | Web Server langsung merespons; antrean *durable* dan konfirmasi (ACK) menjamin pendaftaran tidak hilang | Konfirmasi tertunda beberapa detik; butuh server tambahan |

**Pilihan: C.** Rasional lengkap dicatat pada **ADR-004** (subbab 5.2).

**Langkah 5 – Instansiasi elemen.**

| Elemen | Tanggung jawab |
|---|---|
| Registration Service | Memvalidasi formulir, menerbitkan event pendaftaran ke antrean, memberi respons "sedang diproses" |
| RabbitMQ | Menyimpan event pendaftaran dalam antrean *durable* |
| Registration Worker (baru) | Mengambil event satu per satu, mengecek ketersediaan kamar lewat IRoom, menyimpan pendaftaran ke MySQL, mengirim hasil lewat INotification |

**Langkah 6 – Views dan keputusan.** Jalur ② pada blueprint (Gambar 4.2); RabbitMQ dan Registration Worker pada component diagram (4.1.6); Message Broker Server dan Worker Server pada deployment diagram (4.1.11); alur pendaftaran pada sequence diagram (4.1.8). Keputusan: ADR-004.

**Langkah 7 – Status driver.** QA-01: **tertangani secara rancangan**; pencapaian angka target belum diukur (dibahas pada evaluasi 5.1). UC-02: tertangani.

## 3.4 Catatan iterasi 3: tiket pengaduan dan pembayaran (QA-03)

**Langkah 2 – Tujuan dan driver.** Menjamin tiket pengaduan tersimpan utuh (≥ 99,99%, 0% laporan terkonfirmasi hilang) dan pembayaran tercatat andal (QA-03, UC-03, UC-04, UC-05), serta menghubungkan sistem dengan Sistem Keuangan UMI.

**Langkah 3 – Elemen.** Ticket Service, Payment Service, dan MySQL Database.

**Langkah 4 – Konsep desain.**

*Penyimpanan tiket:*

| Alternatif | Kelebihan | Kekurangan |
|---|---|---|
| **A. Transaksi ACID di MySQL (InnoDB)** | Laporan, nomor tiket, status, dan waktu tersimpan utuh atau tidak sama sekali; nomor tiket langsung diberikan | Penulisan sedikit lebih lambat karena penguncian |
| B. Basis data dokumen (NoSQL) | Fleksibel untuk data tidak terstruktur | Menambah jenis basis data baru; sulit menjaga keutuhan data yang terkait tabel lain |
| C. Antrean asinkron, seperti pendaftaran | Tahan lonjakan | Tidak dibutuhkan karena volume tiket kecil; nomor tiket tertunda |

*Integrasi pembayaran:*

| Alternatif | Kelebihan | Kekurangan |
|---|---|---|
| **A. REST API ke Sistem Keuangan UMI** | Verifikasi otomatis; status pembayaran langsung terlihat | Bergantung pada ketersediaan API dari Sistem Keuangan UMI |
| B. Penghuni mengunggah bukti bayar, Pengelola memverifikasi manual | Tidak bergantung pada sistem lain | Lambat dan rawan kesalahan; mengulang proses manual saat ini |

**Pilihan: transaksi ACID (A) dan REST API (A).** Rasional penyimpanan dicatat pada **ADR-005**. REST API dipilih karena menghilangkan verifikasi manual.

**Asumsi:** Sistem Keuangan UMI menyediakan REST API untuk verifikasi pembayaran. Asumsi ini **belum dikonfirmasi**. Jika API tidak tersedia, alternatif B dipakai sementara sebagai cadangan.

**Langkah 5 – Instansiasi elemen.**

| Elemen | Tanggung jawab |
|---|---|
| Ticket Service | Menyimpan tiket dalam satu transaksi ACID; menyediakan ITicket; mengirim perubahan status lewat INotification |
| Payment Service | Mencatat pembayaran dalam transaksi; memverifikasi lewat REST API Keuangan; menyediakan IPayment |
| Notification Service | Memberi tahu penghuni tentang nomor tiket, perubahan status tiket, dan hasil verifikasi pembayaran |

**Langkah 6 – Views dan keputusan.** Jalur ③ dan ④ pada blueprint (Gambar 4.2); ketergantungan «ACID» dan REST API Keuangan pada component diagram (4.1.6); status tiket pada state machine diagram (4.1.10). Keputusan: ADR-005 (bagian tiket).

**Langkah 7 – Status driver.** QA-03: **tertangani secara rancangan**. UC-03, UC-04, UC-05: tertangani. Kendala integrasi Sistem Keuangan UMI: tertangani, dengan asumsi ketersediaan API.

## 3.5 Catatan iterasi 4: akses katalog kamar (QA-02)

**Langkah 2 – Tujuan dan driver.** Menjamin katalog kamar dan tarif ditemukan dalam maksimal 3 klik dan tampil < 1,5 detik, termasuk saat masa pendaftaran (QA-02, UC-01, UC-08).

**Langkah 3 – Elemen.** Room Service dan penyimpanan data kamar.

**Langkah 4 – Konsep desain.** Taktik yang dipakai adalah *Maintain Multiple Copies of Data* (cache).

| Alternatif | Kelebihan | Kekurangan |
|---|---|---|
| A. Baca langsung dari MySQL dengan indeks | Sederhana; data selalu terbaru | Menambah beban MySQL, terutama saat masa pendaftaran |
| **B. Cache Redis (*cache-aside*)** | Sangat cepat; hampir tidak membebani MySQL | Cache harus diperbarui setiap data kamar berubah; butuh server tambahan |
| C. Halaman katalog statis yang dibuat ulang berkala | Sangat cepat | Data dapat tertinggal: kamar yang sudah penuh masih tampil kosong |

**Pilihan: B.** Rasional dicatat pada **ADR-005** (bagian katalog). Alternatif A sebenarnya cukup untuk beban normal, tetapi tidak melindungi basis data saat katalog ramai bersamaan dengan pendaftaran.

**Langkah 5 – Instansiasi elemen.**

| Elemen | Tanggung jawab |
|---|---|
| Room Service | Membaca katalog dari Redis Cache terlebih dahulu; jika kosong, membaca MySQL lalu mengisi cache; memperbarui cache setiap data kamar diubah Pengelola (UC-08) |
| Redis Cache (baru) | Menyimpan salinan katalog kamar dengan batas umur (TTL) |
| Registration Worker | Memicu pembaruan data kamar melalui IRoom setelah pendaftaran membuat kamar terisi |

Untuk syarat maksimal 3 klik, katalog kamar ditampilkan langsung dari halaman utama, dengan pilihan lantai dan daftar kamar beserta tarif dalam satu halaman.

**Langkah 6 – Views dan keputusan.** Jalur ① pada blueprint (Gambar 4.2); Redis Cache pada component diagram (4.1.6) dan Cache Server pada deployment diagram (4.1.11). Keputusan: ADR-005 (bagian katalog).

**Langkah 7 – Status driver setelah seluruh iterasi.**

| Driver | Status akhir | Iterasi |
|---|---|---|
| QA-01 | Tertangani secara rancangan; belum diukur | 2 |
| QA-02 | Tertangani secara rancangan; belum diukur | 4 |
| QA-03 | Tertangani secara rancangan; belum diukur | 3 |
| UC-01–UC-09 | Tertangani | 1–4 |
| Kendala berbasis web | Tertangani | 1 |
| Kendala integrasi Sistem Keuangan UMI | Tertangani dengan asumsi API tersedia | 3 |
| Concern hak akses | Tertangani | 1 |

Bukti pencapaian target kualitas (pengukuran atau uji beban) belum tersedia karena sistem belum dibangun. Hal ini dibahas sebagai keterbatasan pada evaluasi (5.1).

<!-- ID CON dan CRN menunggu BAB II (Syifa, T04). Concern lain dari Syifa (misalnya logging, backup) perlu ditambahkan ke tabel status jika ada; penanganannya sudah ada di 4.3.4–4.3.5. -->
