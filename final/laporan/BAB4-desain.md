# BAB IV. Desain, Diagram, dan Views

<!-- target 12 halaman · semua nama mengikuti final/kamus-nama.md · gambar disimpan di final/diagram/ -->

## 4.1 Ikhtisar struktur dan views

Rancangan hasil iterasi ADD dikonsolidasikan ke dalam diagram konteks, blueprint arsitektur, dan pemetaan 4+1 views. Seluruh nama aktor, komponen, dan node mengikuti `final/kamus-nama.md` agar konsisten di semua diagram.

### 4.1.1 Diagram konteks
<!-- PIC: Nurul (T18) -->

![Gambar 4.1 Diagram konteks Sistem Informasi Layanan Rusunawa Terpadu](../diagram/01-konteks.png)

*Gambar 4.1 Diagram konteks Sistem Informasi Layanan Rusunawa Terpadu. Driver: UC-01–UC-09, CON-01, CON-02.*

Diagram konteks (gaya C4, bukan UML baku) menunjukkan batas sistem dan pihak yang berinteraksi dengannya. **Calon Penghuni**, **Penghuni**, dan **Pengelola** mengakses sistem melalui web dengan HTTPS setelah login (UC-09); use case setiap aktor dirinci pada subbab 4.1.4. **Sistem Keuangan UMI** adalah sistem kampus yang sudah ada: sistem Rusunawa tidak menggantikannya, tetapi memanggilnya melalui REST API untuk memverifikasi pembayaran. Layanan yang sebelumnya tersebar di WhatsApp dan komunikasi langsung dengan staf dipusatkan ke satu sistem dengan satu titik integrasi ke luar.

### 4.1.2 Gambar arsitektur perangkat lunak (blueprint)
<!-- PIC: Nurul (T18) -->

![Gambar 4.2 Blueprint arsitektur Sistem Informasi Layanan Rusunawa Terpadu](../diagram/02-blueprint.png)

*Gambar 4.2 Blueprint arsitektur Sistem Informasi Layanan Rusunawa Terpadu. Driver: QA-01, QA-02, QA-03, CON-02.*

Blueprint (konseptual, bukan UML baku) menggambarkan lapisan, komponen utama, aliran data, dan integrasi. Sistem terdiri atas tiga lapisan (pola Layered): **Presentasi** (Web Frontend Laravel untuk browser desktop dan smartphone), **Logika Bisnis + Antrean Event** (Auth, Room, Registration, Ticket, Notification, Payment Service, ditambah RabbitMQ dan Registration Worker untuk pola Event-Driven), dan **Data** (Redis Cache untuk salinan katalog, MySQL Database dengan transaksi ACID). Empat jalur utama menunjukkan cara driver prioritas ditangani:

| Jalur | Alur | Driver | Keterangan |
|---|---|---|---|
| ① | Room Service → Redis Cache | QA-02 | Katalog kamar dan tarif dibaca dari salinan di memori. Room Service memperbarui cache setiap kali data kamar berubah. |
| ② | Registration Service → RabbitMQ → Registration Worker → MySQL | QA-01 | Pendaftaran ditampung sebagai event di antrean, lalu diproses bertahap oleh worker. Garis putus-putus menandai komunikasi asinkron. |
| ③ | Ticket Service → MySQL | QA-03 | Tiket pengaduan disimpan dalam satu transaksi ACID: data laporan, nomor tiket, status awal, dan timestamp. |
| ④ | Payment Service → Sistem Keuangan UMI | CON-02 | Verifikasi pembayaran melalui REST API. |

Registration Worker juga mengirim event status ke Notification Service. Semua komponen memakai IAuth dari Auth Service untuk otorisasi; hubungan ini tidak digambar agar diagram tetap terbaca. Rincian antarmuka ada pada component diagram (4.1.6) dan penempatan server pada deployment diagram (4.1.11).

### 4.1.3 Pemetaan views (4+1)
<!-- PIC: Nurul (T18) -->

