# BAB V. Evaluasi Arsitektur

<!-- PIC: Nurul Qamri Ramadhina (T23, T24, T25) · target 5 halaman -->

## 5.1 Evaluasi arsitektur (ATAM)

<!-- Metode, alasan, ruang lingkup, peserta/tanggal, artefak yang dinilai. Skenario prioritas dari utility tree. Pendekatan & bukti, sensitivitas & trade-off, risiko & non-risiko + mitigasi. Nyatakan keterbatasan bila metode disederhanakan. Bukti disimpan di final/bukti-evaluasi/. -->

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

<!-- Matriks: driver prioritas tinggi → iterasi → ADR/keputusan → diagram → hasil evaluasi → status → tindak lanjut. -->
