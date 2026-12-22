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

![Gambar 4.x Use case diagram Sistem Informasi Layanan Rusunawa Terpadu](../diagram/04-use-case.png)

*Gambar 4.x Use case diagram Sistem Informasi Layanan Rusunawa Terpadu (Scenario View). Driver: UC-01–UC-09.*

Use case diagram menunjukkan siapa saja yang memakai sistem dan layanan apa yang dapat mereka lakukan. Diagram ini adalah "+1" pada model 4+1 views, karena skenarionya menyatukan keempat view lainnya. Notasi mengikuti UML 2.5.1: orang-orangan adalah aktor, elips adalah use case, kotak adalah batas sistem, garis adalah asosiasi, dan panah dengan segitiga kosong adalah generalisasi.

- **Mahasiswa** adalah aktor abstrak (tidak memakai sistem secara langsung). **Calon Penghuni** dan **Penghuni** mewarisi kemampuannya, sehingga keduanya dapat melihat katalog (UC-01) dan login (UC-09). Generalisasi ini dipakai agar diagram tidak dipenuhi garis yang berulang.
- **Calon Penghuni** dapat mendaftar kamar (UC-02).
- **Penghuni** dapat membayar sewa (UC-03), membuat tiket pengaduan (UC-04), dan memantau status tiket (UC-05).
- **Pengelola** memverifikasi pendaftaran (UC-06), menindaklanjuti pengaduan (UC-07), mengelola data kamar (UC-08), dan login (UC-09).
- **Sistem Keuangan UMI** adalah aktor sekunder berupa sistem eksternal, yang terlibat dalam pembayaran sewa (UC-03) sesuai kendala CON-02.

Daftar dan deskripsi lengkap setiap use case ada pada subbab 2.1.

### 4.1.5 Class diagram
<!-- PIC: Selma (T15) · Logical View -->

![Gambar 4.x Class diagram Sistem Informasi Layanan Rusunawa Terpadu](../diagram/05-class.png)

*Gambar 4.x Class diagram Sistem Informasi Layanan Rusunawa Terpadu (Logical View). Driver: UC-01–UC-09, QA-03.*

Class diagram menunjukkan kelas data utama sistem, beserta atribut, operasi, dan hubungan antarkelas. Notasi mengikuti UML 2.5.1. Angka di ujung garis adalah **multiplisitas**, misalnya "1" dan "0..*" berarti satu objek dapat terhubung dengan nol atau banyak objek lain.

| Kelas | Arti | Hubungan utama |
|---|---|---|
| User | Pengguna sistem dengan peran Calon Penghuni, Penghuni, atau Pengelola | Satu User dapat mengajukan banyak Registration dan membuat banyak Ticket |
| Floor | Lantai Rusunawa, beserta tarif dan fasilitasnya | Satu Floor terdiri atas satu atau lebih Room (komposisi: kamar tidak ada tanpa lantainya) |
| Room | Kamar, dengan kapasitas dan status ketersediaan | Satu Room dapat dipesan banyak Registration (pada periode berbeda) dan dilaporkan dalam banyak Ticket |
| Registration | Pendaftaran kamar oleh calon penghuni | Setiap Registration memesan tepat satu Room dan dapat dibayar lewat beberapa Payment (per periode sewa) |
| Payment | Tagihan dan pembayaran sewa per periode | Milik satu Registration |
| Ticket | Tiket pengaduan kerusakan | Dibuat oleh satu User, tentang satu Room; statusnya berupa objek TicketState |

Nilai status setiap kelas dibuat tetap dengan **enumeration** agar tidak ada status di luar yang sudah ditentukan:

- **RegistrationStatus:** Menunggu, Diproses, Diterima, Ditolak (sesuai alur antrean pendaftaran, ADR-004)
- **PaymentStatus:** BelumDibayar, MenungguVerifikasi, Lunas
- **RoomStatus:** Tersedia, Terisi
- **Peran:** CalonPenghuni, Penghuni, Pengelola (dipakai Auth Service untuk hak akses)