Arsitektur didokumentasikan dengan model 4+1 views [9]. Setiap view menjawab kebutuhan stakeholder yang berbeda dan diwujudkan oleh diagram tertentu.

| View | Fokus | Diagram | Subbab | Stakeholder utama |
|---|---|---|---|---|
| Logical View | Fungsi sistem: kelas, atribut, operasi, relasi | Class diagram, diagram kelas pola desain | 4.1.5, 4.2 | Pengembang |
| Development View | Struktur kode dan modul | Component diagram, package diagram | 4.1.6, 4.1.7 | Pengembang, tim IT |
| Process View | Perilaku saat berjalan, urutan, status | Sequence, activity, state machine diagram | 4.1.8–4.1.10 | Pengembang, penguji |
| Physical View | Penempatan perangkat lunak pada server | Deployment diagram | 4.1.11 | Tim IT Support |
| +1 Scenario View | Skenario penggunaan yang menyatukan keempat view | Use case diagram | 4.1.4 | Pengelola, mahasiswa |
| Ikhtisar | Batas sistem dan struktur menyeluruh | Diagram konteks, blueprint | 4.1.1, 4.1.2 | Semua stakeholder |

Konsistensi antar-view dijaga dengan kamus nama yang sama: aktor pada use case sama dengan pengirim pesan pada sequence diagram, status kelas `Ticket` sama dengan state machine diagram, dan komponen dipetakan ke node yang sama pada deployment diagram.

### 4.1.4 Use case diagram
<!-- PIC: Syifa (T06) · Scenario View -->

![Gambar 4.3 Use case diagram Sistem Informasi Layanan Rusunawa Terpadu](../diagram/04-use-case.png)

*Gambar 4.3 Use case diagram Sistem Informasi Layanan Rusunawa Terpadu (Scenario View). Driver: UC-01–UC-09.*

Use case diagram menunjukkan siapa yang memakai sistem dan layanan apa yang dapat mereka lakukan; diagram ini adalah "+1" pada model 4+1 views. Notasi mengikuti UML 2.5.1 [10]: aktor, use case (elips), batas sistem, asosiasi, dan generalisasi (panah segitiga kosong).

- **Mahasiswa** adalah aktor abstrak. **Calon Penghuni** dan **Penghuni** mewarisi kemampuannya, sehingga keduanya dapat melihat katalog (UC-01) dan login (UC-09) tanpa garis yang berulang.
- **Calon Penghuni** mendaftar kamar (UC-02); **Penghuni** membayar sewa (UC-03), membuat tiket (UC-04), dan memantau statusnya (UC-05). **Pengelola** memverifikasi pendaftaran (UC-06), menindaklanjuti pengaduan (UC-07), mengelola data kamar (UC-08), dan login (UC-09).
- **Sistem Keuangan UMI** adalah aktor sekunder (sistem eksternal) pada UC-03, sesuai CON-02. Deskripsi setiap use case ada pada subbab 2.1.

### 4.1.5 Class diagram
<!-- PIC: Selma (T15) · Logical View -->

![Gambar 4.4 Class diagram Sistem Informasi Layanan Rusunawa Terpadu](../diagram/05-class.png)

*Gambar 4.4 Class diagram Sistem Informasi Layanan Rusunawa Terpadu (Logical View). Driver: UC-01–UC-09, QA-03.*

Class diagram menunjukkan kelas data utama beserta atribut, operasi, dan hubungannya. Angka di ujung garis adalah **multiplisitas**; misalnya "1" dan "0..*" berarti satu objek dapat terhubung dengan nol atau banyak objek lain.

