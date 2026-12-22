# Lampiran A. ADR lengkap

Lampiran ini memuat dua ADR final yang diringkas pada subbab 5.2. ADR-001 sampai ADR-003 adalah usulan awal dari Tugas Kelompok 1 dan disempurnakan oleh ADR-004 dan ADR-005. Semua ADR tersimpan di folder `adr/` pada repository https://github.com/qamriich/apl-tugas1-kelompok-08.

## ADR-004: Antrean Pesan RabbitMQ untuk Pendaftaran Kamar Serentak

| Atribut | Isi |
|---|---|
| **ID** | ADR-004 |
| **Status** | Diterima |
| **Tanggal** | 20-12-2026 |
| **Pengambil keputusan** | Kelompok III-08 (PIC: Nurul Qamri Ramadhina) |
| **Menyempurnakan** | ADR-001 (Tugas Kelompok 1, status Diusulkan) |
| **Driver terkait** | QA-01 (kinerja pendaftaran serentak), UC-02 (Mendaftar Kamar) |

### 1. Konteks

Pendaftaran kamar Rusunawa dibuka pada jadwal tertentu. Saat kuota dibuka, banyak calon penghuni mengirim formulir pada waktu yang hampir bersamaan. Skenario QA-01 menargetkan sistem tetap merespons dalam waktu kurang dari 2 detik dengan *downtime* 0% ketika 500 pendaftar mengirim formulir serentak.

> Catatan: angka 500 pendaftar serentak adalah **target/asumsi beban puncak**, bukan hasil pengukuran. Dasar angkanya mengikuti data lapangan pada T01 (BAB II).

Jika setiap formulir langsung ditulis ke basis data pada saat diterima (proses sinkron), ada dua masalah:

1. **Beban berlebih.** Web Server menahan ratusan koneksi yang menunggu basis data selesai menulis, sehingga berisiko mengalami *timeout* (HTTP 504) atau berhenti.
2. ***Race condition*.** Dua pendaftar dapat sama-sama berhasil memesan kamar yang sama jika permintaannya diproses pada saat yang bersamaan.

ADR-001 pada Tugas Kelompok 1 sudah mengusulkan sistem antrean, tetapi belum menentukan teknologi broker dan belum membandingkan alternatif. ADR ini menuntaskan keputusan tersebut.

### 2. Alternatif yang dipertimbangkan

| Kriteria | A. Tulis langsung + penguncian baris basis data | B. Antrean di Redis | C. Antrean di RabbitMQ |
|---|---|---|---|
| Cara kerja | Registration Service menulis langsung ke MySQL dan mengunci baris kamar (`SELECT ... FOR UPDATE`) | Pendaftaran dimasukkan ke antrean di Redis, lalu diproses worker | Pendaftaran dikirim sebagai event ke RabbitMQ, lalu diproses Registration Worker |
| Tahan lonjakan (QA-01) | Rendah. Semua permintaan tetap menunggu basis data; penguncian membuat antrean di basis data dan berisiko *timeout* | Tinggi. Web Server cukup menaruh pesan, lalu langsung merespons | Tinggi. Sama seperti B |
| Mencegah *race condition* | Ya, dengan penguncian baris | Ya, worker memproses berurutan | Ya, worker memproses berurutan |
| Pesan tidak hilang | Tidak relevan (langsung tersimpan) | Bergantung pada pengaturan penyimpanan Redis; pesan dapat hilang jika Redis berhenti sebelum data ditulis ke disk | Antrean *durable* dan konfirmasi (*acknowledgement*) dari worker: pesan dihapus hanya setelah berhasil diproses |
| Konfirmasi ke pengguna | Langsung (sinkron) | Tertunda beberapa detik | Tertunda beberapa detik |
| Kompleksitas dan biaya | Paling sederhana; tanpa server tambahan | Sedang; dapat memakai Cache Server yang sudah ada | Paling kompleks; butuh Message Broker Server tambahan (± Rp75.000/bulan, lihat 4.3.3) |
| Peran komponen | – | Redis memegang dua peran sekaligus (cache katalog dan antrean) | Peran terpisah: Redis untuk cache, RabbitMQ untuk antrean |

### 3. Keputusan

Sistem memakai **alternatif C: antrean pesan RabbitMQ** dengan pola Event-Driven untuk proses pendaftaran kamar.

