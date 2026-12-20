# ADR-004: Antrean Pesan RabbitMQ untuk Pendaftaran Kamar Serentak

| Atribut | Isi |
|---|---|
| **ID** | ADR-004 |
| **Status** | Diterima |
| **Tanggal** | 20-12-2026 |
| **Pengambil keputusan** | Kelompok III-08 (PIC: Nurul Qamri Ramadhina) |
| **Menyempurnakan** | ADR-001 (Tugas Kelompok 1, status Diusulkan) |
| **Driver terkait** | QA-01 (kinerja pendaftaran serentak), UC-02 (Mendaftar Kamar) |

## 1. Konteks

Pendaftaran kamar Rusunawa dibuka pada jadwal tertentu. Saat kuota dibuka, banyak calon penghuni mengirim formulir pada waktu yang hampir bersamaan. Skenario QA-01 menargetkan sistem tetap merespons dalam waktu kurang dari 2 detik dengan *downtime* 0% ketika 500 pendaftar mengirim formulir serentak.

> Catatan: angka 500 pendaftar serentak adalah **target/asumsi beban puncak**, bukan hasil pengukuran. Dasar angkanya mengikuti data lapangan pada T01 (BAB II).

Jika setiap formulir langsung ditulis ke basis data pada saat diterima (proses sinkron), ada dua masalah:

1. **Beban berlebih.** Web Server menahan ratusan koneksi yang menunggu basis data selesai menulis, sehingga berisiko mengalami *timeout* (HTTP 504) atau berhenti.
2. ***Race condition*.** Dua pendaftar dapat sama-sama berhasil memesan kamar yang sama jika permintaannya diproses pada saat yang bersamaan.

ADR-001 pada Tugas Kelompok 1 sudah mengusulkan sistem antrean, tetapi belum menentukan teknologi broker dan belum membandingkan alternatif. ADR ini menuntaskan keputusan tersebut.

## 2. Alternatif yang dipertimbangkan

| Kriteria | A. Tulis langsung + penguncian baris basis data | B. Antrean di Redis | C. Antrean di RabbitMQ |
|---|---|---|---|
| Cara kerja | Registration Service menulis langsung ke MySQL dan mengunci baris kamar (`SELECT ... FOR UPDATE`) | Pendaftaran dimasukkan ke antrean di Redis, lalu diproses worker | Pendaftaran dikirim sebagai event ke RabbitMQ, lalu diproses Registration Worker |
| Tahan lonjakan (QA-01) | Rendah. Semua permintaan tetap menunggu basis data; penguncian membuat antrean di basis data dan berisiko *timeout* | Tinggi. Web Server cukup menaruh pesan, lalu langsung merespons | Tinggi. Sama seperti B |
| Mencegah *race condition* | Ya, dengan penguncian baris | Ya, worker memproses berurutan | Ya, worker memproses berurutan |
| Pesan tidak hilang | Tidak relevan (langsung tersimpan) | Bergantung pada pengaturan penyimpanan Redis; pesan dapat hilang jika Redis berhenti sebelum data ditulis ke disk | Antrean *durable* dan konfirmasi (*acknowledgement*) dari worker: pesan dihapus hanya setelah berhasil diproses |
| Konfirmasi ke pengguna | Langsung (sinkron) | Tertunda beberapa detik | Tertunda beberapa detik |
| Kompleksitas dan biaya | Paling sederhana; tanpa server tambahan | Sedang; dapat memakai Cache Server yang sudah ada | Paling kompleks; butuh Message Broker Server tambahan (± Rp75.000/bulan, lihat 4.3.3) |
| Peran komponen | – | Redis memegang dua peran sekaligus (cache katalog dan antrean) | Peran terpisah: Redis untuk cache, RabbitMQ untuk antrean |

## 3. Keputusan

Sistem memakai **alternatif C: antrean pesan RabbitMQ** dengan pola Event-Driven untuk proses pendaftaran kamar.

- Registration Service menerima formulir, memvalidasi isian dasar, lalu menerbitkan event pendaftaran ke antrean *durable* di RabbitMQ, dan langsung memberi respons "pendaftaran diterima, sedang diproses".
- Registration Worker mengambil event satu per satu, mengecek ketersediaan kamar melalui IRoom, menyimpan pendaftaran ke MySQL Database dalam satu transaksi, lalu mengirim konfirmasi ACK ke RabbitMQ.
- Hasil pendaftaran (diterima atau ditolak karena kamar penuh) dikirim ke pengguna melalui INotification.

## 4. Rasional

1. **Memenuhi QA-01.** Web Server tidak menunggu basis data, sehingga waktu respons tetap pendek dan risiko *timeout* saat 500 pendaftar serentak dapat ditekan. Alternatif A gagal pada kriteria ini.
2. **Pendaftaran tidak hilang.** Dengan antrean *durable* dan ACK, pesan tetap tersimpan jika Registration Worker atau Message Broker Server dimulai ulang. Kepastian ini lebih kuat dibanding alternatif B, padahal pendaftaran adalah data penting bagi calon penghuni.
3. **Pemisahan peran.** Redis tetap fokus sebagai cache katalog (QA-02). Jika Redis juga dipakai sebagai antrean, lonjakan pendaftaran dapat mengganggu kecepatan katalog pada saat yang sama.
4. **Mencegah *race condition*.** Worker memproses pendaftaran secara berurutan dan mengecek ketersediaan kamar sebelum menyimpan.
5. **Biaya tambahan masih wajar.** Satu server kecil tambahan (± Rp75.000/bulan) sepadan dengan stabilitas pada hari pembukaan pendaftaran, yang menjadi prioritas (High, High) pada utility tree.

## 5. Konsekuensi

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

## 6. Rujukan

- BAB II: QA-01, UC-02, utility tree
- BAB III: iterasi ADD yang menangani QA-01
- BAB IV: blueprint (Gambar 4.2), component diagram (4.1.6), deployment diagram (4.1.11), perkiraan biaya (4.3.3)
- BAB V: evaluasi ATAM (5.1) dan matriks pelacakan (5.3)
- ADR-001 (Tugas Kelompok 1)
- L. Bass, P. Clements, dan R. Kazman, *Software Architecture in Practice*, 4th ed. Addison-Wesley, 2021 (taktik *Manage Demand* / antrean)
