# BAB V. Evaluasi Arsitektur

<!-- PIC: Nurul Qamri Ramadhina (T23, T24, T25) · target 5 halaman -->

## 5.1 Evaluasi arsitektur (ATAM)

<!-- PIC: Nurul (T23) -->

**Metode dan alasan.** Arsitektur dievaluasi dengan *Architecture Tradeoff Analysis Method* (ATAM). ATAM dipilih karena metode ini menilai rancangan berdasarkan skenario atribut kualitas, sama dengan cara driver ditetapkan pada BAB II, dan secara khusus mencari titik sensitivitas, *trade-off*, serta risiko dari setiap keputusan.

| Aspek | Keterangan |
|---|---|
| Ruang lingkup | Tiga skenario kualitas prioritas (QA-01, QA-02, QA-03) dan kendala integrasi CON-02 |
| Artefak yang dinilai | Utility tree (2.2.1), catatan iterasi ADD (BAB III), blueprint, component, sequence, dan deployment diagram (BAB IV), ADR-004 dan ADR-005 |
| Peserta | Tim Kelompok III-08 (tiga anggota) sebagai evaluator dan perancang |
| Tanggal | 22 Desember 2026 |
| Catatan sesi | `final/bukti-evaluasi/T23-atam.md` |

**Keterbatasan.** ATAM dijalankan dalam bentuk **sederhana**. Langkah pengumpulan skenario bersama stakeholder (*brainstorming*) tidak dilakukan; skenario diambil dari utility tree yang disusun dari hasil wawancara. Evaluator juga adalah perancang, sehingga penilaiannya tidak sepenuhnya independen. Karena sistem belum dibangun, bukti yang dipakai adalah **penalaran desain**, bukan pengukuran. Pengukuran direncanakan sebagai uji lanjutan.

**Skenario, pendekatan, dan bukti.**

| Skenario | Pendekatan arsitektur | Bukti | Status bukti |
|---|---|---|---|
| QA-01 (H,H): 500 pendaftar serentak, < 2 detik, *downtime* 0%, 0 pemesanan ganda | Event-Driven: Registration Service menerbitkan event ke RabbitMQ (antrean *durable*), Registration Worker memproses satu per satu dan mengecek kamar lewat IRoom | Sequence diagram (4.1.8): langkah 1–5 tidak menunggu basis data; ADR-004 | Penalaran desain. Rencana uji: uji beban 500 permintaan serentak pada prototipe, mengukur waktu respons p95, tingkat galat, dan jumlah pemesanan ganda |
| QA-03 (H,M): tiket tersimpan ≥ 99,99%, 0% laporan terkonfirmasi hilang | Transaksi ACID di MySQL (InnoDB); nomor tiket diberikan setelah transaksi berhasil | Activity diagram (4.1.9), state machine (4.1.10), ADR-005 | Penalaran desain. Rencana uji: simulasi kegagalan di tengah penyimpanan, memastikan tidak ada tiket tersimpan setengah |
| QA-02 (M,H): katalog ditemukan ≤ 3 klik, < 1,5 detik | Redis Cache dengan pola *cache-aside*, pembaruan cache dan TTL; katalog ditampilkan langsung dari halaman utama | Blueprint jalur ① (4.1.2), pola Repository (4.2.2), ADR-005 | Penalaran desain. Rencana uji: mengukur waktu muat katalog saat uji beban QA-01 berlangsung |

**Titik sensitivitas** (satu keputusan yang sangat memengaruhi satu atribut kualitas):

| ID | Titik sensitivitas | Atribut |
|---|---|---|
| S1 | Waktu respons pendaftaran bergantung pada ketersediaan dan kapasitas memori Message Broker Server, karena setiap formulir harus berhasil diterbitkan ke antrean | Kinerja (QA-01) |
| S2 | Lama konfirmasi pendaftaran bergantung pada jumlah Registration Worker yang berjalan | Kinerja (QA-01) |
| S3 | Kebenaran data katalog bergantung pada pembaruan cache setiap kali data kamar berubah | Kemudahan akses (QA-02) |

**Titik *trade-off*** (satu keputusan yang menaikkan satu atribut tetapi menurunkan atribut lain):

