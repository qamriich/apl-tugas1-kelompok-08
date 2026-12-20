# Kamus Nama

Daftar **nama resmi** yang wajib dipakai sama persis di laporan dan **semua diagram**. Dosen memeriksa konsistensi lintas diagram: aktor di use case harus cocok dengan sequence, kelas dengan komponen, status dengan activity dan state machine, komponen dengan deployment.

> Status: **DRAF**, perlu disepakati kelompok. Kalau butuh nama baru atau ingin mengganti, ubah di file ini dulu (commit `[T26] Memperbarui kamus nama`), baru dipakai di diagram.

## 1. Data dasar Rusunawa

| Item | Nilai | Status |
|---|---|---|
| Nama layanan | Rusunawa Putri UMI | Fakta |
| Jumlah lantai hunian | **4 atau 5? Menunggu T01** (wawancara staf menyebut 5, laporan UTS menulis 4) | Perlu dikonfirmasi |
| Jumlah kamar | Menunggu T01 | Perlu dikonfirmasi |
| Beban puncak pendaftaran | 500 pendaftar serentak | **Asumsi/target**, perlu dasar dari T01 |

## 2. Aktor

| Nama resmi | Keterangan |
|---|---|
| Calon Penghuni | Mahasiswi yang belum tinggal di Rusunawa |
| Penghuni | Mahasiswi yang sudah tinggal di Rusunawa |
| Pengelola | Staf Rusunawa |
| Sistem Keuangan UMI | Sistem eksternal untuk verifikasi pembayaran |

## 3. Use case

| ID | Nama resmi | Aktor |
|---|---|---|
| UC-01 | Melihat Katalog Kamar dan Tarif | Calon Penghuni, Penghuni |
| UC-02 | Mendaftar Kamar | Calon Penghuni |
| UC-03 | Membayar Sewa | Penghuni, Sistem Keuangan UMI |
| UC-04 | Membuat Tiket Pengaduan | Penghuni |
| UC-05 | Memantau Status Tiket | Penghuni |
| UC-06 | Memverifikasi Pendaftaran | Pengelola |
| UC-07 | Menindaklanjuti Pengaduan | Pengelola |
| UC-08 | Mengelola Data Kamar | Pengelola |
| UC-09 | Login | Semua aktor manusia |

## 4. Driver lain (diisi T04 dan T10)

| ID | Nama singkat |
|---|---|
| QA-01 | Kinerja pendaftaran serentak |
| QA-02 | Kemudahan akses katalog kamar dan tarif |
| QA-03 | Keandalan pencatatan tiket pengaduan |
| CON-01 | … |
| CRN-01 | … |

## 5. Komponen dan container

| Nama resmi | Jenis | Tanggung jawab |
|---|---|---|
| Web Frontend | Container (Laravel) | Antarmuka pengguna |
| Auth Service | Komponen | Login dan hak akses per peran |
| Room Service | Komponen | Data kamar, lantai, tarif, ketersediaan |
| Registration Service | Komponen | Menerima pendaftaran dan mengirimnya ke antrean |
| Registration Worker | Komponen (background) | Memproses antrean pendaftaran ke database |
| Payment Service | Komponen | Tagihan dan integrasi Sistem Keuangan UMI |
| Ticket Service | Komponen | Tiket pengaduan (transaksi ACID) |
| Notification Service | Komponen | Notifikasi perubahan status |
| Redis Cache | Container | Salinan katalog kamar |
| RabbitMQ | Container (message broker) | Antrean pendaftaran |
| MySQL Database | Container | Basis data utama |

## 6. Antarmuka

| Nama resmi | Disediakan oleh | Dipakai oleh |
|---|---|---|
| IAuth | Auth Service | Semua service |
| IRoom | Room Service | Registration Service, Registration Worker, Web Frontend |
| IRegistration | Registration Service | Web Frontend |
| IPayment | Payment Service | Web Frontend |
| ITicket | Ticket Service | Web Frontend |
| INotification | Notification Service | Registration Worker, Payment Service, Ticket Service |

## 7. Kelas utama

| Nama kelas | Atribut kunci (contoh) |
|---|---|
| User | id, nama, email, peran |
| Floor | id, nomorLantai, tarif, fasilitas |
| Room | id, nomorKamar, floorId, kapasitas, status |
| Registration | id, userId, roomId, waktuDaftar, status |
| Payment | id, registrationId, jumlah, periode, status |
| Ticket | id, nomorTiket, userId, roomId, deskripsi, status, timestamp |

## 8. Status (dipakai di activity dan state machine)

| Objek | Urutan status |
|---|---|
| Registration | Menunggu → Diproses → Diterima / Ditolak |
| Payment | Belum Dibayar → Menunggu Verifikasi → Lunas |
| Ticket | Diterima → Diproses → Selesai |
| Room | Tersedia → Terisi (→ Tersedia lagi saat penghuni keluar) |

## 9. Node deployment

| Nama resmi | Isi |
|---|---|
| Web Server | Web Frontend + service aplikasi |
| Worker Server | Registration Worker |
| Message Broker Server | RabbitMQ |
| Cache Server | Redis Cache |
| Database Server | MySQL Database |