| Kelas | Arti | Hubungan utama |
|---|---|---|
| User | Pengguna sistem dengan peran Calon Penghuni, Penghuni, atau Pengelola | Satu User dapat mengajukan banyak Registration dan membuat banyak Ticket |
| Floor | Lantai Rusunawa, beserta tarif dan fasilitasnya | Satu Floor terdiri atas satu atau lebih Room (komposisi: kamar tidak ada tanpa lantainya) |
| Room | Kamar, dengan kapasitas dan status ketersediaan | Satu Room dapat dipesan banyak Registration (pada periode berbeda) dan dilaporkan dalam banyak Ticket |
| Registration | Pendaftaran kamar oleh calon penghuni | Setiap Registration memesan tepat satu Room dan dapat dibayar lewat beberapa Payment (per periode sewa) |
| Payment | Tagihan dan pembayaran sewa per periode | Milik satu Registration |
| Ticket | Tiket pengaduan kerusakan | Dibuat oleh satu User, tentang satu Room; statusnya berupa objek TicketState |

Nilai status dibuat tetap dengan **enumeration**: **RegistrationStatus** (Menunggu, Diproses, Diterima, Ditolak; sesuai ADR-004), **PaymentStatus** (BelumDibayar, MenungguVerifikasi, Lunas), **RoomStatus** (Tersedia, Terisi), dan **Peran** (CalonPenghuni, Penghuni, Pengelola; dipakai Auth Service). Status Ticket memakai pola State (4.2.2), sehingga perpindahan Diterima → Diproses → Selesai dijaga oleh kelas statusnya. Semua nilai status sama dengan state machine diagram (4.1.10).

### 4.1.6 Component diagram
<!-- PIC: Nurul (T19) · Development View -->

![Gambar 4.5 Component diagram Sistem Informasi Layanan Rusunawa Terpadu](../diagram/06-component.png)

*Gambar 4.5 Component diagram Sistem Informasi Layanan Rusunawa Terpadu (Development View). Driver: QA-01, QA-02, QA-03, CON-02.*

Component diagram menunjukkan komponen perangkat lunak, antarmuka yang **disediakan** (lollipop) dan **dibutuhkan** (socket) setiap komponen, serta ketergantungan pada komponen pihak ketiga dan sistem eksternal (UML 2.5.1). Arti notasi dan daftar lengkap antarmuka setiap komponen ada di Lampiran D.1. Hal penting pada diagram:

1. **Pendaftaran tidak ditulis langsung ke basis data (QA-01).** Registration Service hanya menerbitkan event («publish») ke RabbitMQ; Registration Worker mengambilnya («consume»), mengecek kamar lewat IRoom, lalu menulis ke MySQL Database. Ini memperbaiki component diagram UTS yang masih menulis pendaftaran langsung ke tabel.
2. **Katalog kamar dibaca dari cache (QA-02).** Room Service bergantung pada Redis Cache untuk katalog dan pada MySQL Database sebagai sumber data utama.
3. **Tiket pengaduan disimpan dengan transaksi ACID (QA-03),** ditandai label «ACID» pada ketergantungan Ticket Service ke MySQL Database.
4. **Komponen terhubung lewat antarmuka (loose coupling).** Registration Service, Registration Worker, Ticket Service, dan Payment Service mengirim notifikasi melalui INotification, sehingga Notification Service dapat diganti tanpa mengubah komponen lain.

IAuth dibutuhkan semua komponen layanan, tetapi hanya ketergantungan dari Web Frontend yang digambar agar diagram tetap terbaca.

### 4.1.7 Package diagram
<!-- PIC: Nurul (T20) · Development View -->

![Gambar 4.6 Package diagram aplikasi rusunawa-app](../diagram/07-package.png)

*Gambar 4.6 Package diagram aplikasi rusunawa-app (Development View). Driver: QA-01, QA-02, QA-03, CON-02, CRN-01.*

Package diagram menunjukkan pengelompokan kode ke dalam paket dan ketergantungan antarpaket. Jika component diagram menunjukkan komponen saat sistem berjalan, package diagram menunjukkan susunan kode yang dikerjakan pengembang (UML 2.5.1: map bertab adalah paket, panah putus-putus adalah dependensi «use»).

**Struktur paket.** Seluruh kode berada dalam satu aplikasi **rusunawa-app** (*modular monolith*, iterasi 1), dibagi menjadi enam paket modul (Auth, Room, Registration, Ticket, Payment, Notification) dan satu paket **Infrastructure**. Setiap modul mengikuti pola Layered (4.2.1) dengan tiga subpaket:

| Subpaket | Lapisan | Isi (contoh modul Room) |
|---|---|---|
| Http | Presentasi | RoomController: menerima permintaan dari Web Frontend |
| Domain | Logika bisnis | RoomService, kelas Room dan Floor, antarmuka IRoom |
| Data | Akses data | RoomRepository, MySqlRoomRepository, CachedRoomRepository (pola Repository, 4.2.2) |

Paket **Infrastructure** berisi kode teknis bersama: transaksi MySQL (Persistence, QA-03), klien Redis (Cache, QA-02), *publisher* dan *consumer* RabbitMQ (Messaging, QA-01), serta klien REST API Sistem Keuangan UMI (Integration, CON-02).

**Aturan ketergantungan.** (1) Modul memakai modul lain hanya melalui **antarmuka** di subpaket Domain: Registration memakai IRoom; Registration, Ticket, dan Payment memakai INotification; semua modul memakai IAuth (CRN-01). (2) Hanya subpaket Data yang memakai Infrastructure, sehingga teknologi penyimpanan dapat diganti tanpa mengubah logika bisnis. (3) Tidak ada ketergantungan melingkar: Notification dan Auth tidak bergantung pada modul lain.

Seluruh paket dipasang sebagai artefak rusunawa-app di Web Server, sedangkan RegistrationWorker dijalankan dari kode yang sama sebagai artefak registration-worker di Worker Server (4.1.11).

### 4.1.8 Sequence diagram
<!-- PIC: Selma (T16) · Process View -->

![Gambar 4.7 Sequence diagram UC-02 Mendaftar Kamar](../diagram/08-sequence.png)

*Gambar 4.7 Sequence diagram UC-02 Mendaftar Kamar (Process View). Driver: QA-01, UC-02, CRN-03.*

Sequence diagram menunjukkan urutan pesan antarbagian sistem dari atas ke bawah. Alur yang digambarkan adalah UC-02 Mendaftar Kamar karena menangani skenario berprioritas tertinggi (QA-01). Notasi UML 2.5.1: *lifeline* (garis putus-putus vertikal), aktivasi (kotak sempit), pesan sinkron (panah penuh), pesan asinkron (panah terbuka), balasan (panah putus-putus), dan fragmen **alt** dengan syarat dalam kurung siku.

**Bagian sinkron (langkah 1–5).** Calon Penghuni mengirim formulir melalui Web Frontend ke Registration Service, yang hanya menerbitkan *EventPendaftaran* ke RabbitMQ (asinkron, tidak ditunggu) lalu langsung membalas status **Menunggu**. Karena tidak menunggu penyimpanan, waktu respons dapat dijaga di bawah 2 detik walaupun banyak pendaftar masuk bersamaan (QA-01).

**Bagian asinkron (langkah 6–17).** Registration Worker mengambil event satu per satu dan mengecek ketersediaan kamar melalui IRoom. Jika **[kamar tersedia]**, pendaftaran disimpan berstatus **Diterima** dalam satu transaksi dan kamar menjadi **Terisi**; jika **[kamar penuh]**, pendaftaran disimpan berstatus **Ditolak**. Pada kedua kasus Notification Service diberi tahu, sehingga calon penghuni tahu hasilnya (CRN-03). Worker lalu mengirim ACK ke RabbitMQ; jika worker berhenti sebelum ACK, event tetap di antrean dan diproses ulang, sehingga pendaftaran tidak hilang (ADR-004). Karena event diproses berurutan dan kamar selalu dicek sebelum disimpan, satu kamar tidak dapat diberikan kepada dua pendaftar.

### 4.1.9 Activity diagram
<!-- PIC: Syifa (T07) · Process View -->

![Gambar 4.8 Activity diagram pembuatan dan tindak lanjut tiket pengaduan](../diagram/09-activity.png)

*Gambar 4.8 Activity diagram UC-04 Membuat Tiket Pengaduan dan UC-07 Menindaklanjuti Pengaduan (Process View). Driver: QA-03, UC-04, UC-05, UC-07, CRN-03.*