| ID | Keputusan | Yang naik | Yang turun |
|---|---|---|---|
| T1 | Antrean pendaftaran (ADR-004) | Kinerja dan ketersediaan saat beban puncak | Konfirmasi tidak instan (*eventual consistency*), sehingga kenyamanan pengguna sedikit turun |
| T2 | Cache katalog (ADR-005) | Kecepatan katalog | Kesegaran data: katalog dapat tertinggal sebentar dari data sebenarnya |
| T3 | Transaksi ACID untuk tiket (ADR-005) | Keandalan data | Kecepatan penulisan saat banyak tiket masuk bersamaan |
| T4 | Pemisahan node server (4.1.11, 4.3) | Kinerja dan isolasi kegagalan | Biaya dan beban operasi bertambah |

**Risiko dan non-risiko.**

| ID | Jenis | Uraian | Mitigasi |
|---|---|---|---|
| R1 | Risiko | Antrean menumpuk melebihi kemampuan worker, sehingga konfirmasi pendaftaran tertunda lama | Memantau panjang antrean; menambah Registration Worker sementara saat masa pendaftaran |
| R2 | Risiko | Message Broker Server, Cache Server, dan Database Server masing-masing hanya satu (*single point of failure*) | Antrean *durable*, proses dihidupkan ulang otomatis, katalog membaca langsung MySQL jika Redis berhenti; replikasi dipertimbangkan jika anggaran memungkinkan |
| R3 | Risiko | Cadangan basis data dilakukan harian, sehingga tiket yang masuk setelah cadangan terakhir dapat hilang jika disk Database Server rusak. Hal ini bertentangan dengan target 0% laporan hilang (QA-03) | Menyimpan log transaksi (*binary log*) MySQL atau menambah frekuensi pencadangan; replikasi basis data pada tahap lanjut |
| R4 | Risiko | Angka 500 pendaftar serentak dan ketersediaan REST API Sistem Keuangan UMI (CON-02) masih asumsi | Konfirmasi kepada pengelola dan Bagian Keuangan; cadangan verifikasi pembayaran manual |
| N1 | Non-risiko | Pemesanan ganda tidak terjadi, karena worker memproses event berurutan dan mengecek kamar sebelum menyimpan | – |
| N2 | Non-risiko | Data katalog yang tertinggal di cache tidak menyebabkan pemesanan ganda, karena ketersediaan dicek ulang di MySQL oleh worker | – |
| N3 | Non-risiko | Hanya Web Server yang terbuka ke internet; node lain berada di jaringan privat | – |

**Kesimpulan evaluasi.** Ketiga skenario prioritas **tertangani secara rancangan**, dan setiap pendekatan dapat ditelusuri ke ADR dan diagram. Dua tema risiko utama muncul: (1) **server tunggal** pada broker, cache, dan basis data, yang dapat mengancam QA-01 dan QA-03; dan (2) **asumsi yang belum tervalidasi**, yaitu angka beban puncak dan API keuangan. Temuan R3 menunjukkan bahwa target 0% laporan hilang belum sepenuhnya terpenuhi oleh rencana pencadangan harian, sehingga pencadangan log transaksi ditambahkan sebagai mitigasi. Tidak ada risiko tinggi yang dibiarkan tanpa mitigasi.

## 5.2 Architecture Decision Record (ADR)

<!-- PIC: Nurul (T24) -->

Keputusan arsitektur yang berdampak besar dicatat sebagai ADR. Versi lengkapnya disimpan di folder `/adr` pada repositori dan di Lampiran A. ADR-004 menyempurnakan ADR-001 dari Tugas Kelompok 1, yang sebelumnya masih berstatus "Diusulkan" dan belum menetapkan teknologi broker.

**ADR-004: Antrean Pesan RabbitMQ untuk Pendaftaran Kamar Serentak**