Status Ticket tidak memakai enumeration, tetapi memakai pola State (subbab 4.2.2), sehingga perpindahan Diterima → Diproses → Selesai dijaga oleh kelas statusnya. Nilai status pada semua kelas sama dengan state machine diagram (4.1.10) dan dengan kamus nama proyek.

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

![Gambar 4.x Package diagram aplikasi rusunawa-app](../diagram/07-package.png)

*Gambar 4.x Package diagram aplikasi rusunawa-app (Development View). Driver: QA-01, QA-02, QA-03, CON-02, CRN-01.*

Package diagram menunjukkan cara kode aplikasi dikelompokkan ke dalam paket (folder) dan ketergantungan antarpaket. Diagram ini melengkapi component diagram (4.1.6): component diagram menunjukkan komponen saat sistem berjalan, sedangkan package diagram menunjukkan susunan kode yang dikerjakan pengembang. Notasi mengikuti UML 2.5.1: map bertab adalah paket, paket di dalam paket adalah subpaket, dan panah putus-putus adalah dependensi «use».

**Struktur paket.** Seluruh kode berada dalam satu aplikasi **rusunawa-app** (gaya *modular monolith*, iterasi 1). Aplikasi ini dibagi menjadi enam paket modul sesuai komponen pada component diagram (Auth, Room, Registration, Ticket, Payment, Notification) dan satu paket **Infrastructure**. Setiap modul mengikuti pola Layered (4.2.1) dengan tiga subpaket:

| Subpaket | Lapisan | Isi (contoh modul Room) |
|---|---|---|
| Http | Presentasi | RoomController: menerima permintaan dari Web Frontend |
| Domain | Logika bisnis | RoomService, kelas Room dan Floor, antarmuka IRoom |
| Data | Akses data | RoomRepository, MySqlRoomRepository, CachedRoomRepository (pola Repository, 4.2.2) |

Paket **Infrastructure** berisi kode teknis yang dipakai bersama: koneksi dan transaksi MySQL (Persistence, mendukung QA-03), klien Redis (Cache, QA-02), *publisher* dan *consumer* RabbitMQ (Messaging, QA-01), serta klien REST API Sistem Keuangan UMI (Integration, CON-02).

**Aturan ketergantungan.**

1. Modul hanya boleh memakai modul lain melalui **antarmuka** di subpaket Domain. Registration memakai IRoom dari Room; Registration, Ticket, dan Payment memakai INotification dari Notification; semua modul memakai IAuth dari Auth (CRN-01). Dengan begitu, isi sebuah modul dapat diubah tanpa mengubah modul lain (*loose coupling*).
2. Hanya subpaket Data yang memakai paket Infrastructure. Lapisan Domain tidak bergantung langsung pada MySQL, Redis, atau RabbitMQ, sehingga teknologi penyimpanan dapat diganti tanpa mengubah logika bisnis.
3. Tidak ada ketergantungan melingkar: Notification dan Auth tidak bergantung pada modul lain.

Nama paket dan kelas sama dengan component diagram (4.1.6), class diagram (4.1.5), pola desain (4.2.2), dan kamus nama proyek. Penempatan paket pada server ditunjukkan deployment diagram (4.1.11): seluruh paket dipasang sebagai artefak rusunawa-app di Web Server, sedangkan RegistrationWorker dijalankan dari kode yang sama sebagai artefak registration-worker di Worker Server.

### 4.1.8 Sequence diagram
<!-- PIC: Selma (T16) · Process View -->

![Gambar 4.x Sequence diagram UC-02 Mendaftar Kamar](../diagram/08-sequence.png)

*Gambar 4.x Sequence diagram UC-02 Mendaftar Kamar (Process View). Driver: QA-01, UC-02, CRN-03.*

