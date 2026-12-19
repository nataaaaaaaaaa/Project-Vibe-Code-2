# UX-SPEC.md

## Konteks

- **Produk:** Mobile JKN (aplikasi peserta BPJS Kesehatan). Prototipe ini konsep untuk tugas kuliah, bukan aplikasi resmi.
- **Masalah utama:** pengguna tidak mendapat umpan balik sistem dan petunjuk pemulihan saat fitur gagal atau lambat.
- **Persona:** Rani, 35 tahun, peserta JKN-KIS yang mendaftar antrean berobat lewat ponsel.
- **Kasus error yang ditangani:** K1 layanan sibuk, K2 kartu digital tidak tampil, K3 persetujuan pendaftaran tidak tersimpan, ditambah timeout dan koneksi terputus.

## Tujuan desain

Saat proses gagal, pengguna tahu **apa yang terjadi, apakah datanya aman, berapa lama, dan apa yang harus dilakukan** tanpa bantuan. Target: minimal 80% pengguna memahami keempatnya.

## Prinsip (dari UX Skill)

1. **Rumus pesan error 4 bagian:** peristiwa, status data, perkiraan waktu, langkah berikutnya.
2. **Batas loading 15 detik**, dengan teks status yang berubah agar tidak terasa macet.
3. **Satu aksi utama** per layar.
4. **Teks minimal 16 px, tombol minimal 48 px.**
5. **Bahasa Indonesia sehari-hari**, tanpa kode atau istilah teknis.
6. **Jalan keluar selalu ada:** Coba Lagi, jalur datang langsung ke faskes, dan Bantuan.

## Daftar layar dan teks

| Layar | Tujuan | Teks kunci |
| --- | --- | --- |
| Beranda | Pintu masuk | Kartu peserta, menu Antrean Online, Kartu Digital, Pendaftaran Saya |
| Form | Mengisi data | Faskes, poli, tanggal |
| Konfirmasi | Memeriksa sebelum kirim | Ringkasan data |
| Loading | Menunjukkan proses | "Menunggu X dari 15 detik" |
| Hasil berhasil | Konfirmasi | "Pendaftaran berhasil", nomor antrean |
| Layanan sibuk | Pulih | "Layanan sedang ramai. Pendaftaran Anda belum tersimpan." |
| Koneksi terputus | Pulih | "Sinyal Anda terputus... Data yang sudah Anda isi masih aman di sini." |
| Persetujuan belum tersimpan | Pulih | "...Anda tidak perlu mengisi data dari awal." |
| Timeout | Memberi pilihan | "Proses lebih lama dari biasanya" |
| Kartu gagal | Pulih | Coba Lagi dan data cadangan untuk petugas |
| Pendaftaran Saya | Melacak status | Berhasil atau Belum selesai, tombol Lanjutkan |

## Hasil uji pengguna (5 responden, kuesioner mandiri, 19 Desember 2026)

- Pendaftaran, layanan sibuk, dan persetujuan tidak tersimpan: **5 dari 5** memahami kejadian, penyebab, status data, dan langkah berikutnya.
- Kalimat yang paling membantu menurut responden: "isian Anda masih aman" dan "Anda tidak perlu mengisi data dari awal", serta pemberitahuan bahwa layanan sedang sibuk.
- Kartu digital gagal: **3 dari 5** berhasil menunjukkan data ke petugas; 2 berhenti di layar gagal.
- **Perbaikan yang direkomendasikan:** jadikan "Tampilkan data untuk petugas" tombol utama di layar kartu gagal, bersama Coba Lagi.

## Keterbatasan

Responden hanya 5 orang berusia 21-34 tahun, mengisi mandiri, waktu tidak diukur, dan belum ada pengguna usia 50 tahun ke atas.