- Registration Service menerima formulir, memvalidasi isian dasar, lalu menerbitkan event pendaftaran ke antrean *durable* di RabbitMQ, dan langsung memberi respons "pendaftaran diterima, sedang diproses".
- Registration Worker mengambil event satu per satu, mengecek ketersediaan kamar melalui IRoom, menyimpan pendaftaran ke MySQL Database dalam satu transaksi, lalu mengirim konfirmasi ACK ke RabbitMQ.
- Hasil pendaftaran (diterima atau ditolak karena kamar penuh) dikirim ke pengguna melalui INotification.

### 4. Rasional

1. **Memenuhi QA-01.** Web Server tidak menunggu basis data, sehingga waktu respons tetap pendek dan risiko *timeout* saat 500 pendaftar serentak dapat ditekan. Alternatif A gagal pada kriteria ini.
2. **Pendaftaran tidak hilang.** Dengan antrean *durable* dan ACK, pesan tetap tersimpan jika Registration Worker atau Message Broker Server dimulai ulang. Kepastian ini lebih kuat dibanding alternatif B, padahal pendaftaran adalah data penting bagi calon penghuni.
3. **Pemisahan peran.** Redis tetap fokus sebagai cache katalog (QA-02). Jika Redis juga dipakai sebagai antrean, lonjakan pendaftaran dapat mengganggu kecepatan katalog pada saat yang sama.
4. **Mencegah *race condition*.** Worker memproses pendaftaran secara berurutan dan mengecek ketersediaan kamar sebelum menyimpan.
5. **Biaya tambahan masih wajar.** Satu server kecil tambahan (± Rp75.000/bulan) sepadan dengan stabilitas pada hari pembukaan pendaftaran, yang menjadi prioritas (High, High) pada utility tree.

### 5. Konsekuensi

**Positif**

- Web Server tetap responsif saat beban puncak pendaftaran.
- Tidak ada dua pendaftar yang mendapat kamar yang sama.
- Kapasitas pemrosesan dapat ditambah dengan menambah Registration Worker, tanpa mengubah Web Server.
- Registration Service dan Registration Worker dapat dikembangkan dan dijalankan terpisah (*loose coupling*).

**Negatif**

- **Konfirmasi tidak instan** (*eventual consistency*): pengguna melihat status "sedang diproses" beberapa detik sebelum mendapat hasil resmi.
- **Infrastruktur bertambah**: Message Broker Server dan Worker Server harus dipasang, dipantau, dan dicadangkan.
- **Penelusuran kesalahan lebih sulit**: alur pendaftaran melewati beberapa komponen secara asinkron, sehingga butuh log yang baik.

**Risiko dan mitigasi**

| Risiko | Mitigasi |
|---|---|
| Antrean menumpuk melebihi kemampuan worker, sehingga konfirmasi tertunda lama | Pantau panjang antrean (4.3.5); tambah Registration Worker sementara saat masa pendaftaran |
| Message Broker Server berhenti | Antrean *durable*; worker dijalankan dengan pengelola proses agar hidup kembali otomatis |
| Pengguna mengirim ulang formulir karena belum menerima konfirmasi | Tampilkan status "sedang diproses" yang jelas; worker menolak pendaftaran ganda dari pengguna yang sama |

### 6. Rujukan

- BAB II: QA-01, UC-02, utility tree
- BAB III: iterasi ADD yang menangani QA-01
- BAB IV: blueprint (Gambar 4.2), component diagram (4.1.6), deployment diagram (4.1.11), perkiraan biaya (4.3.3)
- BAB V: evaluasi ATAM (5.1) dan matriks pelacakan (5.3)
- ADR-001 (Tugas Kelompok 1)
- L. Bass, P. Clements, dan R. Kazman, *Software Architecture in Practice*, 4th ed. Addison-Wesley, 2021 (taktik *Manage Demand* / antrean)

## ADR-005: Redis Cache untuk Katalog Kamar dan Transaksi ACID untuk Tiket Pengaduan

| Atribut | Isi |
|---|---|
| **ID** | ADR-005 |
| **Status** | Diterima |
| **Tanggal** | 20-12-2026 |
| **Pengambil keputusan** | Kelompok III-08 (PIC: Nurul Qamri Ramadhina) |
| **Menyempurnakan** | ADR-002 UTS ("Separasi Redis Caching dan Transaksi ACID MySQL") |
| **Driver terkait** | QA-02 (kemudahan akses katalog kamar dan tarif), QA-03 (keandalan pencatatan tiket pengaduan), UC-01, UC-04 |

