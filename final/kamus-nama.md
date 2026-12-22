# Kamus Nama

Daftar **nama resmi** yang wajib dipakai sama persis di laporan dan **semua diagram**. Dosen memeriksa konsistensi lintas diagram: aktor di use case harus cocok dengan sequence, kelas dengan komponen, status dengan activity dan state machine, komponen dengan deployment.

> Status: **disepakati** (diperbarui pada T26, 22 Desember 2026). Nama di bawah sudah dipakai di laporan final dan diagram 01–15.

## 1. Data dasar Rusunawa

| Item | Nilai | Status |
|---|---|---|
| Nama layanan | Rusunawa Putri UMI | Fakta |
| Jumlah lantai hunian | Laporan memakai 4 lantai (lantai 1–2 VIP, lantai 3–4 standar); wawancara staf menyebut 5 | **Belum terverifikasi**: sumber T01 berlabel data simulasi |
| Jumlah kamar | Tidak dipakai dalam rancangan | Belum diketahui |
| Beban puncak pendaftaran | 500 pendaftar serentak | **Asumsi/target** (risiko R4, subbab 5.1) |

## 2. Aktor

| Nama resmi | Keterangan |
|---|---|
| Calon Penghuni | Mahasiswi yang belum tinggal di Rusunawa |
| Penghuni | Mahasiswi yang sudah tinggal di Rusunawa |
| Pengelola | Staf Rusunawa |
| Sistem Keuangan UMI | Sistem eksternal untuk verifikasi pembayaran |
| Mahasiswa {abstrak} | Induk Calon Penghuni dan Penghuni pada use case diagram; tidak memakai sistem secara langsung |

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

## 4. Driver lain

| ID | Nama singkat |
|---|---|
| QA-01 | Kinerja pendaftaran serentak |
| QA-02 | Kemudahan akses katalog kamar dan tarif |
| QA-03 | Keandalan pencatatan tiket pengaduan |
| CON-01 | Sistem berbasis web dan responsif |
| CON-02 | Verifikasi pembayaran melalui Sistem Keuangan UMI |
| CON-03 | Server sewaan (asumsi) |
| CON-04 | Pelindungan data pribadi (UU No. 27/2022) |
| CRN-01 | Hak akses per peran |
| CRN-02 | Pencatatan log dan pemantauan |
| CRN-03 | Penanganan kesalahan |
| CRN-04 | Pencadangan dan pemulihan data |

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

## 10. Paket kode (package diagram, 4.1.7)

| Nama resmi | Isi |
|---|---|
| rusunawa-app | Satu aplikasi Laravel (modular monolith) |
| Auth, Room, Registration, Payment, Ticket, Notification | Paket modul; masing-masing berisi subpaket Http, Domain, Data |
| Infrastructure | Persistence (MySQL), Cache (Redis), Messaging (RabbitMQ), Integration (REST API Sistem Keuangan UMI) |

## 11. Kelas pola desain (4.2.2)

| Pola | Nama kelas / antarmuka |
|---|---|
| Repository | RoomService, RoomRepository, MySqlRoomRepository, CachedRoomRepository |
| State | Ticket, TicketState, DiterimaState, DiprosesState, SelesaiState |
| Observer | StatusSubject, INotification, StatusEvent, NotificationService |
