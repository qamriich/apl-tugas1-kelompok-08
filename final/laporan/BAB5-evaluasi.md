# BAB V. Evaluasi Arsitektur

<!-- PIC: Nurul Qamri Ramadhina (T23, T24, T25) · target 5 halaman -->

## 5.1 Evaluasi arsitektur (ATAM)

<!-- PIC: Nurul (T23) -->

**Metode dan alasan.** Arsitektur dievaluasi dengan *Architecture Tradeoff Analysis Method* (ATAM) [16]. ATAM menilai rancangan berdasarkan skenario atribut kualitas, sama dengan cara driver ditetapkan pada BAB II, serta mencari titik sensitivitas, *trade-off*, dan risiko setiap keputusan.

| Aspek | Keterangan |
|---|---|
| Ruang lingkup | Tiga skenario kualitas prioritas (QA-01, QA-02, QA-03) dan kendala CON-02 |
| Artefak yang dinilai | Utility tree (2.2.1), catatan iterasi ADD (BAB III), blueprint, component, sequence, dan deployment diagram (BAB IV), ADR-004 dan ADR-005 |
| Peserta | Tim Kelompok III-08 (tiga anggota) sebagai evaluator dan perancang |
| Tanggal | 22 Desember 2026 |
| Catatan sesi | `final/bukti-evaluasi/T23-atam.md` |

**Keterbatasan.** ATAM dijalankan dalam bentuk **sederhana**: tanpa *brainstorming* skenario bersama stakeholder (skenario diambil dari utility tree), evaluator juga perancang, dan karena sistem belum dibangun, buktinya adalah **penalaran desain**, bukan pengukuran.

**Skenario, pendekatan, dan bukti.**

| Skenario | Pendekatan arsitektur | Bukti | Status bukti |
|---|---|---|---|
| QA-01 (H,H): 500 pendaftar serentak, < 2 detik, *downtime* 0%, 0 pemesanan ganda | Event-Driven: event pendaftaran masuk antrean *durable* RabbitMQ; Registration Worker memproses satu per satu dan mengecek kamar lewat IRoom | Sequence diagram (4.1.8): langkah 1–5 tidak menunggu basis data; ADR-004 | Penalaran desain. Rencana: uji beban 500 permintaan serentak (waktu respons p95, galat, pemesanan ganda) |
| QA-03 (H,M): tiket tersimpan ≥ 99,99%, 0% laporan terkonfirmasi hilang | Transaksi ACID di MySQL (InnoDB); nomor tiket diberikan setelah transaksi berhasil | Activity diagram (4.1.9), state machine (4.1.10), ADR-005 | Penalaran desain. Rencana: simulasi kegagalan di tengah penyimpanan |
| QA-02 (M,H): katalog ditemukan ≤ 3 klik, < 1,5 detik | Redis Cache *cache-aside* dengan pembaruan cache dan TTL; katalog langsung dari halaman utama | Blueprint jalur ① (4.1.2), pola Repository (4.2.2), ADR-005 | Penalaran desain. Rencana: ukur waktu muat katalog saat uji beban QA-01 |

**Titik sensitivitas** (satu keputusan yang sangat memengaruhi satu atribut kualitas):

| ID | Titik sensitivitas | Atribut |
|---|---|---|
| S1 | Waktu respons pendaftaran bergantung pada ketersediaan dan memori Message Broker Server, karena setiap formulir harus masuk antrean | Kinerja (QA-01) |
| S2 | Lama konfirmasi pendaftaran bergantung pada jumlah Registration Worker yang berjalan | Kinerja (QA-01) |
| S3 | Kebenaran data katalog bergantung pada pembaruan cache setiap kali data kamar berubah | Kemudahan akses (QA-02) |

**Titik *trade-off*** (satu keputusan yang menaikkan satu atribut tetapi menurunkan atribut lain):

| ID | Keputusan | Yang naik | Yang turun |
|---|---|---|---|
| T1 | Antrean pendaftaran (ADR-004) | Kinerja dan ketersediaan saat beban puncak | Konfirmasi tidak instan (*eventual consistency*) |
| T2 | Cache katalog (ADR-005) | Kecepatan katalog | Kesegaran data (katalog dapat tertinggal sebentar) |
| T3 | Transaksi ACID untuk tiket (ADR-005) | Keandalan data | Kecepatan penulisan saat tiket masuk bersamaan |
| T4 | Pemisahan node server (4.1.11, 4.3) | Kinerja dan isolasi kegagalan | Biaya dan beban operasi bertambah |

**Risiko dan non-risiko.**