Sequence diagram menunjukkan urutan pesan antarbagian sistem dari waktu ke waktu, dibaca dari atas ke bawah. Alur yang digambarkan adalah UC-02 Mendaftar Kamar, karena alur ini menangani skenario kualitas berprioritas tertinggi (QA-01). Notasi mengikuti UML 2.5.1: garis putus-putus vertikal adalah *lifeline*, kotak sempit adalah aktivasi (bagian yang sedang bekerja), panah berujung penuh adalah pesan sinkron, panah berujung terbuka adalah pesan asinkron, panah putus-putus adalah balasan, dan kotak **alt** adalah fragmen pilihan dengan syarat dalam kurung siku.

**Bagian sinkron (langkah 1–5).** Calon Penghuni mengirim formulir melalui Web Frontend ke Registration Service. Registration Service hanya menerbitkan *EventPendaftaran* ke RabbitMQ (pesan asinkron, tidak ditunggu), lalu langsung membalas dengan status **Menunggu**. Calon Penghuni segera melihat pesan "pendaftaran sedang diproses". Karena langkah ini tidak menunggu penyimpanan ke basis data, waktu respons dapat dijaga di bawah 2 detik walaupun banyak pendaftar masuk bersamaan (QA-01).

**Bagian asinkron (langkah 6–17).** Registration Worker mengambil event dari antrean satu per satu, lalu mengecek ketersediaan kamar melalui IRoom (Room Service membaca status kamar di MySQL Database).

- **[kamar tersedia]:** pendaftaran disimpan dengan status **Diterima** dalam satu transaksi, status kamar diperbarui menjadi **Terisi**, dan Notification Service diberi tahu.
- **[kamar penuh]:** pendaftaran disimpan dengan status **Ditolak**, dan Notification Service juga diberi tahu, sehingga calon penghuni tahu hasilnya (CRN-03).

Setelah selesai, Registration Worker mengirim ACK ke RabbitMQ agar event dihapus dari antrean. Jika worker berhenti sebelum ACK, event tetap ada di antrean dan akan diproses ulang, sehingga pendaftaran tidak hilang (ADR-004). Terakhir, Notification Service mengirim hasil pendaftaran kepada Calon Penghuni.

Karena worker memproses event secara berurutan dan selalu mengecek kamar sebelum menyimpan, satu kamar tidak dapat diberikan kepada dua pendaftar. Nama bagian dan status pada diagram ini sama dengan component diagram (4.1.6), class diagram (4.1.5), dan state machine diagram (4.1.10).

### 4.1.9 Activity diagram
<!-- PIC: Syifa (T07) · Process View -->

![Gambar 4.x Activity diagram pembuatan dan tindak lanjut tiket pengaduan](../diagram/09-activity.png)

*Gambar 4.x Activity diagram UC-04 Membuat Tiket Pengaduan dan UC-07 Menindaklanjuti Pengaduan (Process View). Driver: QA-03, UC-04, UC-05, UC-07, CRN-03.*

Activity diagram menunjukkan urutan kegiatan dari awal sampai akhir sebuah proses. Diagram dibagi menjadi tiga kolom (*swimlane*): Penghuni, Sistem, dan Pengelola, sehingga terlihat siapa yang melakukan setiap kegiatan. Notasi mengikuti UML 2.5.1: lingkaran hitam adalah awal, lingkaran berbingkai adalah akhir, kotak bersudut tumpul adalah aksi, dan belah ketupat adalah keputusan dengan syarat dalam kurung siku.

Alur yang digambarkan:

1. Penghuni mengisi formulir pengaduan. Sistem memvalidasi isiannya; jika tidak valid, Penghuni diminta memperbaiki.
2. Sistem menyimpan laporan, nomor tiket, status **Diterima**, dan waktu laporan **dalam satu transaksi** (QA-03). Jika transaksi gagal, semuanya dibatalkan dan Penghuni diberi tahu agar mengirim ulang (CRN-03). Tidak ada laporan yang tersimpan setengah.
3. Jika berhasil, Penghuni langsung melihat nomor tiketnya, dan Pengelola menerima notifikasi tiket baru.
4. Pengelola memeriksa laporan; sistem mengubah status menjadi **Diproses** dan memberi tahu Penghuni.
5. Setelah perbaikan selesai, sistem mengubah status menjadi **Selesai** dan memberi tahu Penghuni, yang dapat melihatnya melalui UC-05.

