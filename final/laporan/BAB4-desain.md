# BAB IV. Desain, Diagram, dan Views

<!-- target 12 halaman · semua nama mengikuti final/kamus-nama.md · gambar disimpan di final/diagram/ -->

## 4.1 Ikhtisar struktur dan views

Rancangan hasil iterasi ADD dikonsolidasikan ke dalam diagram konteks, blueprint arsitektur, dan pemetaan 4+1 views. Seluruh nama aktor, komponen, dan node mengikuti `final/kamus-nama.md` agar konsisten di semua diagram.

### 4.1.1 Diagram konteks
<!-- PIC: Nurul (T18) -->

![Gambar 4.1 Diagram konteks Sistem Informasi Layanan Rusunawa Terpadu](../diagram/01-konteks.png)

*Gambar 4.1 Diagram konteks Sistem Informasi Layanan Rusunawa Terpadu. Driver: UC-01–UC-09, kendala integrasi Sistem Keuangan UMI.*

Diagram konteks menunjukkan batas sistem yang dirancang dan pihak yang berinteraksi dengannya. Notasi yang dipakai adalah diagram konteks gaya C4, bukan diagram UML baku; arti warna dijelaskan pada legenda.

- **Calon Penghuni** melihat katalog kamar dan tarif (UC-01) serta mendaftar kamar (UC-02).
- **Penghuni** membayar sewa (UC-03), membuat tiket pengaduan (UC-04), dan memantau status tiket (UC-05).
- **Pengelola** memverifikasi pendaftaran (UC-06), menindaklanjuti pengaduan (UC-07), dan mengelola data kamar (UC-08).
- Seluruh aktor manusia mengakses sistem melalui web dengan protokol HTTPS setelah login (UC-09).
- **Sistem Keuangan UMI** adalah sistem kampus yang sudah ada. Sistem Rusunawa tidak menggantikannya, tetapi memanggilnya melalui REST API untuk memverifikasi pembayaran.

Diagram ini menegaskan bahwa layanan yang sebelumnya tersebar di grup WhatsApp dan komunikasi langsung dengan staf dipusatkan ke dalam satu sistem, dengan satu titik integrasi ke luar.

### 4.1.2 Gambar arsitektur perangkat lunak (blueprint)
<!-- PIC: Nurul (T18) -->

![Gambar 4.2 Blueprint arsitektur Sistem Informasi Layanan Rusunawa Terpadu](../diagram/02-blueprint.png)

*Gambar 4.2 Blueprint arsitektur Sistem Informasi Layanan Rusunawa Terpadu. Driver: QA-01, QA-02, QA-03, kendala integrasi Sistem Keuangan UMI.*

Blueprint menggambarkan struktur menyeluruh sistem: lapisan, komponen utama, aliran data, dan integrasi. Diagram ini bersifat konseptual (bukan UML baku). Rincian antarmuka komponen dijelaskan pada component diagram (4.1.6), dan penempatan pada server dijelaskan pada deployment diagram (4.1.11).

Struktur sistem terdiri atas tiga lapisan (pola Layered):

1. **Lapisan Presentasi:** Web Frontend (Laravel) melayani pengguna melalui browser desktop maupun smartphone.
2. **Lapisan Logika Bisnis + Antrean Event:** enam komponen layanan (Auth, Room, Registration, Ticket, Notification, Payment Service), ditambah RabbitMQ dan Registration Worker yang menerapkan pola Event-Driven untuk pendaftaran.
3. **Lapisan Data:** Redis Cache untuk salinan katalog kamar, dan MySQL Database sebagai penyimpanan utama dengan transaksi ACID.

Empat jalur utama pada blueprint menunjukkan bagaimana driver prioritas ditangani:

| Jalur | Alur | Driver | Keterangan |
|---|---|---|---|
| ① | Room Service → Redis Cache | QA-02 | Katalog kamar dan tarif dibaca dari salinan di memori. Room Service memperbarui cache setiap kali data kamar berubah. |
| ② | Registration Service → RabbitMQ → Registration Worker → MySQL | QA-01 | Pendaftaran ditampung sebagai event di antrean, lalu diproses bertahap oleh worker. Garis putus-putus menandai komunikasi asinkron. |
| ③ | Ticket Service → MySQL | QA-03 | Tiket pengaduan disimpan dalam satu transaksi ACID: data laporan, nomor tiket, status awal, dan timestamp. |
| ④ | Payment Service → Sistem Keuangan UMI | Kendala integrasi | Verifikasi pembayaran melalui REST API. |