Activity diagram menunjukkan urutan kegiatan sebuah proses, dibagi menjadi tiga *swimlane* (Penghuni, Sistem, Pengelola). Notasi UML 2.5.1: lingkaran hitam (awal), lingkaran berbingkai (akhir), kotak bersudut tumpul (aksi), dan belah ketupat (keputusan). Alurnya:

1. Penghuni mengisi formulir pengaduan; jika isian tidak valid, Penghuni diminta memperbaiki.
2. Sistem menyimpan laporan, nomor tiket, status **Diterima**, dan waktu laporan **dalam satu transaksi** (QA-03). Jika transaksi gagal, semuanya dibatalkan dan Penghuni diminta mengirim ulang (CRN-03), sehingga tidak ada laporan yang tersimpan setengah.
3. Jika berhasil, Penghuni melihat nomor tiketnya dan Pengelola menerima notifikasi tiket baru.
4. Pengelola memeriksa laporan; status menjadi **Diproses**, lalu **Selesai** setelah perbaikan. Setiap perubahan diberitahukan ke Penghuni dan dapat dipantau melalui UC-05.

Proses ini dipilih karena langsung menjawab masalah utama saat ini: laporan kerusakan tenggelam di WhatsApp dan tidak dapat dipantau.

### 4.1.10 State machine diagram
<!-- PIC: Syifa (T08) · Process View -->

![Gambar 4.9 State machine diagram status Ticket dan Registration](../diagram/10-state-machine.png)

*Gambar 4.9 State machine diagram status Ticket dan Registration (Process View). Driver: QA-01, QA-03, UC-02, UC-05.*

State machine diagram menunjukkan status sebuah objek dan peristiwa yang membuatnya berpindah status. Label panah ditulis dengan format **peristiwa [syarat] / aksi** (UML 2.5.1).

**A. Ticket.** Tiket dimulai berstatus **Diterima** setelah transaksi penyimpanan berhasil, menjadi **Diproses** oleh Pengelola, lalu **Selesai** setelah perbaikan; setiap perpindahan disertai pemberitahuan ke Penghuni. Perpindahan lain, misalnya langsung dari Diterima ke Selesai, tidak diizinkan (pola State, 4.2.2).

**B. Registration.** Pendaftaran berstatus **Menunggu** saat event diterbitkan ke antrean dan **Diproses** saat diambil Registration Worker. Jika kamar tersedia, pendaftaran **Diterima** dan kamar ditandai Terisi; jika penuh, pendaftaran **Ditolak**. Pada kedua kasus calon penghuni diberi tahu (ADR-004). Nama status sama dengan class diagram (4.1.5) dan kamus nama proyek.

### 4.1.11 Deployment diagram
<!-- PIC: Nurul (T21) · Physical View -->

![Gambar 4.10 Deployment diagram Sistem Informasi Layanan Rusunawa Terpadu](../diagram/11-deployment.png)

*Gambar 4.10 Deployment diagram Sistem Informasi Layanan Rusunawa Terpadu (Physical View). Driver: QA-01, QA-02, QA-03, CON-02.*

Deployment diagram menunjukkan server tempat setiap bagian perangkat lunak dijalankan dan hubungan antarserver (UML 2.5.1; arti notasi di Lampiran D.2, jalur komunikasi beserta protokol dan port di Lampiran D.3). Penempatan perangkat lunak pada node:

| Node | Lingkungan eksekusi | Artefak | Komponen yang diwujudkan |
|---|---|---|---|
| Perangkat Pengguna | Web Browser | – | – (dipakai Calon Penghuni, Penghuni, Pengelola) |
| Web Server | Nginx + PHP-FPM | rusunawa-app (Laravel) | Web Frontend, Auth Service, Room Service, Registration Service, Ticket Service, Payment Service, Notification Service |
| Worker Server | PHP CLI (queue worker) | registration-worker | Registration Worker |
| Message Broker Server | RabbitMQ | antrean pendaftaran (durable) | RabbitMQ |
| Cache Server | Redis | cache katalog kamar | Redis Cache |
| Database Server | MySQL 8 (InnoDB) | rusunawa_db | MySQL Database |
| Server Sistem Keuangan UMI | – (sistem eksternal) | – | – |