Proses ini dipilih karena langsung menunjukkan cara rancangan menjawab masalah utama layanan saat ini, yaitu laporan kerusakan yang tenggelam di WhatsApp dan tidak dapat dipantau.

### 4.1.10 State machine diagram
<!-- PIC: Syifa (T08) · Process View -->

![Gambar 4.x State machine diagram status Ticket dan Registration](../diagram/10-state-machine.png)

*Gambar 4.x State machine diagram status Ticket dan Registration (Process View). Driver: QA-01, QA-03, UC-02, UC-05.*

State machine diagram menunjukkan status yang dapat dimiliki sebuah objek dan peristiwa yang membuatnya berpindah status. Notasi mengikuti UML 2.5.1: kotak bersudut tumpul adalah status (*state*), dan label pada panah ditulis dengan format **peristiwa [syarat] / aksi**.

**A. Ticket.** Tiket dimulai dengan status **Diterima** setelah transaksi penyimpanan berhasil. Pengelola memprosesnya menjadi **Diproses**, lalu menandainya **Selesai** setelah perbaikan. Setiap perpindahan disertai pemberitahuan ke Penghuni. Perpindahan lain, misalnya langsung dari Diterima ke Selesai, tidak diizinkan. Aturan ini diterapkan dengan pola State (subbab 4.2.2).

**B. Registration.** Pendaftaran dimulai dengan status **Menunggu** saat formulir diterima dan event diterbitkan ke antrean. Saat Registration Worker mengambil event, status menjadi **Diproses**. Jika kamar masih tersedia, pendaftaran **Diterima**, kamar ditandai Terisi, dan calon penghuni diberi tahu. Jika kamar sudah penuh, pendaftaran **Ditolak** dan calon penghuni juga diberi tahu. Alur ini sesuai keputusan antrean pada ADR-004.

Nama status pada diagram ini sama persis dengan enumeration dan kelas pada class diagram (4.1.5) serta kamus nama proyek.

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

<!-- PIC: Selma (T13, T14) -->

Rancangan memakai tiga tingkat keputusan yang berbeda cakupannya:

| Tingkat | Pengertian | Pilihan pada sistem ini | Diputuskan pada |
|---|---|---|---|
| **Gaya arsitektur** (*architectural style*) | Cara menyusun sistem secara keseluruhan | Modular monolith | Iterasi 1 |
| **Pola arsitektur** (*architectural pattern*) | Solusi teruji untuk masalah struktur tertentu di dalam sistem | Layered (di dalam setiap modul) dan Event-Driven (alur pendaftaran) | Iterasi 1 dan 2 |
| **Pola desain** (*design pattern*) | Solusi teruji pada tingkat kelas dan objek di dalam kode | Repository, State, Observer (subbab 4.2.2) | Rincian setelah iterasi |

### 4.2.1 Pola arsitektur

![Gambar 4.x Pola arsitektur Layered dan Event-Driven](../diagram/12-pola-arsitektur.png)

*Gambar 4.x Pola arsitektur Layered dan Event-Driven pada Sistem Informasi Layanan Rusunawa Terpadu. Diagram konseptual (bukan UML baku).*

**A. Pola Layered.** Kode setiap modul (Room, Registration, Ticket, Payment, dan lainnya) dibagi menjadi tiga lapisan: **Presentasi** (halaman web dan validasi input), **Logika Bisnis** (aturan layanan Rusunawa), dan **Akses Data** (membaca dan menulis data). Setiap lapisan hanya memanggil lapisan tepat di bawahnya.

