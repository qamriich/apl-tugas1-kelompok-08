# BAB VI. Penutup

<!-- PIC: Nur Syifa Ainina (T09) · maksimal 1 halaman -->

## 6.1 Kesimpulan dan rekomendasi

**Pencapaian tujuan.** Tujuan desain pada subbab 1.2 tercapai pada tingkat rancangan. Melalui empat iterasi ADD 3.0, layanan Rusunawa yang sebelumnya berjalan manual melalui staf dan WhatsApp dirancang menjadi Sistem Informasi Layanan Rusunawa Terpadu berbasis web, dengan gaya *modular monolith*, pola Layered di setiap modul, dan pola Event-Driven untuk pendaftaran, serta didokumentasikan dalam 4+1 views dengan nama elemen yang konsisten. Ketiga skenario kualitas prioritas tertangani oleh keputusan yang dapat ditelusuri:

- **QA-01 (pendaftaran serentak):** antrean RabbitMQ dan Registration Worker, sehingga Web Server tidak menunggu basis data dan satu kamar tidak dapat dipesan dua orang (iterasi 2, ADR-004).
- **QA-03 (keandalan tiket pengaduan):** transaksi ACID di MySQL, sehingga setiap tiket tersimpan utuh dan langsung bernomor (iterasi 3, ADR-005).
- **QA-02 (akses katalog):** Redis Cache dengan pola *cache-aside*, sehingga katalog tetap cepat saat masa pendaftaran (iterasi 4, ADR-005).

**Driver yang belum tertangani sepenuhnya.** Seluruh driver tertangani **secara rancangan**, tetapi belum dibuktikan dengan pengukuran karena sistem belum dibangun. Tiga hal masih bergantung pada asumsi: angka beban puncak 500 pendaftar serentak (QA-01), ketersediaan REST API Sistem Keuangan UMI (CON-02), dan lokasi server (CON-03). Data lapangan seperti jumlah lantai hunian, jumlah kamar, dan jumlah pendaftar per periode juga belum terverifikasi oleh pengelola.

**Risiko tersisa** (hasil evaluasi ATAM, subbab 5.1).

| Risiko | Dampak | Mitigasi yang dirancang |
|---|---|---|
| Antrean pendaftaran menumpuk saat beban puncak | Konfirmasi pendaftaran tertunda lama | Pemantauan panjang antrean; penambahan Registration Worker sementara |
| Data katalog di cache tertinggal dari data sebenarnya | Kamar penuh tampil tersedia | Pembaruan cache setiap perubahan, TTL, dan pengecekan ulang oleh worker sebelum menyimpan |
| REST API Sistem Keuangan UMI tidak tersedia | Verifikasi pembayaran tidak otomatis | Cadangan verifikasi manual oleh Pengelola |
| Message Broker Server atau Cache Server hanya satu | Gangguan satu server memengaruhi pendaftaran atau kecepatan katalog | Antrean *durable*, pemulihan otomatis proses, fallback baca langsung ke MySQL |
| Cadangan basis data hanya harian | Tiket yang masuk setelah cadangan terakhir dapat hilang jika disk rusak | Pencadangan log transaksi MySQL; replikasi pada tahap lanjut |

**Rekomendasi.**

1. Mengonfirmasi data lapangan kepada pengelola Rusunawa (jumlah lantai dan kamar, kapasitas, jumlah pendaftar, alur pembayaran), lalu memperbarui skenario QA-01 dan kamus nama.
2. Mengonfirmasi ketersediaan API kepada Bagian Keuangan UMI serta kebijakan server kepada unit TI UMI sebelum implementasi.
3. Membangun prototipe alur pendaftaran dan melakukan uji beban dengan 500 permintaan serentak untuk membuktikan target QA-01, serta menguji kecepatan katalog untuk QA-02.
4. Menerapkan pemantauan panjang antrean dan log sejak awal operasi, dan mempertimbangkan kontainer (Docker) agar pemulihan server lebih cepat.


## Daftar Pustaka

Daftar pustaka lengkap (format IEEE) disusun pada berkas `final/laporan/daftar-pustaka.md` dan digabungkan di bagian ini saat penyusunan PDF final.