Alasan penempatan, dikaitkan dengan driver:

1. **Worker Server dan Message Broker Server dipisah dari Web Server (QA-01).** Saat 500 pendaftar mengirim formulir bersamaan, Web Server hanya menaruh event ke antrean, sedangkan pemrosesan berat dilakukan di Worker Server. Worker Server dapat ditambah tanpa mengubah Web Server.
2. **Cache Server terpisah (QA-02),** sehingga permintaan katalog tidak membebani Database Server.
3. **Database Server memakai MySQL InnoDB (QA-03),** yang mendukung transaksi ACID untuk tiket pengaduan.
4. **Hanya Web Server yang terbuka ke internet;** node lain berada di jaringan privat (4.3.4).

Komponen layanan dipasang sebagai **satu artefak aplikasi Laravel** di Web Server, sedangkan Registration Worker dipasang terpisah. Pembagian komponen tetap terlihat di component diagram, tetapi satu aplikasi membuat pengelolaan server tetap sederhana untuk skala Rusunawa.

## 4.2 Gaya arsitektur dan pola desain terpilih

<!-- PIC: Selma (T13, T14) -->

Rancangan memakai tiga tingkat keputusan yang berbeda cakupannya:

| Tingkat | Pengertian | Pilihan pada sistem ini | Diputuskan pada |
|---|---|---|---|
| **Gaya arsitektur** (*architectural style*) | Cara menyusun sistem secara keseluruhan | Modular monolith | Iterasi 1 |
| **Pola arsitektur** (*architectural pattern*) | Solusi teruji untuk masalah struktur tertentu di dalam sistem | Layered (di dalam setiap modul) dan Event-Driven (alur pendaftaran) | Iterasi 1 dan 2 |
| **Pola desain** (*design pattern*) | Solusi teruji pada tingkat kelas dan objek di dalam kode | Repository, State, Observer (subbab 4.2.2) | Rincian setelah iterasi |

### 4.2.1 Pola arsitektur

![Gambar 4.11 Pola arsitektur Layered dan Event-Driven](../diagram/12-pola-arsitektur.png)

*Gambar 4.11 Pola arsitektur Layered dan Event-Driven pada Sistem Informasi Layanan Rusunawa Terpadu. Diagram konseptual (bukan UML baku).*

**A. Pola Layered.** Kode setiap modul dibagi menjadi tiga lapisan: **Presentasi** (halaman web dan validasi input), **Logika Bisnis** (aturan layanan Rusunawa), dan **Akses Data**. Setiap lapisan hanya memanggil lapisan tepat di bawahnya. *Alasan:* cara penyimpanan dapat diatur tanpa mengubah logika bisnis, misalnya Room Service membaca katalog dari Redis Cache (QA-02) dan Ticket Service menyimpan tiket dalam transaksi ACID (QA-03). *Kelebihan:* kode rapi, mudah dirawat, dan pengembang tampilan serta data dapat bekerja terpisah. *Kekurangan:* setiap permintaan melewati beberapa lapisan, sehingga ada sedikit tambahan waktu proses.

**B. Pola Event-Driven.** Dipakai khusus untuk alur pendaftaran (QA-01). Registration Service adalah **produsen event** yang menerbitkan event ke **broker** RabbitMQ; Registration Worker adalah **konsumen** yang mengambil event satu per satu, mengecek kamar, lalu menyimpan pendaftaran. Hasilnya diteruskan ke pengguna melalui Notification Service (Gambar 4.11, ① sampai ⑦). *Alasan:* pengirim formulir tidak perlu menunggu penyimpanan selesai, sehingga sistem tetap responsif saat beban puncak (ADR-004). *Kelebihan:* tahan lonjakan, produsen dan konsumen dapat diskalakan terpisah. *Kekurangan:* konfirmasi tidak instan (*eventual consistency*) dan penelusuran kesalahan lebih sulit. Jadi, Layered mengatur kode di dalam modul, sedangkan Event-Driven mengatur komunikasi alur pendaftaran.