- **Alasan:** pemisahan akses data membuat cara penyimpanan dapat diatur tanpa mengubah logika bisnis. Contohnya, Room Service dapat membaca katalog dari Redis Cache (QA-02), dan Ticket Service dapat menyimpan tiket dalam transaksi ACID (QA-03), tanpa mengubah lapisan presentasi.
- **Kelebihan:** kode rapi dan mudah dirawat; pengembang tampilan dan pengembang data dapat bekerja terpisah.
- **Kekurangan:** setiap permintaan melewati beberapa lapisan, sehingga ada sedikit tambahan waktu proses.

**B. Pola Event-Driven.** Dipakai khusus untuk alur pendaftaran kamar (QA-01). Registration Service berperan sebagai **produsen event**: ia tidak menyimpan pendaftaran sendiri, tetapi menerbitkan event ke **broker** RabbitMQ. Registration Worker berperan sebagai **konsumen**: ia mengambil event satu per satu, mengecek kamar, lalu menyimpan pendaftaran. Hasilnya diterbitkan kembali sebagai event dan diteruskan ke pengguna melalui Notification Service. Urutan langkahnya ditunjukkan pada Gambar 4.x (① sampai ⑦).

- **Alasan:** pengirim formulir tidak perlu menunggu penyimpanan selesai, sehingga sistem tetap responsif saat beban puncak (ADR-004).
- **Kelebihan:** tahan lonjakan permintaan; produsen dan konsumen dapat dikembangkan dan diskalakan terpisah.
- **Kekurangan:** konfirmasi pendaftaran tidak instan (*eventual consistency*), dan penelusuran kesalahan lebih sulit karena alurnya asinkron.

Kedua pola saling melengkapi: Layered mengatur susunan kode di dalam setiap modul, sedangkan Event-Driven mengatur komunikasi antarbagian pada alur pendaftaran.

### 4.2.2 Pola desain

Tiga pola desain dipakai pada tingkat kelas. Ketiganya dipilih karena langsung mendukung keputusan arsitektur dan driver kualitas, bukan sekadar contoh. Notasi diagram mengikuti UML 2.5.1 (class diagram): garis putus-putus dengan segitiga kosong adalah realisasi interface, garis utuh dengan panah terbuka adalah asosiasi berarah, dan garis putus-putus dengan panah terbuka adalah dependensi.

| Pola | Masalah yang diselesaikan | Dipakai pada | Driver |
|---|---|---|---|
| Repository | Logika bisnis tidak boleh bergantung pada cara data disimpan | Room Service (dan modul lain) | QA-02 |
| State | Status tiket harus berpindah dengan urutan yang benar | Ticket | QA-03, UC-05 |
| Observer | Banyak komponen perlu mengirim notifikasi tanpa saling terikat | Ticket Service, Registration Worker, Payment Service → Notification Service | UC-05, QA-01 |

**A. Repository**

![Gambar 4.x Pola desain Repository](../diagram/13-pola-repository.png)

*Gambar 4.x Class diagram pola Repository pada akses data kamar.*

RoomService hanya mengenal interface **RoomRepository**, bukan cara data disimpan. Ada dua implementasi: **MySqlRoomRepository** membaca langsung dari MySQL Database, sedangkan **CachedRoomRepository** membaca dari Redis Cache terlebih dahulu dan memakai MySqlRoomRepository sebagai sumber jika cache kosong (*cache-aside*, ADR-005). Saat status kamar diubah, CachedRoomRepository memperbarui MySQL lalu menghapus cache lantai yang bersangkutan.

- **Kelebihan:** cache dapat dipasang atau dilepas tanpa mengubah RoomService; pengujian lebih mudah karena repository dapat diganti tiruan.
- **Kekurangan:** menambah jumlah kelas dan lapisan.

Pola yang sama dipakai untuk data lain, misalnya TicketRepository yang menyimpan tiket dalam transaksi ACID (QA-03).

**B. State**

![Gambar 4.x Pola desain State](../diagram/14-pola-state.png)

*Gambar 4.x Class diagram pola State pada status tiket pengaduan.*

