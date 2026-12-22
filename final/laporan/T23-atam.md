# Catatan Evaluasi ATAM (T23)

- **Tanggal:** 22-12-2026
- **Peserta:** Tim Kelompok III-08 (Nurul Qamri Ramadhina, Selma Lia Putri, Nur Syifa Ainina) sebagai evaluator dan perancang
- **Bentuk:** ATAM sederhana (tanpa sesi *brainstorming* skenario bersama stakeholder eksternal)
- **Artefak yang dinilai:** utility tree (2.2.1), iterasi ADD (BAB III), diagram BAB IV, ADR-004, ADR-005

## 1. Langkah ATAM yang dijalankan

| Langkah ATAM | Dilakukan? | Keterangan |
|---|---|---|
| 1. Menjelaskan metode | Ya | Kepada anggota tim |
| 2. Menyajikan *business drivers* | Ya | BAB I (masalah utama, tujuan desain) |
| 3. Menyajikan arsitektur | Ya | BAB IV (blueprint, component, deployment) |
| 4. Mengidentifikasi pendekatan arsitektur | Ya | Modular monolith, Layered, Event-Driven, cache-aside, transaksi ACID |
| 5. Menyusun utility tree | Ya | Subbab 2.2.1 |
| 6. Menganalisis pendekatan | Ya | Subbab 5.1 |
| 7. *Brainstorming* dan prioritas skenario dengan stakeholder | **Tidak** | Keterbatasan: skenario diambil dari utility tree hasil wawancara |
| 8. Analisis ulang | Sebagian | Digabung dengan langkah 6 |
| 9. Menyajikan hasil | Ya | Subbab 5.1 dan BAB VI |

## 2. Perbandingan alternatif gaya arsitektur (dari evaluasi UTS)

Skor = bobot × nilai (skala 1–5). Nilai berdasarkan penalaran desain tim, bukan pengukuran.

| Kriteria | Bobot | Monolithic biasa | Modular monolith + Event-Driven (terpilih) |
|---|---|---|---|
| Pendaftaran serentak (QA-01) | 40% | 2 × 0,4 = 0,8 | 4 × 0,4 = 1,6 |
| Akses katalog (QA-02) | 30% | 4 × 0,3 = 1,2 | 3 × 0,3 = 0,9 |
| Keandalan pengaduan (QA-03) | 30% | 3 × 0,3 = 0,9 | 4 × 0,3 = 1,2 |
| **Total** | 100% | **2,9** | **3,7** |

Catatan: nilai katalog untuk rancangan terpilih tetap 3 karena kompleksitas pembaruan cache (trade-off T2).

## 3. Temuan yang memicu perubahan rancangan

| Temuan | Perubahan |
|---|---|
| R3: cadangan harian tidak menjamin 0% laporan hilang | Menambah pencadangan log transaksi (*binary log*) MySQL sebagai mitigasi; dicatat di 5.1 dan BAB VI |

## 4. Rencana uji untuk membuktikan target (belum dilakukan)

| Skenario | Uji | Alat (usulan) | Kriteria lulus |
|---|---|---|---|
| QA-01 | 500 permintaan pendaftaran serentak ke prototipe | k6 atau Apache JMeter | p95 waktu respons < 2 detik, tingkat galat 0%, 0 pemesanan ganda |
| QA-02 | Waktu muat katalog saat uji QA-01 berlangsung | Alat pengembang browser, k6 | Waktu muat < 1,5 detik; ≤ 3 klik dari halaman utama |
| QA-03 | Mematikan proses basis data di tengah penyimpanan tiket | Skrip uji | Tidak ada tiket setengah tersimpan; tiket yang sudah dikonfirmasi tetap ada |