### 1. Konteks

Sistem memiliki dua jenis akses data dengan kebutuhan yang berlawanan:

1. **Katalog kamar dan tarif (QA-02, UC-01)** sangat sering **dibaca** oleh calon penghuni dan penghuni, tetapi jarang berubah (hanya ketika Pengelola mengubah data kamar atau ketika kamar terisi). Targetnya: informasi ditemukan dalam maksimal 3 klik dengan waktu muat kurang dari 1,5 detik. Lonjakan pembacaan katalog terjadi bersamaan dengan masa pendaftaran, ketika basis data juga sibuk menyimpan pendaftaran (ADR-004).
2. **Tiket pengaduan (QA-03, UC-04)** jarang ditulis, tetapi **tidak boleh hilang atau tersimpan setengah**. Setiap tiket terdiri atas isi laporan, nomor tiket unik, status awal "Diterima", dan waktu laporan. Targetnya: keberhasilan pencatatan minimal 99,99% dengan kehilangan data 0%. Kondisi saat ini, laporan lewat WhatsApp sering tenggelam dan tidak dapat dilacak.

> Catatan: angka 1,5 detik dan 99,99% adalah **target** dari skenario QA, bukan hasil pengukuran.

Karena sifatnya berbeda, kedua jenis data ini diputuskan dengan pendekatan berbeda dalam satu ADR, agar pembagian peran antara Redis dan MySQL terlihat jelas.

### 2. Alternatif yang dipertimbangkan

#### 2.1 Untuk katalog kamar (QA-02)

| Kriteria | A1. Baca langsung dari MySQL (dengan indeks dan kueri yang dioptimalkan) | A2. Cache Redis (*cache-aside*) | A3. Halaman katalog statis yang dibuat ulang berkala |
|---|---|---|---|
| Kecepatan baca | Cukup untuk beban normal; melambat saat basis data sibuk pada masa pendaftaran | Sangat cepat (dari memori) | Sangat cepat |
| Beban ke basis data | Setiap pembukaan katalog menambah kueri ke MySQL | Hampir tidak ada; MySQL hanya dibaca saat cache kosong | Tidak ada, kecuali saat halaman dibuat ulang |
| Kesegaran data | Selalu terbaru | Terbaru jika cache diperbarui setiap ada perubahan | Bisa tertinggal sampai halaman dibuat ulang; kamar yang sudah penuh dapat masih tampil kosong |
| Kompleksitas dan biaya | Paling sederhana; tanpa server tambahan | Butuh Cache Server (± Rp75.000/bulan) dan logika pembaruan cache | Butuh penjadwal pembuatan halaman |

#### 2.2 Untuk tiket pengaduan (QA-03)

| Kriteria | B1. Transaksi ACID di MySQL (InnoDB) | B2. Basis data dokumen (NoSQL) | B3. Tiket lewat antrean asinkron, seperti pendaftaran |
|---|---|---|---|
| Laporan tersimpan utuh atau tidak sama sekali | Ya, seluruh langkah dalam satu transaksi | Hanya dalam satu dokumen; sulit dijaga jika melibatkan data lain (kamar, pengguna) | Ya, tetapi bergantung pada antrean dan worker berjalan benar |
| Nomor tiket unik | Dijamin oleh kunci unik di basis data | Perlu mekanisme tambahan | Dibuat belakangan oleh worker |
| Konfirmasi ke penghuni | Langsung (nomor tiket diterima saat itu juga) | Langsung | Tertunda |
| Kesesuaian dengan sistem | Satu basis data dengan data lain (kamar, pengguna, pembayaran) | Menambah satu jenis basis data lagi | Menambah beban antrean tanpa kebutuhan, karena volume tiket kecil |

### 3. Keputusan

1. **Katalog kamar memakai alternatif A2: Redis Cache dengan pola *cache-aside*.**
   - Room Service membaca katalog dari Redis Cache terlebih dahulu. Jika data tidak ada di cache, Room Service membaca dari MySQL Database lalu menyimpannya ke cache.
   - Setiap kali data kamar berubah (Pengelola mengubah kamar atau tarif, atau Registration Worker menyimpan pendaftaran yang membuat kamar terisi), data kamar di cache dihapus atau diperbarui (*cache invalidation*).
   - Setiap data cache juga diberi batas umur (TTL) sebagai pengaman, agar data tidak basi terlalu lama jika ada pembaruan yang terlewat.
