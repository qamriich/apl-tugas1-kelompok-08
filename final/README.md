# Final Project – Arsitektur Perangkat Lunak (ADD 3.0)

**Sistem Informasi Layanan Rusunawa Terpadu**
Kelompok III-08 · Kelas B1 · Teknik Informatika · Fakultas Ilmu Komputer · Universitas Muslim Indonesia · 2026
Dosen pengampu: Mardiyyah Hasnawi, S.Kom., M.T.

Final project ini melanjutkan Tugas Kelompok 1 (`/laporan`) dan UTS (`/uts`), lalu merancang ulang arsitektur dengan metode **Attribute-Driven Design (ADD) 3.0**.

**Laporan final (PDF):** [`final/FinalProject_III_08_Rusunawa.pdf`](FinalProject_III_08_Rusunawa.pdf) · BAB I–VI: 30 halaman

## Anggota

| Kode | Nama | Stambuk | Akun GitHub |
|---|---|---|---|
| A1 | Nurul Qamri Ramadhina (koordinator) | 13020240028 | @qamriich |
| A2 | Selma Lia Putri | 13020240274 | @helmaliaputri200506-prog |
| A3 | Nur Syifa Ainina | 13020240059 | @aininanursyifa |

## Ringkasan rancangan

| Aspek | Isi |
|---|---|
| Gaya arsitektur | Modular monolith (Laravel) |
| Pola arsitektur | Layered di setiap modul; Event-Driven untuk pendaftaran |
| Driver utama | QA-01 pendaftaran serentak (ADR-004: antrean RabbitMQ), QA-03 keandalan tiket (ADR-005: transaksi ACID MySQL), QA-02 akses katalog (ADR-005: Redis Cache) |
| Pola desain | Repository, State, Observer |
| Cloud | IaaS public cloud, 5 VM, perkiraan ± Rp848.000/bulan |
| Evaluasi | ATAM sederhana (subbab 5.1), matriks pelacakan driver (5.3) |

## Peta folder

| Lokasi | Isi |
|---|---|
| `final/FinalProject_III_08_Rusunawa.pdf` | Laporan final |
| `final/laporan/` | Naskah BAB I–VI, daftar pustaka, dan Lampiran A–D (satu file per bagian) |
| `final/diagram/` | File sumber (.drawio) dan gambar PNG semua diagram final (01–15) |
| `final/bukti-evaluasi/` | Catatan sesi ATAM (`T23-atam.md`) |
| `final/kamus-nama.md` | **Nama resmi** aktor, komponen, kelas, status, paket, dan node yang dipakai di semua diagram |
| `/adr/` | ADR-001–003 (Tugas Kelompok 1) dan ADR-004–005 (final project) |
| `/bukti-data/` | Ringkasan wawancara dan data simulasi konfirmasi lapangan |

## Pembagian tugas (Lampiran C)

Status: **Selesai** = target keluaran tercapai dan ada bukti; **Tunda** = belum tuntas, masih dapat dilanjutkan; **Gagal** = tidak dapat diselesaikan.

