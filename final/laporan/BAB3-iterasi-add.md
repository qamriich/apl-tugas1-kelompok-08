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

## 3.2 Catatan iterasi 1

<!-- Langkah 2 Tujuan · 3 Elemen · 4 Konsep (≥2 alternatif, plus/minus, pilihan, rasional, asumsi) · 5 Instansiasi · 6 Views + keputusan · 7 Tinjauan status driver -->

## 3.3 Catatan iterasi 2

## 3.4 Catatan iterasi 3

## 3.5 Catatan iterasi 4
