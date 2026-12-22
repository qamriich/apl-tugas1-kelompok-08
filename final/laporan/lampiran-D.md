# Lampiran D. Rincian pendukung BAB IV

Bagian berikut dipindahkan dari BAB IV agar BAB I–VI memenuhi batas 30 halaman. Isinya tidak diubah.

## D.1 Notasi component diagram dan daftar antarmuka komponen (subbab 4.1.6)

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

## D.2 Notasi deployment diagram (subbab 4.1.11)

- **Node «device»** (kotak tiga dimensi) adalah perangkat atau server.
- **Node «executionEnvironment»** (kotak tiga dimensi di dalam node) adalah perangkat lunak dasar tempat aplikasi berjalan, misalnya MySQL atau PHP-FPM.
- **«artifact»** (kotak dengan ikon dokumen) adalah berkas atau program yang dipasang. Komponen dari component diagram (4.1.6) yang diwujudkan oleh setiap artefak dicantumkan pada tabel di bawah.
- **Garis utuh** adalah jalur komunikasi, dengan label protokol dan port.

## D.3 Jalur komunikasi antar-node (subbab 4.1.11)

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

## D.4 Perbandingan model layanan cloud (subbab 4.3.2)

| Model | Contoh untuk sistem ini | Kelebihan | Kekurangan |
|---|---|---|---|
| **IaaS** (Infrastructure as a Service): menyewa mesin virtual (VPS), tim memasang sendiri Nginx, PHP, RabbitMQ, Redis, dan MySQL | VPS di penyedia lokal, misalnya Biznet Gio, atau mesin virtual di AWS region Jakarta | Biaya paling rendah; kendali penuh atas konfigurasi; sesuai langsung dengan deployment diagram | Tim harus memasang, memperbarui, dan mencadangkan semuanya sendiri |
| **PaaS** (Platform as a Service): menyewa layanan siap pakai, misalnya basis data terkelola, cache terkelola, dan message broker terkelola | Amazon RDS untuk MySQL, layanan Redis terkelola, layanan RabbitMQ terkelola | Pencadangan, pembaruan, dan pemulihan diurus penyedia; keandalan lebih tinggi | Biaya jauh lebih tinggi; bergantung pada satu penyedia |
| **SaaS** (Software as a Service): memakai aplikasi jadi | Aplikasi manajemen asrama siap pakai | Paling cepat dipakai | Tidak bisa disesuaikan dengan alur Rusunawa (tarif per lantai, integrasi Sistem Keuangan UMI); tidak sesuai tujuan merancang sistem sendiri |

## D.5 Rincian keamanan (subbab 4.3.4)

| Aspek | Penerapan |
|---|---|
| Akses publik | Hanya Web Server yang memiliki alamat IP publik dan hanya membuka port 443 (HTTPS). Node lain berada di jaringan privat dan diblokir dari internet dengan firewall. |
| Enkripsi | Semua akses pengguna memakai HTTPS (TLS). Koneksi ke Sistem Keuangan UMI juga memakai HTTPS. |
| Hak akses | Auth Service (IAuth) memeriksa peran pengguna: Calon Penghuni, Penghuni, atau Pengelola. Setiap layanan hanya menjalankan operasi sesuai peran. |
| Basis data | Akun MySQL untuk aplikasi hanya diberi hak yang diperlukan (*least privilege*). Akun administrator tidak dipakai oleh aplikasi. |
| Rahasia | Kata sandi basis data, kunci API Sistem Keuangan UMI, dan kredensial RabbitMQ disimpan di berkas konfigurasi lingkungan (.env) di server, tidak di repositori kode. |
| Perlindungan serangan | Batas jumlah percobaan login (*rate limiting*) di Web Server dan perlindungan DDoS dari penyedia. |
| Data pribadi | Data mahasiswa (nama, NIM, kontak) hanya dapat dilihat Pengelola yang berwenang. Cadangan basis data disimpan terenkripsi. |

## D.6 Rincian operasi (subbab 4.3.5)

| Aspek | Penerapan |
|---|---|
| Pemantauan | Memantau CPU, RAM, dan ketersediaan setiap node; khusus Message Broker Server, memantau **panjang antrean** karena antrean yang terlalu panjang adalah risiko utama pada QA-01. |
| Pencatatan (*logging*) | Log aplikasi dan log kesalahan dari Web Server dan Worker Server dikumpulkan untuk penelusuran masalah, termasuk penelusuran alur asinkron pendaftaran. |
| Pencadangan | Cadangan harian basis data rusunawa_db dan snapshot mingguan setiap mesin virtual; uji pemulihan dilakukan berkala. Mendukung QA-03. |
| Pemulihan layanan | Registration Worker dijalankan dengan pengelola proses (misalnya *supervisor*) agar otomatis hidup kembali jika berhenti. Antrean RabbitMQ bersifat *durable* sehingga pesan pendaftaran tidak hilang saat broker dimulai ulang. |
| Pembaruan aplikasi | Kode diambil dari repositori Git dan dipasang ke Web Server dan Worker Server dengan prosedur yang sama untuk setiap rilis. |
| Pengembangan lanjutan | Sesuai saran pada UTS, penerapan dapat dipindahkan ke kontainer (Docker) agar pemulihan server lebih cepat dan konfigurasi setiap node seragam. |