Registration Worker juga mengirim event status ke Notification Service agar pengguna mendapat kabar hasil pendaftarannya. Semua komponen memakai antarmuka IAuth dari Auth Service untuk otorisasi; hubungan ini tidak digambar pada blueprint agar diagram tetap terbaca.

### 4.1.3 Pemetaan views (4+1)
<!-- PIC: Nurul (T18) -->

Arsitektur didokumentasikan dengan model 4+1 views. Setiap view menjawab kebutuhan stakeholder yang berbeda dan diwujudkan oleh diagram tertentu.

| View | Fokus | Diagram | Subbab | Stakeholder utama |
|---|---|---|---|---|
| Logical View | Fungsi sistem: kelas, atribut, operasi, relasi | Class diagram, diagram kelas pola desain | 4.1.5, 4.2 | Pengembang |
| Development View | Struktur kode dan modul | Component diagram, package diagram | 4.1.6, 4.1.7 | Pengembang, tim IT |
| Process View | Perilaku saat berjalan, urutan, status | Sequence, activity, state machine diagram | 4.1.8–4.1.10 | Pengembang, penguji |
| Physical View | Penempatan perangkat lunak pada server | Deployment diagram | 4.1.11 | Tim IT Support |
| +1 Scenario View | Skenario penggunaan yang menyatukan keempat view | Use case diagram | 4.1.4 | Pengelola, mahasiswa |
| Ikhtisar | Batas sistem dan struktur menyeluruh | Diagram konteks, blueprint | 4.1.1, 4.1.2 | Semua stakeholder |

Konsistensi antar-view dijaga dengan kamus nama yang sama. Contohnya, aktor pada use case diagram sama dengan pengirim pesan pada sequence diagram, kelas `Ticket` pada class diagram memiliki status yang sama dengan state machine diagram, dan komponen pada component diagram dipetakan ke node yang sama pada deployment diagram.

### 4.1.4 Use case diagram
<!-- PIC: Syifa (T06) · Scenario View -->

### 4.1.5 Class diagram
<!-- PIC: Selma (T15) · Logical View -->

### 4.1.6 Component diagram
<!-- PIC: Nurul (T19) · Development View -->

![Gambar 4.x Component diagram Sistem Informasi Layanan Rusunawa Terpadu](../diagram/06-component.png)

*Gambar 4.x Component diagram Sistem Informasi Layanan Rusunawa Terpadu (Development View). Driver: QA-01, QA-02, QA-03, kendala integrasi Sistem Keuangan UMI.*

Component diagram menunjukkan komponen perangkat lunak di dalam subsistem Rusunawa, antarmuka yang **disediakan** (provided) dan **dibutuhkan** (required) setiap komponen, serta ketergantungannya pada komponen pihak ketiga dan sistem eksternal. Notasi mengikuti UML 2.5.1:

- Kotak bertanda **«component»** dengan ikon komponen di pojok kanan atas adalah komponen perangkat lunak.
- **Lingkaran (lollipop)** adalah antarmuka yang *disediakan* komponen, misalnya Room Service menyediakan IRoom.
- **Setengah lingkaran (socket)** yang memeluk lollipop adalah antarmuka yang *dibutuhkan*. Pasangan lollipop dan socket membentuk *assembly connector*, yaitu sambungan antara penyedia dan pemakai layanan.
- **Titik hitam** adalah titik sambungan ketika beberapa komponen memakai antarmuka yang sama. Misalnya, Ticket Service, Payment Service, dan Registration Worker sama-sama memakai INotification.
- **Garis putus-putus dengan panah terbuka** adalah dependensi «use» ke komponen pihak ketiga (RabbitMQ, Redis Cache, MySQL Database). Label «publish», «consume», dan «ACID» menjelaskan jenis ketergantungannya.
- Properti **{pihak ketiga}** dan **{eksternal}** menandai komponen yang tidak dibuat oleh tim.

Komponen dan antarmukanya:

