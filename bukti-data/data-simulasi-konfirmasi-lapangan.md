## Data Simulasi – Konfirmasi Data Lapangan (T01)

> **Catatan penting:** dokumen ini berisi **data simulasi/asumsi untuk kebutuhan perancangan**, bukan hasil wawancara aktual. Angka yang belum dikonfirmasi kepada pengelola **tidak boleh** diperlakukan sebagai bukti empiris. Data dipakai hanya sebagai asumsi pada skenario kualitas dan rancangan, dan perlu divalidasi kepada pengelola Rusunawa sebelum dipakai sebagai data operasional.

- **Tanggal penyusunan:** 30-10-2026 (contoh)
- **Sumber yang dirujuk:** Staf/pelayanan Rusunawa (belum dikonfirmasi)
- **Penyusun:** Nur Syifa Ainina
- **Layanan yang dibahas:** Pengelolaan Rusunawa: tipe kamar, fasilitas, tarif, pendaftaran, pembayaran, dan pengaduan

### Pertanyaan dan Ringkasan Jawaban

| No | Pertanyaan | Ringkasan jawaban | Status |
|---|---|---|---|
| 1 | Berapa jumlah lantai yang digunakan untuk hunian? Apakah ada lantai untuk fungsi lain? | Data rancangan memakai empat lantai hunian: lantai 1 dan 2 kamar VIP, lantai 3 dan 4 kamar standar. Penggunaan area lain perlu dikonfirmasi. | Perlu konfirmasi (wawancara-06 menyebut lima lantai) |
| 2 | Berapa jumlah kamar per lantai dan kapasitas per kamar? | Jumlah kamar per lantai belum dikonfirmasi. Kamar VIP lantai 2 berkapasitas satu orang; kapasitas tipe lain perlu dikonfirmasi. | Perlu konfirmasi |
| 3 | Berapa tarif sewa per tipe kamar/lantai dan apa fasilitasnya? | VIP lantai 1: spring bed, AC, TV, kursi tamu, meja hias. VIP lantai 2: satu orang, Rp6.500.000 per enam bulan, spring bed, AC, kamar mandi, meja belajar. Standar lantai 3 dan 4: tempat tidur, meja belajar, lemari pakaian, kamar mandi umum, cermin. Biaya administrasi/perlengkapan Rp500.000. Tarif tipe lain perlu dikonfirmasi. | Sebagian perlu konfirmasi |
| 4 | Kapan pendaftaran dibuka dan berapa lama? | Asumsi: menjelang tahun akademik baru atau ketika kamar tersedia, sekitar dua minggu. | Asumsi |
| 5 | Berapa pendaftar per periode dan akses pada hari pertama? | Asumsi simulasi: 300–500 calon pendaftar per periode, 100–150 pertanyaan/akses pada hari pertama. Skenario 500 akses bersamaan dipakai sebagai **target uji beban QA-01**, bukan jumlah kamar atau penghuni. | Asumsi |
| 6 | Berapa rata-rata pengaduan per bulan dan jenisnya? | Asumsi simulasi: 8–12 pengaduan per bulan (fasilitas kamar, air, listrik, kebersihan). | Asumsi |
| 7 | Bagaimana metode pembayaran dan verifikasinya? | Asumsi: transfer ke rekening pengelola, penghuni mengirim bukti ke staf, staf memeriksa sebelum status diperbarui. | Asumsi |
| 8 | Apakah sistem keuangan memiliki API? | Belum ada informasi. REST API hanya opsi rancangan jika akses dan dokumentasi diberikan. | Belum diketahui |
| 9 | Apakah UMI menyediakan server/pusat data? | Asumsi: infrastruktur server UMI dapat dipertimbangkan; ketersediaan dan persetujuan unit TI perlu dikonfirmasi. | Belum diketahui |

### Temuan dan Dampak terhadap Perancangan

| Temuan (belum tervalidasi) | Dampak terhadap sistem |
|---|---|
| Kamar VIP di lantai 1–2, kamar standar di lantai 3–4 | Sistem menampilkan tipe kamar per lantai dan membedakan fasilitasnya |
| VIP lantai 2: satu orang, Rp6.500.000 per enam bulan | Sistem menampilkan kapasitas, tarif, dan periode sewa dengan jelas |
| Biaya administrasi/perlengkapan Rp500.000 | Biaya administrasi dipisahkan dari biaya sewa |
| Fasilitas pendukung: dekat kampus, satpam 24 jam, parkir, WiFi, sarana olahraga, air galon | Sistem dapat menyediakan halaman informasi fasilitas |
| Jumlah kamar, tarif selain VIP lantai 2, jumlah pendaftar, dan jumlah pengaduan belum tervalidasi | Harus dikonfirmasi sebelum dipakai sebagai data operasional atau bukti empiris |