| Bagian | Isi |
|---|---|
| Status / tanggal | Diterima / 20-12-2026 |
| Driver | QA-01, UC-02 |
| Konteks | Saat kuota dibuka, banyak calon penghuni mendaftar bersamaan (target: 500 pendaftar serentak). Penulisan langsung ke basis data berisiko *timeout* dan *race condition* (dua orang mendapat kamar yang sama). |
| Alternatif | (A) Tulis langsung ke MySQL dengan penguncian baris; (B) antrean di Redis; (C) antrean di RabbitMQ. |
| Keputusan | Alternatif C. Registration Service menerbitkan event ke antrean *durable* RabbitMQ; Registration Worker memprosesnya satu per satu, mengecek kamar lewat IRoom, menyimpan ke MySQL, lalu mengirim hasil lewat INotification. |
| Rasional | Memenuhi QA-01 karena Web Server tidak menunggu basis data (A gagal di sini). Antrean *durable* dan konfirmasi (ACK) menjamin pendaftaran tidak hilang, lebih kuat dibanding B. Peran Redis tetap khusus untuk cache katalog (QA-02). Biaya tambahan satu server kecil (± Rp75.000/bulan) dinilai sepadan. |
| Konsekuensi positif | Web Server tetap responsif; tidak ada pemesanan ganda; worker dapat ditambah saat beban naik. |
| Konsekuensi negatif | Konfirmasi tidak instan (*eventual consistency*); infrastruktur bertambah; penelusuran kesalahan lebih sulit. |
| Risiko utama | Antrean menumpuk, sehingga konfirmasi tertunda lama. Mitigasi: pantau panjang antrean dan tambah worker sementara. |
| Rujukan | QA-01 (BAB II), iterasi ADD untuk QA-01 (BAB III), Gambar 4.2, subbab 4.1.6, 4.1.11, 4.3.3, evaluasi 5.1. |

**ADR-005: Redis Cache untuk Katalog Kamar dan Transaksi ACID untuk Tiket Pengaduan**

| Bagian | Isi |
|---|---|
| Status / tanggal | Diterima / 20-12-2026 |
| Driver | QA-02, QA-03, UC-01, UC-04 |
| Konteks | Katalog kamar sangat sering dibaca, terutama saat masa pendaftaran ketika MySQL sedang sibuk (target: ditemukan ≤ 3 klik, < 1,5 detik). Tiket pengaduan jarang ditulis tetapi tidak boleh hilang atau tersimpan setengah (target: 99,99%, kehilangan data 0%). |
| Alternatif | Katalog: (A1) baca langsung dari MySQL dengan indeks; (A2) cache Redis; (A3) halaman statis berkala. Tiket: (B1) transaksi ACID MySQL; (B2) basis data NoSQL; (B3) antrean asinkron. |
| Keputusan | A2 dan B1. Room Service memakai Redis Cache dengan pola *cache-aside*, pembaruan cache setiap data kamar berubah, dan TTL sebagai pengaman. Ticket Service menyimpan isi laporan, nomor tiket unik, status awal, dan waktu laporan dalam satu transaksi ACID. |
| Rasional | Redis melindungi MySQL saat katalog ramai bersamaan dengan pendaftaran; A3 ditolak karena kamar penuh bisa tampil kosong. B1 menjamin tiket utuh dan langsung bernomor; volume tiket kecil sehingga antrean (B3) tidak perlu, dan NoSQL (B2) hanya menambah jenis basis data. |
| Konsekuensi positif | Katalog cepat; beban MySQL turun; setiap tiket tersimpan utuh dan dapat dilacak. |
| Konsekuensi negatif | Logika pembaruan cache harus dibuat dan diuji; satu server tambahan; penulisan tiket sedikit lebih lambat karena penguncian transaksi. |
| Risiko utama | Cache basi menampilkan kamar penuh sebagai kosong. Mitigasi: pembaruan cache + TTL, dan Registration Worker tetap mengecek kamar di MySQL sebelum menyimpan (ADR-004). |
| Rujukan | QA-02, QA-03 (BAB II), iterasi ADD (BAB III), Gambar 4.2 jalur ① dan ③, subbab 4.1.6, 4.1.11, 4.3.4–4.3.5, evaluasi 5.1. |

## 5.3 Pelacakan driver ke keputusan

<!-- PIC: Nurul (T25) -->

Matriks berikut menelusuri setiap driver prioritas tinggi dari BAB II sampai ke iterasi yang menanganinya, keputusan arsitektur, diagram tempat keputusan itu terlihat, dan hasil evaluasi ATAM (5.1). Kolom status memakai istilah yang sama dengan subbab 3.5: **tertangani secara rancangan** berarti sudah ada keputusan dan diagramnya, tetapi belum dibuktikan dengan pengukuran.