Objek **Ticket** menyimpan status sebagai objek **TicketState**, bukan sebagai teks biasa. Setiap status (**DiterimaState**, **DiprosesState**, **SelesaiState**) menentukan sendiri perpindahan yang boleh terjadi. Contohnya, tiket yang masih Diterima tidak bisa langsung ditandai Selesai, dan tiket yang sudah Selesai tidak bisa berubah lagi. Urutannya sama dengan state machine diagram (4.1.10).

- **Kelebihan:** aturan perpindahan status terkumpul di satu tempat, sehingga status tiket selalu valid dan riwayatnya dapat dipercaya oleh penghuni yang memantau tiketnya (UC-05).
- **Kekurangan:** setiap status baru membutuhkan kelas baru.

**C. Observer**

![Gambar 4.x Pola desain Observer](../diagram/15-pola-observer.png)

*Gambar 4.x Class diagram pola Observer pada notifikasi perubahan status.*

Komponen yang mengubah status (**TicketService**, **RegistrationWorker**, dan Payment Service) berperan sebagai **subjek** (StatusSubject). Saat status berubah, subjek membuat **StatusEvent** lalu memberi tahu semua **observer** yang terdaftar melalui interface **INotification**. **NotificationService** adalah observer yang mengirim pesan ke pengguna. INotification ini sama dengan antarmuka pada component diagram (4.1.6).

- **Kelebihan:** komponen pengubah status tidak perlu tahu cara notifikasi dikirim. Saluran notifikasi baru (misalnya email atau WhatsApp) cukup ditambahkan sebagai observer baru (*loose coupling*). Pada alur pendaftaran, Registration Worker memberi tahu hasil tanpa menahan proses berikutnya, sehingga sejalan dengan QA-01.
- **Kekurangan:** urutan pemanggilan observer tidak terlihat langsung di kode, sehingga penelusuran kesalahan sedikit lebih sulit.

## 4.3 Rancangan berbasis komponen dan cloud

<!-- PIC: Nurul (T22) -->

### 4.3.1 Komponen, antarmuka, dan node

Daftar lengkap komponen beserta antarmuka yang disediakan dan dibutuhkan ada pada tabel di subbab 4.1.6. Tabel berikut merangkum hubungan setiap komponen dengan node tempat komponen itu dijalankan (subbab 4.1.11).

| Komponen | Antarmuka disediakan | Node | Driver |
|---|---|---|---|
| Web Frontend | – | Web Server | UC-01–UC-09 |
| Auth Service | IAuth | Web Server | Concern hak akses |
| Room Service | IRoom | Web Server | QA-02 |
| Registration Service | IRegistration | Web Server | QA-01 |
| Ticket Service | ITicket | Web Server | QA-03 |
| Payment Service | IPayment | Web Server | Integrasi Sistem Keuangan UMI |
| Notification Service | INotification | Web Server | UC-05 |
| Registration Worker | – | Worker Server | QA-01 |
| RabbitMQ | (AMQP) | Message Broker Server | QA-01 |
| Redis Cache | (protokol Redis) | Cache Server | QA-02 |
| MySQL Database | (SQL) | Database Server | QA-03 |

### 4.3.2 Pilihan model layanan cloud

Ada tiga model layanan yang dibandingkan untuk menjalankan node pada deployment diagram.