### 4.2.2 Pola desain

Tiga pola desain dipakai pada tingkat kelas [11] karena langsung mendukung keputusan arsitektur dan driver kualitas (notasi class diagram UML 2.5.1).

| Pola | Masalah yang diselesaikan | Dipakai pada | Driver |
|---|---|---|---|
| Repository | Logika bisnis tidak boleh bergantung pada cara data disimpan | Room Service (dan modul lain) | QA-02 |
| State | Status tiket harus berpindah dengan urutan yang benar | Ticket | QA-03, UC-05 |
| Observer | Banyak komponen perlu mengirim notifikasi tanpa saling terikat | Ticket Service, Registration Worker, Payment Service → Notification Service | UC-05, QA-01 |

**A. Repository**

![Gambar 4.12 Pola desain Repository](../diagram/13-pola-repository.png)

*Gambar 4.12 Class diagram pola Repository pada akses data kamar.*

RoomService hanya mengenal interface **RoomRepository** [12]. **MySqlRoomRepository** membaca langsung dari MySQL Database, sedangkan **CachedRoomRepository** membaca dari Redis Cache terlebih dahulu dan memakai MySqlRoomRepository jika cache kosong (*cache-aside*, ADR-005). Saat status kamar diubah, CachedRoomRepository memperbarui MySQL lalu menghapus cache lantai terkait. *Kelebihan:* cache dapat dipasang atau dilepas tanpa mengubah RoomService, dan pengujian lebih mudah. *Kekurangan:* jumlah kelas bertambah. Pola yang sama dipakai untuk TicketRepository yang menyimpan tiket dalam transaksi ACID (QA-03).

**B. State**

![Gambar 4.13 Pola desain State](../diagram/14-pola-state.png)

*Gambar 4.13 Class diagram pola State pada status tiket pengaduan.*

**Ticket** menyimpan status sebagai objek **TicketState**. Setiap status (**DiterimaState**, **DiprosesState**, **SelesaiState**) menentukan sendiri perpindahan yang boleh terjadi: tiket Diterima tidak bisa langsung Selesai, dan tiket Selesai tidak bisa berubah lagi (sesuai 4.1.10). *Kelebihan:* aturan perpindahan terkumpul di satu tempat, sehingga status tiket yang dipantau penghuni selalu valid (UC-05). *Kekurangan:* setiap status baru membutuhkan kelas baru.

**C. Observer**

![Gambar 4.14 Pola desain Observer](../diagram/15-pola-observer.png)

*Gambar 4.14 Class diagram pola Observer pada notifikasi perubahan status.*

Komponen pengubah status (**TicketService**, **RegistrationWorker**, dan Payment Service) berperan sebagai **subjek** (StatusSubject). Saat status berubah, subjek membuat **StatusEvent** dan memberi tahu semua **observer** melalui **INotification** (antarmuka yang sama dengan component diagram); **NotificationService** adalah observer yang mengirim pesan ke pengguna. *Kelebihan:* pengubah status tidak perlu tahu cara notifikasi dikirim, saluran baru (email, WhatsApp) cukup ditambahkan sebagai observer, dan Registration Worker tidak tertahan saat memberi tahu hasil (QA-01). *Kekurangan:* urutan pemanggilan observer tidak terlihat langsung di kode.

## 4.3 Rancangan berbasis komponen dan cloud

<!-- PIC: Nurul (T22) -->

### 4.3.1 Komponen, antarmuka, dan node

Node tempat setiap komponen dijalankan (4.1.11); antarmuka yang dibutuhkan dirinci di Lampiran D.1.