| Komponen | Menyediakan | Membutuhkan | Tanggung jawab |
|---|---|---|---|
| Web Frontend | – | IAuth, IRoom, IRegistration, ITicket, IPayment | Antarmuka pengguna (Laravel) |
| Auth Service | IAuth | MySQL Database | Login dan hak akses per peran |
| Room Service | IRoom | Redis Cache, MySQL Database | Data kamar, lantai, tarif, ketersediaan; memperbarui cache katalog |
| Registration Service | IRegistration | IRoom, RabbitMQ | Menerima pendaftaran dan menerbitkannya sebagai event ke antrean |
| Registration Worker | – | RabbitMQ, IRoom, INotification, MySQL Database | Mengambil event dari antrean, mengecek ketersediaan kamar, menyimpan pendaftaran |
| Ticket Service | ITicket | INotification, MySQL Database | Menyimpan tiket pengaduan dalam transaksi ACID |
| Payment Service | IPayment | INotification, MySQL Database, Sistem Keuangan UMI | Tagihan dan verifikasi pembayaran |
| Notification Service | INotification | – | Mengirim notifikasi perubahan status |
| RabbitMQ, Redis Cache, MySQL Database | – | – | Komponen pihak ketiga (message broker, cache, basis data) |

Hal penting yang terlihat pada diagram:

1. **Pendaftaran tidak ditulis langsung ke basis data (QA-01).** Registration Service hanya menerbitkan event («publish») ke RabbitMQ. Registration Worker yang mengambil event («consume»), mengecek ketersediaan kamar lewat IRoom, lalu menulis ke MySQL Database. Hal ini memperbaiki component diagram UTS, yang masih menggambarkan pendaftaran langsung ditulis ke tabel.
2. **Katalog kamar dibaca dari cache (QA-02).** Room Service bergantung pada Redis Cache untuk katalog, dan pada MySQL Database sebagai sumber data utama.
3. **Tiket pengaduan disimpan dengan transaksi ACID (QA-03).** Ketergantungan Ticket Service ke MySQL Database diberi label «ACID».
4. **Komponen saling terhubung lewat antarmuka, bukan langsung (loose coupling).** Misalnya, Registration Service, Registration Worker, Ticket Service, dan Payment Service mengirim notifikasi melalui INotification, sehingga Notification Service dapat diganti (misalnya dari email ke push notification) tanpa mengubah komponen lain.

IAuth sebenarnya dibutuhkan oleh semua komponen layanan untuk memeriksa hak akses. Pada diagram, hanya ketergantungan dari Web Frontend yang digambar agar diagram tetap terbaca.

<!-- Nomor gambar "4.x" disesuaikan saat penggabungan laporan. ID CON untuk integrasi Sistem Keuangan UMI menunggu BAB II. -->

### 4.1.7 Package diagram
<!-- PIC: Nurul (T20) · Development View -->

### 4.1.8 Sequence diagram
<!-- PIC: Selma (T16) · Process View -->

### 4.1.9 Activity diagram
<!-- PIC: Syifa (T07) · Process View -->

### 4.1.10 State machine diagram
<!-- PIC: Syifa (T08) · Process View -->

### 4.1.11 Deployment diagram
<!-- PIC: Nurul (T21) · Physical View -->

![Gambar 4.x Deployment diagram Sistem Informasi Layanan Rusunawa Terpadu](../diagram/11-deployment.png)

*Gambar 4.x Deployment diagram Sistem Informasi Layanan Rusunawa Terpadu (Physical View). Driver: QA-01, QA-02, QA-03, kendala integrasi Sistem Keuangan UMI.*

Deployment diagram menunjukkan di server mana setiap bagian perangkat lunak dijalankan, dan bagaimana server-server itu saling terhubung. Notasi mengikuti UML 2.5.1:

- **Node «device»** (kotak tiga dimensi) adalah perangkat atau server.
- **Node «executionEnvironment»** (kotak tiga dimensi di dalam node) adalah perangkat lunak dasar tempat aplikasi berjalan, misalnya MySQL atau PHP-FPM.
- **«artifact»** (kotak dengan ikon dokumen) adalah berkas atau program yang dipasang. Komponen dari component diagram (4.1.6) yang diwujudkan oleh setiap artefak dicantumkan pada tabel di bawah.
- **Garis utuh** adalah jalur komunikasi, dengan label protokol dan port.