2. **Tiket pengaduan memakai alternatif B1: transaksi ACID di MySQL (InnoDB).**
   - Ticket Service menyimpan isi laporan, nomor tiket unik, status awal "Diterima", dan waktu laporan dalam **satu transaksi**. Jika salah satu langkah gagal, seluruh transaksi dibatalkan dan penghuni diminta mengirim ulang.
   - Pencatatan pembayaran oleh Payment Service memakai transaksi dengan cara yang sama.

### 4. Rasional

1. **QA-02 tetap terjaga saat masa pendaftaran.** Katalog paling banyak dibuka tepat saat pendaftaran dibuka, ketika MySQL sedang sibuk menyimpan pendaftaran. Dengan Redis, pembacaan katalog tidak menambah beban MySQL. A1 sebenarnya cukup untuk beban normal karena data kamar Rusunawa tidak besar, tetapi tidak melindungi basis data pada saat puncak.
2. **Data katalog harus akurat.** A3 ditolak karena kamar yang sudah penuh dapat masih tampil kosong, sehingga calon penghuni memilih kamar yang tidak tersedia.
3. **QA-03 membutuhkan jaminan "utuh atau tidak sama sekali".** B1 memberi jaminan itu dan nomor tiket unik langsung diberikan, sehingga penghuni bisa melacak laporannya. Ini menjawab masalah laporan yang tenggelam di WhatsApp.
4. **Volume tiket kecil.** Penguncian transaksi tidak menjadi masalah kinerja, sehingga B3 (antrean) tidak diperlukan. B2 ditolak karena menambah jenis basis data baru tanpa manfaat yang jelas.
5. **Peran yang jelas.** Redis khusus untuk membaca katalog dengan cepat; MySQL khusus sebagai sumber data utama yang andal. Pembagian ini juga mendukung keputusan ADR-004, di mana Redis tidak dipakai sebagai antrean.

### 5. Konsekuensi

**Positif**

- Katalog kamar dan tarif tampil cepat, termasuk saat masa pendaftaran.
- Beban MySQL berkurang, sehingga lebih banyak kapasitas untuk menyimpan pendaftaran dan tiket.
- Setiap tiket pengaduan tersimpan utuh, punya nomor unik, dan dapat dilacak statusnya.

**Negatif**

- **Logika pembaruan cache** harus dibuat dan diuji. Jika ada perubahan data kamar yang lupa memperbarui cache, katalog dapat menampilkan data basi sampai TTL habis.
- **Satu server tambahan** (Cache Server) harus dipasang dan dipantau.
- **Penulisan tiket sedikit lebih lambat** karena penguncian transaksi, terutama jika banyak laporan masuk pada saat yang sama. Dengan volume tiket Rusunawa, dampak ini dinilai kecil.

**Risiko dan mitigasi**

| Risiko | Mitigasi |
|---|---|
| Katalog menampilkan kamar yang sebenarnya sudah penuh (cache basi) | Pembaruan cache pada setiap perubahan data kamar + TTL sebagai pengaman; Registration Worker tetap mengecek ketersediaan kamar di MySQL sebelum menyimpan pendaftaran (ADR-004), sehingga data basi tidak menyebabkan pemesanan ganda |
| Cache Server berhenti | Room Service otomatis membaca langsung dari MySQL (lebih lambat, tetapi katalog tetap tersedia) |
| Transaksi tiket gagal di tengah jalan | Transaksi dibatalkan seluruhnya; penghuni mendapat pesan gagal dan dapat mengirim ulang; cadangan harian basis data (4.3.5) |

### 6. Rujukan

- BAB II: QA-02, QA-03, UC-01, UC-04, utility tree
- BAB III: iterasi ADD yang menangani QA-02 dan QA-03
- BAB IV: blueprint (Gambar 4.2, jalur ① dan ③), component diagram (4.1.6), deployment diagram (4.1.11), keamanan dan operasi (4.3.4–4.3.5)
- BAB V: evaluasi ATAM (5.1) dan matriks pelacakan (5.3)
- ADR-004 (antrean RabbitMQ untuk pendaftaran)
- ADR-002 UTS (Separasi Redis Caching dan Transaksi ACID MySQL)
- L. Bass, P. Clements, dan R. Kazman, *Software Architecture in Practice*, 4th ed. Addison-Wesley, 2021 (taktik *Maintain Multiple Copies of Data* dan transaksi)