| Model | Contoh untuk sistem ini | Kelebihan | Kekurangan |
|---|---|---|---|
| **IaaS** (Infrastructure as a Service): menyewa mesin virtual (VPS), tim memasang sendiri Nginx, PHP, RabbitMQ, Redis, dan MySQL | VPS di penyedia lokal, misalnya Biznet Gio, atau mesin virtual di AWS region Jakarta | Biaya paling rendah; kendali penuh atas konfigurasi; sesuai langsung dengan deployment diagram | Tim harus memasang, memperbarui, dan mencadangkan semuanya sendiri |
| **PaaS** (Platform as a Service): menyewa layanan siap pakai, misalnya basis data terkelola, cache terkelola, dan message broker terkelola | Amazon RDS untuk MySQL, layanan Redis terkelola, layanan RabbitMQ terkelola | Pencadangan, pembaruan, dan pemulihan diurus penyedia; keandalan lebih tinggi | Biaya jauh lebih tinggi; bergantung pada satu penyedia |
| **SaaS** (Software as a Service): memakai aplikasi jadi | Aplikasi manajemen asrama siap pakai | Paling cepat dipakai | Tidak bisa disesuaikan dengan alur Rusunawa (tarif per lantai, integrasi Sistem Keuangan UMI); tidak sesuai tujuan merancang sistem sendiri |

**Pilihan: IaaS** (mesin virtual) **di penyedia dengan pusat data di Indonesia.** Alasannya:

1. Biayanya paling sesuai untuk skala layanan Rusunawa kampus.
2. Setiap node pada deployment diagram dapat dipetakan langsung ke satu mesin virtual, sehingga desain dan penerapannya sama persis.
3. Pusat data di Indonesia memberi latensi rendah bagi pengguna di Makassar dan memudahkan pengelolaan data pribadi mahasiswa sesuai regulasi dalam negeri.
4. SaaS ditolak karena tidak memenuhi kebutuhan khusus Rusunawa. PaaS dicatat sebagai opsi peningkatan untuk basis data, jika anggaran memungkinkan dan keandalan ingin dinaikkan.

**Model penerapan: public cloud.** Server disewa dari penyedia cloud umum, tetapi node selain Web Server ditempatkan di jaringan privat (lihat 4.3.4).

Alternatif *private cloud* (server milik kampus) tidak dipilih. Berdasarkan informasi yang diperoleh tim, UMI belum memiliki pusat data sendiri; layanan kampus seperti LMS Kalam pun masih memakai server sewaan. Karena itu, pola yang sama (menyewa server) dipakai untuk sistem Rusunawa. Informasi ini berasal dari keterangan informal dan **belum diverifikasi secara resmi** dengan bagian IT UMI.

### 4.3.3 Perkiraan biaya

Perkiraan berikut memakai daftar harga VPS Biznet Gio yang diakses pada 20 Desember 2026, belum termasuk PPN. Ini **perkiraan**, bukan penawaran resmi; harga dapat berubah.

| Node | Spesifikasi | Paket (contoh) | Biaya/bulan |
|---|---|---|---|
| Web Server | 2 core, 4 GB RAM, SSD NVMe | NEO Lite Pro MS 4.2 | Rp299.000 |
| Database Server | 2 core, 4 GB RAM, SSD NVMe | NEO Lite Pro MS 4.2 | Rp299.000 |
| Worker Server | 2 core, 2 GB RAM | NEO Lite SS 2.2 | Rp100.000 |
| Message Broker Server | 1 core, 2 GB RAM | NEO Lite SS 2.1 | Rp75.000 |
| Cache Server | 1 core, 2 GB RAM | NEO Lite SS 2.1 | Rp75.000 |
| **Total** | | | **± Rp848.000/bulan** (± Rp10,2 juta/tahun) |

Ditambah biaya snapshot/cadangan sekitar Rp1.500 per GB per bulan.

Sebagai pembanding, lima mesin virtual setara t3.small (2 vCPU, 2 GB RAM) di AWS region Jakarta berharga sekitar US$19 per mesin per bulan (on-demand), atau sekitar US$96 per bulan untuk lima mesin, belum termasuk penyimpanan dan transfer data. Memakai layanan PaaS (basis data terkelola) akan menambah biaya lebih jauh.

**Dampak terhadap kualitas dan biaya:**

