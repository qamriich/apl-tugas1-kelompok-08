# BAB I. Pendahuluan

<!-- PIC: Nur Syifa Ainina (T02) -->

## 1.1 Latar belakang dan masalah utama

Rusunawa Putri Universitas Muslim Indonesia (UMI) adalah layanan hunian bagi mahasiswi yang berada di bawah subsistem *Academic Management*. Layanan ini mencakup empat kegiatan utama: pendaftaran calon penghuni, penyampaian informasi kamar dan tarif sewa di setiap lantai, pembayaran sewa, dan penanganan pengaduan fasilitas. Pengguna layanan adalah calon penghuni, penghuni, dan staf pengelola Rusunawa.

Saat ini seluruh proses tersebut dijalankan secara manual. Calon penghuni harus menghubungi staf untuk menanyakan tarif dan kamar yang kosong; staf kemudian memeriksa ketersediaan kamar dan menyampaikan pilihannya. Informasi tagihan disampaikan melalui grup WhatsApp atau pesan pribadi, dan laporan kerusakan fasilitas juga dikirim melalui WhatsApp tanpa pencatatan resmi.

**Masalah utama:** layanan Rusunawa belum memiliki sistem informasi resmi yang menyatukan pendaftaran, informasi kamar dan tarif, pembayaran, dan pengaduan.

**Dampak:**

- Calon penghuni bergantung pada ketersediaan staf untuk memperoleh informasi dasar, dan berpotensi melewatkan pengumuman penting.
- Data pendaftaran, ketersediaan kamar, dan pembayaran tidak tersimpan di satu tempat, sehingga sulit diperbarui dan dilacak.
- Laporan kerusakan mudah tenggelam di percakapan WhatsApp dan tidak dapat dipantau tindak lanjutnya.

**Bukti riil:**

| Aspek | Keterangan |
|---|---|
| Sumber | 6 responden: 5 mahasiswa (calon penghuni dan penghuni) dan 1 staf pelayanan Rusunawa |
| Waktu | 25 Oktober 2026 |
| Metode | Wawancara dengan daftar pertanyaan yang sama [1]; ringkasan jawaban disimpan di `/bukti-data` (Lampiran B) |
| Temuan | (1) Pendaftaran dilakukan dengan menghubungi staf langsung, tanpa tahap seleksi; calon penghuni memilih kamar berdasarkan ketersediaan, lantai, tarif, dan fasilitas. (2) Tarif dan fasilitas berbeda di setiap lantai. (3) Informasi pembayaran disampaikan lewat grup WhatsApp atau pesan pribadi. (4) Pengaduan disampaikan lewat WhatsApp dan belum dicatat atau dipantau secara terpusat. (5) Staf dan mahasiswa sama-sama menyatakan perlunya sistem informasi terpadu, termasuk fitur pengaduan yang dapat dipantau. |

## 1.2 Tujuan desain dan jenis proyek (Design Purpose)

**Tujuan desain:** merancang arsitektur perangkat lunak untuk Sistem Informasi Layanan Rusunawa Terpadu berbasis web, yang menggantikan proses manual melalui staf dan WhatsApp, serta memenuhi tiga kebutuhan kualitas utama: tahan terhadap lonjakan pendaftaran serentak, cepat dan mudah dalam menampilkan informasi kamar, dan andal dalam mencatat pengaduan.

| Aspek | Keterangan |
|---|---|
| Jenis proyek | ***Greenfield***: sistem dirancang dari nol karena layanan belum memiliki sistem informasi. Satu-satunya sistem yang sudah ada dan perlu dihubungkan adalah Sistem Keuangan UMI. |
| Alasan | Masalah utama berasal dari tidak adanya sistem, bukan dari kelemahan sistem lama, sehingga tidak ada arsitektur lama yang perlu dipertahankan. |
| Kedalaman desain | Arsitektur tingkat sistem sampai tingkat komponen, antarmuka, kelas utama, dan penempatan pada server (*deployment*). Implementasi kode, desain tampilan, dan pengujian sistem nyata tidak termasuk. |
| Metode | Attribute-Driven Design (ADD) 3.0 dalam empat iterasi (BAB III), didokumentasikan dengan model 4+1 views (BAB IV) dan dievaluasi dengan ATAM (BAB V). |
| Kriteria keberhasilan | (1) Setiap driver prioritas tinggi (BAB II) memiliki keputusan arsitektur yang dapat ditelusuri ke iterasi, ADR, dan diagram. (2) Evaluasi ATAM tidak menyisakan risiko tinggi tanpa mitigasi. (3) Seluruh diagram konsisten satu sama lain dan dengan kamus nama proyek. |

## 1.3 Ruang lingkup dan stakeholder

**Termasuk dalam ruang lingkup:**

- Katalog kamar dan tarif per lantai, serta pengelolaan data kamar oleh pengelola
- Pendaftaran kamar dan verifikasi pendaftaran
- Tagihan dan pembayaran sewa, termasuk verifikasi melalui Sistem Keuangan UMI
- Tiket pengaduan kerusakan dan pemantauan statusnya
- Notifikasi perubahan status, serta login dan hak akses per peran

**Tidak termasuk dalam ruang lingkup:**

- Implementasi kode program dan pengujian sistem nyata
- Sistem Keuangan UMI itu sendiri (hanya dihubungkan)
- Tahap seleksi calon penghuni, karena layanan saat ini tidak memakai seleksi
- Aplikasi mobile native (sistem diakses melalui browser, termasuk dari smartphone)
- Pengelolaan inventaris, kebersihan, dan kepegawaian Rusunawa

**Stakeholder:**

| Stakeholder | Peran | Power / Interest | Concern utama | Alasan penempatan |
|---|---|---|---|---|
| Pengelola Rusunawa | Mengelola kamar, memverifikasi pendaftaran, memantau pembayaran, menindaklanjuti pengaduan | T / T (Key Player) | Data terpusat, pengaduan tercatat, beban kerja berkurang | Pengguna utama sehari-hari dan penentu kebutuhan layanan |
| Pimpinan kampus / Rektorat | Mengawasi operasional dan menyetujui anggaran | T / R (Keep Satisfied) | Biaya, citra layanan kampus, laporan | Berwenang atas anggaran, tetapi tidak terlibat dalam operasi harian |
| Bagian Keuangan UMI | Pemilik Sistem Keuangan UMI | T / R (Keep Satisfied) | Keamanan data keuangan dan keabsahan integrasi | Menentukan apakah dan bagaimana integrasi pembayaran diizinkan |
| Calon penghuni dan penghuni (mahasiswi) | Mencari informasi, mendaftar, membayar, mengadu | R / T (Keep Informed) | Informasi mudah ditemukan, pendaftaran lancar, laporan ditindaklanjuti | Paling terdampak oleh kualitas layanan, tetapi tidak menentukan keputusan teknis |
| Tim pengembang dan IT support | Membangun, memasang, dan memelihara sistem | R / R (Monitor) | Kemudahan pemeliharaan, pemantauan, dan pemulihan | Menjalankan keputusan arsitektur, bukan menetapkan kebutuhan layanan |

Keterangan: T = tinggi, R = rendah.