Penempatan perangkat lunak pada node:

| Node | Lingkungan eksekusi | Artefak | Komponen yang diwujudkan |
|---|---|---|---|
| Perangkat Pengguna | Web Browser | – | – (dipakai Calon Penghuni, Penghuni, Pengelola) |
| Web Server | Nginx + PHP-FPM | rusunawa-app (Laravel) | Web Frontend, Auth Service, Room Service, Registration Service, Ticket Service, Payment Service, Notification Service |
| Worker Server | PHP CLI (queue worker) | registration-worker | Registration Worker |
| Message Broker Server | RabbitMQ | antrean pendaftaran (durable) | RabbitMQ |
| Cache Server | Redis | cache katalog kamar | Redis Cache |
| Database Server | MySQL 8 (InnoDB) | rusunawa_db | MySQL Database |
| Server Sistem Keuangan UMI | – (sistem eksternal) | – | – |

Jalur komunikasi:

| Dari | Ke | Protokol : port | Kegunaan |
|---|---|---|---|
| Perangkat Pengguna | Web Server | HTTPS : 443 | Akses web oleh pengguna |
| Web Server | Message Broker Server | AMQP : 5672 | Registration Service menerbitkan event pendaftaran |
| Worker Server | Message Broker Server | AMQP : 5672 | Registration Worker mengambil event pendaftaran |
| Web Server | Cache Server | TCP : 6379 | Room Service membaca dan memperbarui cache katalog |
| Web Server | Database Server | TCP : 3306 | Penyimpanan data utama, termasuk transaksi ACID tiket |
| Worker Server | Database Server | TCP : 3306 | Registration Worker menyimpan pendaftaran |
| Worker Server | Web Server | HTTP internal | Registration Worker memanggil INotification |
| Web Server | Server Sistem Keuangan UMI | HTTPS : 443 (REST API) | Payment Service memverifikasi pembayaran |

Alasan penempatan, dikaitkan dengan driver:

1. **Worker Server dan Message Broker Server dipisah dari Web Server (QA-01).** Saat 500 pendaftar mengirim formulir bersamaan, Web Server hanya menaruh event ke antrean. Pemrosesan berat dilakukan di Worker Server, sehingga Web Server tetap responsif. Jika beban bertambah, Worker Server dapat ditambah tanpa mengubah Web Server.
2. **Cache Server terpisah (QA-02).** Katalog kamar dibaca dari memori Redis, sehingga permintaan katalog tidak membebani Database Server.
3. **Database Server memakai MySQL dengan mesin InnoDB (QA-03).** InnoDB mendukung transaksi ACID yang dibutuhkan untuk pencatatan tiket pengaduan.
4. **Hanya Web Server yang terbuka ke internet.** Worker Server, Message Broker Server, Cache Server, dan Database Server berada di jaringan privat dan tidak dapat diakses langsung oleh pengguna (lihat 4.3 untuk keamanan dan model cloud).

Komponen layanan (Auth, Room, Registration, Ticket, Payment, Notification Service) dipasang sebagai **satu artefak aplikasi Laravel** di Web Server, sedangkan Registration Worker dipasang terpisah. Pembagian komponennya tetap terlihat di component diagram, tetapi pemasangannya cukup satu aplikasi agar pengelolaan server tetap sederhana untuk skala Rusunawa.

<!-- Nomor gambar "4.x" disesuaikan saat penggabungan laporan. ID CON untuk integrasi Sistem Keuangan UMI menunggu BAB II. Pastikan keputusan "satu artefak aplikasi" konsisten dengan hasil Iterasi 1 di BAB III (Selma). -->

## 4.2 Gaya arsitektur dan pola desain terpilih

<!-- PIC: Selma (T13, T14). Bedakan gaya arsitektur, pola arsitektur, dan pola desain. Gambar gaya/pola arsitektur terpisah dari blueprint. Minimal tiga pola desain, masing-masing dengan diagram kelas. -->

## 4.3 Rancangan berbasis komponen dan cloud

<!-- PIC: Nurul (T22). Daftar komponen, antarmuka provided/required, node. Model layanan (IaaS/PaaS/SaaS), model penerapan, dampak kualitas dan biaya, keamanan, operasi. -->