| ID | Jenis | Uraian | Mitigasi |
|---|---|---|---|
| R1 | Risiko | Antrean menumpuk melebihi kemampuan worker, sehingga konfirmasi pendaftaran tertunda lama | Memantau panjang antrean; menambah Registration Worker sementara saat masa pendaftaran |
| R2 | Risiko | Message Broker Server, Cache Server, dan Database Server masing-masing hanya satu (*single point of failure*) | Antrean *durable*, proses dihidupkan ulang otomatis, katalog membaca MySQL jika Redis berhenti; replikasi jika anggaran memungkinkan |
| R3 | Risiko | Cadangan basis data hanya harian, sehingga tiket setelah cadangan terakhir dapat hilang jika disk rusak; bertentangan dengan target 0% laporan hilang (QA-03) | Log transaksi (*binary log*) MySQL atau pencadangan lebih sering; replikasi pada tahap lanjut |
| R4 | Risiko | Angka 500 pendaftar serentak dan ketersediaan REST API Sistem Keuangan UMI (CON-02) masih asumsi | Konfirmasi kepada pengelola dan Bagian Keuangan; cadangan verifikasi pembayaran manual |
| N1 | Non-risiko | Pemesanan ganda tidak terjadi, karena worker memproses event berurutan dan mengecek kamar sebelum menyimpan | – |
| N2 | Non-risiko | Data katalog yang tertinggal di cache tidak menyebabkan pemesanan ganda, karena ketersediaan dicek ulang di MySQL oleh worker | – |
| N3 | Non-risiko | Hanya Web Server yang terbuka ke internet; node lain berada di jaringan privat | – |

**Kesimpulan evaluasi.** Ketiga skenario prioritas **tertangani secara rancangan** dan dapat ditelusuri ke ADR dan diagram. Dua tema risiko utama: (1) **server tunggal** pada broker, cache, dan basis data (mengancam QA-01 dan QA-03), dan (2) **asumsi yang belum tervalidasi** (beban puncak dan API keuangan). R3 menunjukkan cadangan harian belum cukup untuk target 0% laporan hilang, sehingga pencadangan log transaksi ditambahkan. Tidak ada risiko tinggi tanpa mitigasi.

## 5.2 Architecture Decision Record (ADR)

<!-- PIC: Nurul (T24) -->

Keputusan berdampak besar dicatat sebagai ADR; versi lengkapnya ada di folder `/adr` dan Lampiran A. ADR-004 menyempurnakan ADR-001 (Tugas Kelompok 1) yang masih berstatus "Diusulkan".

**ADR-004: Antrean Pesan RabbitMQ untuk Pendaftaran Kamar Serentak**

| Bagian | Isi |
|---|---|
| Status / tanggal | Diterima / 20-12-2026 |
| Driver | QA-01, UC-02 |
| Konteks | Saat kuota dibuka, banyak calon penghuni mendaftar bersamaan (target 500 serentak); penulisan langsung ke basis data berisiko *timeout* dan *race condition* (dua orang mendapat kamar yang sama). |
| Alternatif | (A) Tulis langsung ke MySQL dengan penguncian baris; (B) antrean di Redis; (C) antrean di RabbitMQ. |
| Keputusan | Alternatif C. Registration Service menerbitkan event ke antrean *durable* RabbitMQ; Registration Worker memprosesnya satu per satu, mengecek kamar lewat IRoom, menyimpan ke MySQL, lalu mengirim hasil lewat INotification. |
| Rasional | Web Server tidak menunggu basis data (A gagal di sini). Antrean *durable* dan ACK menjamin pendaftaran tidak hilang, lebih kuat dibanding B; Redis tetap khusus untuk cache katalog (QA-02). Tambahan satu server kecil (± Rp75.000/bulan) sepadan. |
| Konsekuensi positif | Web Server tetap responsif; tidak ada pemesanan ganda; worker dapat ditambah saat beban naik. |
| Konsekuensi negatif | Konfirmasi tidak instan (*eventual consistency*); infrastruktur bertambah; penelusuran kesalahan lebih sulit. |
| Risiko utama | Antrean menumpuk, sehingga konfirmasi tertunda lama. Mitigasi: pantau panjang antrean dan tambah worker sementara. |
| Rujukan | QA-01 (BAB II), iterasi 2 (BAB III), Gambar 4.2, subbab 4.1.6, 4.1.11, 4.3.3, 5.1. |

**ADR-005: Redis Cache untuk Katalog Kamar dan Transaksi ACID untuk Tiket Pengaduan**