| ID | Item / topik | PIC | Status | Bukti / keluaran | Alasan / tindak lanjut |
|---|---|---|---|---|---|
| T01 | Konfirmasi data lapangan (jumlah lantai, kamar, pendaftar) | A3 | Tunda | `bukti-data/data-simulasi-konfirmasi-lapangan.md`, commit 72ad5b7 | Data masih berlabel simulasi, belum dikonfirmasi ke pengelola. Angka terkait dipakai sebagai asumsi (risiko R4). Tindak lanjut: konfirmasi ke pengelola Rusunawa sebelum implementasi. |
| T02 | Latar belakang, tujuan desain, ruang lingkup, stakeholder | A3 | Selesai | BAB I, commit f7a4463 | – |
| T03 | Use case utama (UC-01–UC-09) | A3 | Selesai | Subbab 2.1, commit 6f6da5a | – |
| T04 | Kendala (CON) dan concern (CRN) | A3 | Selesai | Subbab 2.3–2.4, commit e49dcb7 | – |
| T05 | Daftar driver terpilih | A3 | Selesai | Subbab 2.5, commit 7c1d513 | – |
| T06 | Use case diagram | A3 | Selesai | Subbab 4.1.4, Gambar 4.3, commit d639986 & e08d69b | – |
| T07 | Activity diagram | A3 | Selesai | Subbab 4.1.9, Gambar 4.8, commit 9edba07 & ae4f871 | – |
| T08 | State machine diagram | A3 | Selesai | Subbab 4.1.10, Gambar 4.9, commit 3d36ecf & 35fc9d3 | – |
| T09 | Kesimpulan dan rekomendasi | A3 | Selesai | Subbab 6.1, commit 121e061 | Diselaraskan dengan hasil ATAM pada T26. |
| T10 | Skenario atribut kualitas dan utility tree | A2 | Selesai | Subbab 2.2, Gambar 2.1, commit 4e9080c & 4b7c4da | – |
| T11 | Peta iterasi ADD | A2 | Selesai | Subbab 3.1, commit bc8f12b | – |
| T12 | Catatan iterasi 1–4 (langkah 2–7) | A2 | Selesai | Subbab 3.2–3.5, commit 9560341 | – |
| T13 | Gaya dan pola arsitektur | A2 | Selesai | Subbab 4.2, 4.2.1, Gambar 4.11, commit 9091f0f & ef7d630 | – |
| T14 | Tiga pola desain dan diagram kelasnya | A2 | Selesai | Subbab 4.2.2, Gambar 4.12–4.14, commit cd60f71 & 76c35de | – |
| T15 | Class diagram | A2 | Selesai | Subbab 4.1.5, Gambar 4.4, commit 488e801 & 62e1ec5 | – |
| T16 | Sequence diagram | A2 | Selesai | Subbab 4.1.8, Gambar 4.7, commit 109bdbf & c315693 | – |
| T17 | Daftar pustaka dan sumber harga cloud | A2 | Selesai | Daftar Pustaka, commit be463ed & cfbb607 | – |
| T18 | Diagram konteks, blueprint, pemetaan 4+1 views | A1 | Selesai | Subbab 4.1.1–4.1.3, Gambar 4.1–4.2, commit 27ba5aa & 9727684 | – |
| T19 | Component diagram | A1 | Selesai | Subbab 4.1.6, Gambar 4.5, commit 2f554ae & 563d365 | – |
| T20 | Package diagram | A1 | Selesai | Subbab 4.1.7, Gambar 4.6, commit 877458a & f67d6ed | – |
| T21 | Deployment diagram | A1 | Selesai | Subbab 4.1.11, Gambar 4.10, commit 2f554ae & e0a37df | – |
| T22 | Rancangan komponen dan cloud | A1 | Selesai | Subbab 4.3, commit db727c8 & d093746 | – |
| T23 | Evaluasi ATAM | A1 | Selesai | Subbab 5.1, `final/bukti-evaluasi/T23-atam.md`, commit 8c1aba7 & 595e58b | – |
| T24 | ADR final | A1 | Selesai | Subbab 5.2, Lampiran A, `adr/ADR-004`, `adr/ADR-005`, commit af7073c & 89cb859 | – |
| T25 | Matriks pelacakan driver | A1 | Selesai | Subbab 5.3, commit e7bd36c | – |
| T26 | Struktur repo, penggabungan laporan, PDF final | A1 | Selesai | Struktur `final/` (commit aa596f5); laporan gabungan, kamus nama, PDF (commit c8917d8, 25a0236, 6eeff2f) | – |
| T27 | README final dan rekap Lampiran C | A1 | Selesai | `final/README.md`, `final/laporan/lampiran-C.md` (commit berlabel [T27]) | – |

**Rekap status:** Selesai 26 · Tunda 1 · Gagal 0 · Total 27 · Diperbarui: 22-12-2026 · Verifikator: Nurul Qamri Ramadhina (A1)

## Aturan kerja

1. Commit dari **akun GitHub masing-masing**. Riwayat commit menjadi bukti kontribusi.
2. Pesan commit diawali ID tugas, contoh: `[T19] Menambahkan component diagram`.
3. Selalu `git pull` (atau refresh halaman) sebelum mulai bekerja.
4. Semua diagram memakai nama dari `kamus-nama.md`. Kalau perlu nama baru, tambahkan dulu ke kamus.
5. Pakai ID yang konsisten: `UC-01`, `QA-01`, `CON-01`, `CRN-01`, `ADR-004`.
6. Bedakan **fakta**, **asumsi**, **target**, dan **hasil aktual**. Jangan mengarang temuan.
7. Simpan setiap diagram dalam dua bentuk: file sumber (bisa diedit) dan PNG (untuk laporan).

## Format laporan

A4 portrait · margin 2 cm · Calibri 11 pt, spasi 1,15 · tabel Calibri 10 pt · sitasi IEEE · BAB I–VI maksimal 30 halaman.
Nama file: `FinalProject_III_08_Rusunawa.pdf`
