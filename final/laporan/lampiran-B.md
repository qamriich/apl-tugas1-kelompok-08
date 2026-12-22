# Lampiran B. Bukti studi kasus

Wawancara dilakukan pada 25 Oktober 2026 dengan enam responden. Responden ditulis berdasarkan peran saja, tanpa nama. Ringkasan lengkap (pertanyaan dan jawaban) tersimpan di folder `bukti-data/` pada repository. Tabel berikut memuat temuan dari setiap wawancara yang dipakai dalam laporan.

| No | Responden (peran) | Pewawancara | Temuan yang dipakai pada laporan | Berkas |
|---|---|---|---|---|
| 1 | Mahasiswa Semester 5 | Nur Syifa Ainina | Informasi pendaftaran masih perlu ditingkatkan; Informasi ketersediaan kamar dan biaya sewa perlu disediakan secara terpusat; Penghuni membutuhkan layanan pengaduan resmi yang dapat dipantau. | `wawancara-01.md` |
| 2 | Maba | Nur Syifa Ainina | Informasi mengenai persyaratan penghuni perempuan perlu disampaikan secara jelas; Informasi tarif dan ketersediaan kamar membantu calon penghuni menentukan pilihan; Sistem pengaduan perlu menyimpan laporan dan menyediakan informasi status penanganan. | `wawancara-02.md` |
| 3 | Mahasiswa yang pernah tinggal di rusunawa | Nur Syifa Ainina | Informasi online diperlukan agar calon penghuni mudah memperoleh informasi yang lengkap; Informasi terbaru perlu dibedakan dari pengumuman lama; Pusat informasi dan saluran pengaduan resmi dapat membantu meningkatkan keteraturan layanan. | `wawancara-03.md` |
| 4 | Mahasiswa semester 5 | Nur Syifa Ainina | Informasi pendaftaran perlu mudah diakses dan disajikan secara lengkap; Informasi mengenai ketentuan penghuni dan tarif setiap lantai perlu disampaikan sejak awal; Kontak pengelola dan layanan pengaduan perlu tersedia melalui kanal resmi. | `wawancara-04.md` |
| 5 | Mahasiswa | Nur Syifa Ainina | Informasi perlu disajikan secara sistematis dan terpusat; Pengumuman dan informasi pembayaran perlu mudah ditemukan kembali; Penghuni membutuhkan fitur pemantauan status pengaduan. | `wawancara-05.md` |
| 6 | Staf/Pelayanan Rusunawa | Nur Syifa Ainina | Pendaftaran dilakukan melalui komunikasi langsung dengan staf tanpa tahapan seleksi formal; Calon penghuni memilih kamar berdasarkan ketersediaan, pilihan lantai, tarif, dan fasilitas; Rusunawa memiliki lima lantai dengan perbedaan tarif dan fasilitas; Informasi pendaftaran, kamar, dan pembayaran belum dikelola dalam satu sistem terintegrasi; Pengaduan disampaikan melalui grup WhatsApp atau pesan pribadi dan belum memiliki pencatatan serta pemantauan terpusat; Sistem informasi terpadu dibutuhkan untuk mendukung pengelolaan pendaftaran, kamar, tarif, pembayaran, dan pengaduan. | `wawancara-06.md` |

## Data simulasi konfirmasi lapangan (T01)

Dokumen konfirmasi lapangan (`bukti-data/data-simulasi-konfirmasi-lapangan.md`) berlabel **data simulasi/asumsi**, bukan hasil wawancara aktual. Isinya hanya dipakai sebagai asumsi rancangan dan **tidak** diperlakukan sebagai bukti empiris. Karena itu tugas T01 berstatus Tunda (Lampiran C).

| Temuan (belum tervalidasi) | Dampak terhadap sistem |
|---|---|
| Kamar VIP di lantai 1–2, kamar standar di lantai 3–4 | Sistem menampilkan tipe kamar per lantai dan membedakan fasilitasnya |
| VIP lantai 2: satu orang, Rp6.500.000 per enam bulan | Sistem menampilkan kapasitas, tarif, dan periode sewa dengan jelas |
| Biaya administrasi/perlengkapan Rp500.000 | Biaya administrasi dipisahkan dari biaya sewa |
| Fasilitas pendukung: dekat kampus, satpam 24 jam, parkir, WiFi, sarana olahraga, air galon | Sistem dapat menyediakan halaman informasi fasilitas |
| Jumlah kamar, tarif selain VIP lantai 2, jumlah pendaftar, dan jumlah pengaduan belum tervalidasi | Harus dikonfirmasi sebelum dipakai sebagai data operasional atau bukti empiris |


Perbedaan yang belum terselesaikan: wawancara staf (wawancara-06) menyebut lima lantai, sedangkan dokumen simulasi memakai empat lantai hunian. Angka 500 pendaftar serentak pada QA-01 adalah target uji beban (asumsi), bukan data lapangan.