| Bagian | Isi |
|---|---|
| Status / tanggal | Diterima / 20-12-2026 |
| Driver | QA-02, QA-03, UC-01, UC-04 |
| Konteks | Katalog sangat sering dibaca, terutama saat masa pendaftaran ketika MySQL sibuk (target ≤ 3 klik, < 1,5 detik). Tiket jarang ditulis tetapi tidak boleh hilang atau tersimpan setengah (target 99,99%, kehilangan 0%). |
| Alternatif | Katalog: (A1) baca langsung dari MySQL dengan indeks; (A2) cache Redis; (A3) halaman statis berkala. Tiket: (B1) transaksi ACID MySQL; (B2) basis data NoSQL; (B3) antrean asinkron. |
| Keputusan | A2 dan B1. Room Service memakai Redis Cache dengan pola *cache-aside*, pembaruan cache setiap data kamar berubah, dan TTL sebagai pengaman. Ticket Service menyimpan isi laporan, nomor tiket unik, status awal, dan waktu laporan dalam satu transaksi ACID. |
| Rasional | Redis melindungi MySQL saat katalog ramai bersamaan dengan pendaftaran; A3 ditolak karena kamar penuh bisa tampil kosong. B1 menjamin tiket utuh dan langsung bernomor; volume tiket kecil sehingga B3 tidak perlu, dan B2 hanya menambah jenis basis data. |
| Konsekuensi positif | Katalog cepat; beban MySQL turun; setiap tiket tersimpan utuh dan dapat dilacak. |
| Konsekuensi negatif | Logika pembaruan cache harus dibuat dan diuji; satu server tambahan; penulisan tiket sedikit lebih lambat karena penguncian transaksi. |
| Risiko utama | Cache basi menampilkan kamar penuh sebagai kosong. Mitigasi: pembaruan cache + TTL, dan Registration Worker tetap mengecek kamar di MySQL sebelum menyimpan (ADR-004). |
| Rujukan | QA-02, QA-03 (BAB II), iterasi 3–4 (BAB III), Gambar 4.2 jalur ① dan ③, subbab 4.1.6, 4.1.11, 4.3.4–4.3.5, 5.1. |

## 5.3 Pelacakan driver ke keputusan

<!-- PIC: Nurul (T25) -->

Matriks berikut menelusuri setiap driver dari BAB II ke iterasi, keputusan, diagram, dan hasil ATAM (5.1). **Tertangani secara rancangan** (istilah subbab 3.5) berarti sudah ada keputusan dan diagram, tetapi belum diukur. Semua driver memiliki jejak lengkap dan tidak ada yang belum tertangani; UC-03, CON-02, dan CON-03 masih bergantung pada asumsi yang perlu dikonfirmasi ke pihak kampus.

| Driver | Iterasi | Keputusan / ADR | Diagram | Hasil evaluasi (5.1) | Status | Tindak lanjut |
|---|---|---|---|---|---|---|
| **QA-01** Pendaftaran serentak | 2 | Antrean RabbitMQ + Registration Worker (ADR-004) | Blueprint ②, component, sequence, state machine, deployment | S1, S2, T1, R1, R2, N1 | Tertangani secara rancangan; belum diukur | Uji beban 500 permintaan |
| **QA-03** Keandalan tiket | 3 | Transaksi ACID MySQL (ADR-005) | Blueprint ③, component, activity, state machine, pola State | T3, R2, **R3** | Tertangani secara rancangan; mitigasi R3 ditambahkan | Log transaksi; uji kegagalan |
| **QA-02** Akses katalog | 4 | Redis Cache *cache-aside* (ADR-005) | Blueprint ①, component, pola Repository, deployment | S3, T2, N2 | Tertangani secara rancangan; belum diukur | Ukur waktu muat katalog |
| **UC-02** Mendaftar Kamar | 1–2 | Registration Service, IRegistration, antrean (ADR-004) | Use case, sequence, state machine | N1 | Tertangani | – |
| **UC-01** Melihat Katalog | 1, 4 | Room Service, IRoom, Redis Cache | Use case, component, class | N2 | Tertangani | – |
| **UC-04** Membuat Tiket | 1, 3 | Ticket Service, ITicket, transaksi ACID | Use case, activity, state machine | R3 | Tertangani | Sama dengan QA-03 |
| **UC-03** Membayar Sewa | 1, 3 | Payment Service, IPayment, REST API Keuangan | Use case, component, deployment | R4 | Tertangani dengan asumsi API tersedia | Konfirmasi API |
| **UC-09** Login | 1 | Auth Service, IAuth | Use case, component, package | N3 | Tertangani | – |
| **CON-01** Berbasis web | 1 | Web Frontend diakses lewat browser | Konteks, blueprint, deployment | – | Tertangani | – |
| **CON-02** Integrasi keuangan | 3 | REST API dengan cadangan verifikasi manual | Konteks, component, deployment | R4 | Tertangani dengan asumsi | Konfirmasi API |
| **CON-03** Server sewaan | – (4.3) | IaaS public cloud, pusat data di Indonesia | Deployment | R4 | Tertangani dengan asumsi | Konfirmasi ke unit TI UMI |
| **CON-04** Data pribadi | 1, 4.3 | Hak akses per peran, HTTPS, jaringan privat | Deployment | N3 | Tertangani | – |
| **CRN-01** Hak akses per peran | 1 | Auth Service (IAuth) | Component, package | N3 | Tertangani | – |
| **CRN-02** Log dan pemantauan | – (4.3.5) | Pemantauan node dan panjang antrean, log terpusat | – | R1 | Tertangani secara rancangan | Terapkan sejak awal operasi |
| **CRN-03** Penanganan galat | 2–3 | Notifikasi hasil pendaftaran, pembatalan transaksi tiket | Sequence, activity | – | Tertangani | – |
| **CRN-04** Pencadangan | – (4.3.5) | Cadangan harian + log transaksi (mitigasi R3) | – | R3 | Tertangani secara rancangan | Uji pemulihan berkala |