| Komponen | Antarmuka disediakan | Node | Driver |
|---|---|---|---|
| Web Frontend | – | Web Server | UC-01–UC-09 |
| Auth Service | IAuth | Web Server | CRN-01 |
| Room Service | IRoom | Web Server | QA-02 |
| Registration Service | IRegistration | Web Server | QA-01 |
| Ticket Service | ITicket | Web Server | QA-03 |
| Payment Service | IPayment | Web Server | CON-02 |
| Notification Service | INotification | Web Server | UC-05 |
| Registration Worker | – | Worker Server | QA-01 |
| RabbitMQ | (AMQP) | Message Broker Server | QA-01 |
| Redis Cache | (protokol Redis) | Cache Server | QA-02 |
| MySQL Database | (SQL) | Database Server | QA-03 |

### 4.3.2 Pilihan model layanan cloud

**Pilihan: IaaS** (mesin virtual) **di penyedia dengan pusat data di Indonesia** (perbandingan IaaS, PaaS, SaaS di Lampiran D.4): biayanya sesuai skala Rusunawa, setiap node dipetakan langsung ke satu mesin virtual, dan pusat data dalam negeri memberi latensi rendah bagi pengguna di Makassar serta memudahkan pengelolaan data pribadi. SaaS ditolak karena tidak memenuhi kebutuhan khusus Rusunawa; PaaS menjadi opsi peningkatan basis data.

**Model penerapan: public cloud,** dengan node selain Web Server di jaringan privat. *Private cloud* tidak dipilih karena UMI belum memiliki pusat data sendiri (LMS Kalam pun memakai server sewaan); informasi ini informal dan **belum diverifikasi** dengan bagian IT UMI.

### 4.3.3 Perkiraan biaya

Perkiraan berikut memakai daftar harga VPS Biznet Gio yang diakses pada 20 Desember 2026 [13], [14], belum termasuk PPN. Ini **perkiraan**, bukan penawaran resmi; harga dapat berubah.

| Node | Spesifikasi | Paket (contoh) | Biaya/bulan |
|---|---|---|---|
| Web Server | 2 core, 4 GB RAM, SSD NVMe | NEO Lite Pro MS 4.2 | Rp299.000 |
| Database Server | 2 core, 4 GB RAM, SSD NVMe | NEO Lite Pro MS 4.2 | Rp299.000 |
| Worker Server | 2 core, 2 GB RAM | NEO Lite SS 2.2 | Rp100.000 |
| Message Broker Server | 1 core, 2 GB RAM | NEO Lite SS 2.1 | Rp75.000 |
| Cache Server | 1 core, 2 GB RAM | NEO Lite SS 2.1 | Rp75.000 |
| **Total** | | | **± Rp848.000/bulan** (± Rp10,2 juta/tahun) |

Ditambah snapshot/cadangan sekitar Rp1.500 per GB per bulan. Sebagai pembanding, lima mesin setara t3.small (2 vCPU, 2 GB RAM) di AWS Jakarta sekitar US$19 per mesin per bulan (on-demand) [15], atau sekitar US$96 per bulan di luar penyimpanan dan transfer data.

**Dampak.** Pemisahan node menaikkan biaya, tetapi menjaga Web Server saat 500 pendaftar masuk bersamaan (QA-01, QA-02). Tahap awal dapat menggabungkan Message Broker Server dan Cache Server (sekitar Rp75.000/bulan lebih murah), dengan risiko satu kegagalan memengaruhi antrean dan cache sekaligus (*trade-off*, BAB V). Worker Server dapat ditambah sementara saat beban puncak (ditagih per jam).

### 4.3.4 Keamanan

Hanya Web Server yang terbuka ke internet (HTTPS 443); hak akses diperiksa per peran oleh Auth Service (CRN-01), dan data pribadi hanya dapat dilihat Pengelola berwenang (CON-04). Rincian per aspek di Lampiran D.5.

### 4.3.5 Operasi

Mencakup pemantauan node dan panjang antrean, log terpusat (CRN-02), cadangan harian basis data dan snapshot mingguan (CRN-04) ditambah log transaksi MySQL (mitigasi R3, 5.1), serta pemulihan otomatis Registration Worker. Rincian di Lampiran D.6.

<!-- PIC: Nurul (T22) -->