- **Pemisahan node menaikkan biaya, tetapi mendukung QA-01 dan QA-02.** Worker Server dan Message Broker Server terpisah membuat Web Server tidak terbebani saat 500 pendaftar masuk bersamaan.
- **Opsi hemat untuk tahap awal:** Message Broker Server dan Cache Server dapat digabung dalam satu mesin virtual (sekitar Rp75.000/bulan lebih murah). Konsekuensinya, kegagalan satu mesin berdampak pada antrean dan cache sekaligus. Ini dicatat sebagai *trade-off* untuk dievaluasi pada BAB V.
- **Penskalaan:** saat beban puncak pendaftaran, Worker Server dapat ditambah sementara (penyedia menagih per jam), lalu dikurangi setelah masa pendaftaran selesai.

### 4.3.4 Keamanan

| Aspek | Penerapan |
|---|---|
| Akses publik | Hanya Web Server yang memiliki alamat IP publik dan hanya membuka port 443 (HTTPS). Node lain berada di jaringan privat dan diblokir dari internet dengan firewall. |
| Enkripsi | Semua akses pengguna memakai HTTPS (TLS). Koneksi ke Sistem Keuangan UMI juga memakai HTTPS. |
| Hak akses | Auth Service (IAuth) memeriksa peran pengguna: Calon Penghuni, Penghuni, atau Pengelola. Setiap layanan hanya menjalankan operasi sesuai peran. |
| Basis data | Akun MySQL untuk aplikasi hanya diberi hak yang diperlukan (*least privilege*). Akun administrator tidak dipakai oleh aplikasi. |
| Rahasia | Kata sandi basis data, kunci API Sistem Keuangan UMI, dan kredensial RabbitMQ disimpan di berkas konfigurasi lingkungan (.env) di server, tidak di repositori kode. |
| Perlindungan serangan | Batas jumlah percobaan login (*rate limiting*) di Web Server dan perlindungan DDoS dari penyedia. |
| Data pribadi | Data mahasiswa (nama, NIM, kontak) hanya dapat dilihat Pengelola yang berwenang. Cadangan basis data disimpan terenkripsi. |

### 4.3.5 Operasi

| Aspek | Penerapan |
|---|---|
| Pemantauan | Memantau CPU, RAM, dan ketersediaan setiap node; khusus Message Broker Server, memantau **panjang antrean** karena antrean yang terlalu panjang adalah risiko utama pada QA-01. |
| Pencatatan (*logging*) | Log aplikasi dan log kesalahan dari Web Server dan Worker Server dikumpulkan untuk penelusuran masalah, termasuk penelusuran alur asinkron pendaftaran. |
| Pencadangan | Cadangan harian basis data rusunawa_db dan snapshot mingguan setiap mesin virtual; uji pemulihan dilakukan berkala. Mendukung QA-03. |
| Pemulihan layanan | Registration Worker dijalankan dengan pengelola proses (misalnya *supervisor*) agar otomatis hidup kembali jika berhenti. Antrean RabbitMQ bersifat *durable* sehingga pesan pendaftaran tidak hilang saat broker dimulai ulang. |
| Pembaruan aplikasi | Kode diambil dari repositori Git dan dipasang ke Web Server dan Worker Server dengan prosedur yang sama untuk setiap rilis. |
| Pengembangan lanjutan | Sesuai saran pada UTS, penerapan dapat dipindahkan ke kontainer (Docker) agar pemulihan server lebih cepat dan konfigurasi setiap node seragam. |

<!-- Sumber harga untuk daftar pustaka (Selma, T17):
- Biznet Gio, "Daftar Harga," https://www.biznetgio.com/en/pricelist (diakses 20 Des 2026)
- Biznet Gio, "NEO Lite Pro," https://biznetgio.com/product/neo-lite-pro (diakses 20 Des 2026)
- Holori, "AWS EC2 t3.small pricing in ap-southeast-3," https://calculator.holori.com/aws/ec2/t3.small/ap-southeast-3 (diakses 20 Des 2026)
Asumsi yang perlu dikonfirmasi: UMI belum punya pusat data sendiri (info informal, belum diverifikasi IT UMI), anggaran operasional Rusunawa. -->

<!-- PIC: Nurul (T22) -->