| Driver | Iterasi | Keputusan / ADR | Diagram | Hasil evaluasi (5.1) | Status | Tindak lanjut |
|---|---|---|---|---|---|---|
| **QA-01** Pendaftaran serentak | 2 | Antrean RabbitMQ + Registration Worker (ADR-004) | Blueprint jalur ②, component, sequence, state machine (Registration), deployment | S1, S2, T1, R1, R2, N1 | Tertangani secara rancangan; belum diukur | Uji beban 500 permintaan; pantau panjang antrean |
| **QA-03** Keandalan tiket pengaduan | 3 | Transaksi ACID MySQL (ADR-005) | Blueprint jalur ③, component, activity, state machine (Ticket), pola State | T3, R2, **R3** | Tertangani secara rancangan; mitigasi R3 ditambahkan | Pencadangan log transaksi; uji kegagalan saat penyimpanan |
| **QA-02** Akses katalog | 4 | Redis Cache *cache-aside* (ADR-005) | Blueprint jalur ①, component, pola Repository, deployment | S3, T2, N2 | Tertangani secara rancangan; belum diukur | Ukur waktu muat katalog saat uji beban QA-01 |
| **UC-02** Mendaftar Kamar | 1–2 | Registration Service, IRegistration, antrean (ADR-004) | Use case, sequence, state machine | N1 | Tertangani | – |
| **UC-01** Melihat Katalog | 1, 4 | Room Service, IRoom, Redis Cache | Use case, component, class | N2 | Tertangani | – |
| **UC-04** Membuat Tiket | 1, 3 | Ticket Service, ITicket, transaksi ACID | Use case, activity, state machine | R3 | Tertangani | Sama dengan QA-03 |
| **UC-03** Membayar Sewa | 1, 3 | Payment Service, IPayment, REST API Keuangan | Use case, component, deployment | R4 | Tertangani dengan asumsi API tersedia | Konfirmasi API ke Bagian Keuangan |
| **UC-09** Login | 1 | Auth Service, IAuth | Use case, component, package | N3 | Tertangani | – |
| **CON-01** Berbasis web dan responsif | 1 | Web Frontend diakses lewat browser | Konteks, blueprint, deployment | – | Tertangani | – |
| **CON-02** Verifikasi pembayaran lewat Sistem Keuangan UMI | 3 | REST API dengan cadangan verifikasi manual | Konteks, component, deployment | R4 | Tertangani dengan asumsi | Konfirmasi API |
| **CON-03** Server sewaan | – (4.3) | IaaS public cloud, pusat data di Indonesia | Deployment | R4 (asumsi lokasi server) | Tertangani dengan asumsi | Konfirmasi kebijakan server ke unit TI UMI |
| **CON-04** Pelindungan data pribadi | 1, 4.3 | Hak akses per peran, HTTPS, jaringan privat | Deployment | N3 | Tertangani | – |
| **CRN-01** Hak akses per peran | 1 | Auth Service (IAuth) | Component, package | N3 | Tertangani | – |
| **CRN-02** Log dan pemantauan | – (4.3.5) | Pemantauan node dan panjang antrean, log terpusat | – | R1 | Tertangani secara rancangan | Terapkan sejak awal operasi |
| **CRN-03** Penanganan kesalahan | 2–3 | Notifikasi hasil pendaftaran, pembatalan transaksi tiket | Sequence, activity | – | Tertangani | – |
| **CRN-04** Pencadangan dan pemulihan | – (4.3.5) | Cadangan harian + log transaksi (mitigasi R3) | – | R3 | Tertangani secara rancangan | Uji pemulihan berkala |

**Ringkasan.** Seluruh driver prioritas tinggi memiliki jejak yang lengkap dari kebutuhan sampai keputusan dan diagram. Tidak ada driver yang belum tertangani. Tiga driver (UC-03, CON-02, CON-03) bergantung pada asumsi yang perlu dikonfirmasi kepada pihak kampus, dan ketiga skenario kualitas masih perlu dibuktikan dengan pengujian pada prototipe.
