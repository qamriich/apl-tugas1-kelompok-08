# Final Project – Arsitektur Perangkat Lunak (ADD 3.0)

**Sistem Informasi Layanan Rusunawa Terpadu**
Kelompok III-08 · Teknik Informatika · Universitas Muslim Indonesia · 2026

Final project ini melanjutkan Tugas Kelompok 1 (`/laporan`) dan UTS (`/uts`), lalu merancang ulang arsitektur dengan metode **Attribute-Driven Design (ADD) 3.0**.

## Anggota

| Kode | Nama | Stambuk | Akun GitHub |
|---|---|---|---|
| A1 | Nurul Qamri Ramadhina (koordinator) | 13020240028 | @qamriich |
| A2 | Selma Lia Putri | 13020240274 | @helmaliaputri200506-prog |
| A3 | Nur Syifa Ainina | 13020240059 | @aininanursyifa |

## Peta folder

| Lokasi | Isi |
|---|---|
| `final/laporan/` | Naskah BAB I–VI, satu file per bab |
| `final/diagram/` | File sumber (.drawio / .puml) dan gambar PNG semua diagram final |
| `final/bukti-evaluasi/` | Bukti ATAM, perhitungan skor, sketsa iterasi ADD |
| `final/kamus-nama.md` | **Nama resmi** aktor, komponen, kelas, status, dan node. Wajib dipakai di semua diagram. |
| `/adr/` | ADR (ADR-004 dst. untuk final project) |
| `/bukti-data/` | Bukti wawancara dan data lapangan |

## Pembagian tugas (Lampiran C)

Status hanya boleh: **Selesai**, **Tunda**, atau **Gagal**. Perbarui kolom status dan bukti setiap kali pekerjaan berubah.

| ID | Item / keluaran | PIC | Bagian laporan | Status | Bukti |
|---|---|---|---|---|---|
| T01 | Konfirmasi data lapangan (jumlah lantai, kamar, pendaftar) | A3 | Lampiran B | Tunda | | 
| T02 | Latar belakang, tujuan desain, ruang lingkup, stakeholder | A3 | BAB I | Tunda | | 
| T03 | Use case utama (UC) | A3 | 2.1 | Tunda | | 
| T04 | Kendala (CON) dan concern (CRN) | A3 | 2.3–2.4 | Tunda | | 
| T05 | Daftar driver terpilih | A3 | 2.5 | Tunda | | 
| T06 | Use case diagram | A3 | 4.1.4 | Tunda | | 
| T07 | Activity diagram | A3 | 4.1.9 | Tunda | | 
| T08 | State machine diagram | A3 | 4.1.10 | Tunda | | 
| T09 | Kesimpulan dan rekomendasi | A3 | BAB VI | Tunda | | 
| T10 | ... | A2 | 2.2 | Selesai | Subbab 2.2, commit 4e9080c & 4b7c4da |
| T11 | ... | A2 | 3.1 | Selesai | Subbab 3.1, commit bc8f12b |
| T12 | ... | A2 | 3.2 | Selesai | Subbab 3.2, commit 9560341 |
| T13 | ... | A2 | 4.2 | Selesai | Subbab 4.2, commit 9091f0f & ef7d630 |
| T14 | ... | A2 | 4.2 | Selesai | Subbab 4.2.2, commit cd60f71 & 76c35de |
| T15 | ... | A2 | 4.1.5 | Selesai | Subbab 4.1.5, commit 488e801 & 62e1ec5 |
| T16 | ... | A2 | 4.1.8 | Selesai | Subbab 4.1.8, commit 109bdbf  |
| T17 | ... | A2 | Referensi | Selesai | final/laporan/daftar-pustaka.md, commit  | 
| T18 | Diagram konteks, blueprint, pemetaan 4+1 views | A1 | 4.1.1–4.1.3 | Selesai |Gambar 4.1, 4.2, subbab 4.1.1–4.1.3, commit 27ba5aa & 9727684 |
| T19 | Component diagram | A1 | 4.1.6 | Selesai | Subbab 4.1.6, commit 2f554ae & 563d365 | 
| T20 | Package diagram | A1 | 4.1.7 | Tunda | | 
| T21 | Deployment diagram | A1 | 4.1.11 | Selesai | Subbab 4.1.11, commit 2f554ae & e0a37df | 
| T22 | Rancangan komponen dan cloud | A1 | 4.3 | Selesai | Subbab 4.3, commit db727c8 & d093746 | 
| T23 | Evaluasi ATAM | A1 | 5.1 | Tunda | | 
| T24 | ADR final (laporan + `/adr`) | A1 | 5.2, Lampiran A | Selesai | adr/ADR-004, adr/ADR-005, subbab 5.2, commit af7073c & 89cb859 | 
| T25 | Matriks pelacakan driver | A1 | 5.3 | Tunda | | 
| T26 | Struktur repo, penggabungan laporan, PDF final | A1 | Repo + PDF | Tunda | Struktur repo selesai (commit aa596f5); PDF menunggu semua bab | 
| T27 | Rekap Lampiran C | A1 | Lampiran C | Tunda | | 

**Rekap status:** Selesai 0 · Tunda 27 · Gagal 0 · Total 27 · Diperbarui: 20-12-2026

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
