---
name: ux-pemulihan-error-mobile-jkn
description: Panduan UX untuk merancang umpan balik sistem dan pemulihan error pada prototipe Mobile JKN. Gunakan saat membuat atau mengubah layar, pesan, tombol, atau alur yang menampilkan proses loading, hasil, atau kegagalan.
---

# UX Skill: Umpan Balik dan Pemulihan Error (Mobile JKN)

Skill ini dipakai AI atau pengembang setiap kali membuat atau mengubah layar pada prototipe. Tujuannya satu: **pengguna selalu tahu apa yang terjadi dan apa yang harus dilakukan berikutnya, tanpa menebak.**

## 1. Dasar riset

Aturan di bawah berasal dari temuan kuesioner terbuka (3 responden, usia 32–39 tahun) dan User Journey pada Worksheet 1–7:

- Layar berputar tanpa batas, kosong, atau kembali ke dialog yang sama tanpa pesan.
- Pesan error hanya "terjadi kesalahan, silakan coba beberapa saat lagi".
- Pengguna ragu apakah data atau persetujuan sudah tersimpan.
- Akhirnya pengguna beralih ke jalur manual.

Persona: **Rani, 35 tahun**, menengah dalam teknologi, tidak bisa mendiagnosis masalah teknis.

**Design Challenge:** bagaimana memberi umpan balik yang jelas dan langkah pemulihan yang mudah dipahami saat fitur gagal atau lambat.

## 2. Prinsip inti

| No | Prinsip | Artinya di prototipe |
|---|---|---|
| P1 | Status selalu terlihat | Setiap proses punya indikator dan teks status |
| P2 | Proses ada batasnya | Loading tidak boleh tanpa akhir; batas 15 detik |
| P3 | Error dijelaskan, bukan disembunyikan | Sebutkan apa yang terjadi, dalam bahasa awam |
| P4 | Selalu ada jalan keluar | Minimal satu aksi pemulihan di setiap layar error |
| P5 | Data pengguna tidak hilang | Coba Lagi tidak mengosongkan isian |
| P6 | Satu aksi utama per layar | Satu tombol utama yang menonjol |
| P7 | Jangan salahkan pengguna | Kalimat netral dan menenangkan |

## 3. Rumus pesan error

Setiap pesan error memuat empat bagian, dalam urutan ini:

1. **Apa yang terjadi** (judul singkat, maksimal 6 kata).
2. **Status data** (tersimpan atau belum, dan apakah isian aman).
3. **Perkiraan waktu atau kondisi** (kapan atau bagaimana bisa dicoba lagi).
4. **Langkah berikutnya** (tombol aksi yang jelas).

Contoh: "Layanan sedang ramai. Pendaftaran Anda belum tersimpan. Coba lagi sekitar 5 menit lagi, atau daftar langsung di faskes."

### Bank pesan (acuan teks)

| Skenario | Judul | Isi | Aksi |
|---|---|---|---|
| Layanan sibuk | Layanan sedang ramai | Pendaftaran belum tersimpan. Coba lagi sekitar 5 menit lagi. | Coba Lagi, Daftar di Faskes, Bantuan |
| Tidak ada koneksi | Sinyal Anda terputus | Data yang sudah diisi masih aman. Periksa sinyal, lalu coba lagi. | Coba Lagi, Bantuan |
| Gagal simpan persetujuan | Persetujuan belum tersimpan | Pendaftaran belum selesai. Anda tidak perlu mengisi dari awal. | Coba Lagi, Bantuan |
| Loading lebih dari 15 detik | Proses lebih lama dari biasanya | Anda bisa menunggu, mencoba lagi, atau daftar langsung di faskes. | Tunggu, Coba Lagi, Daftar di Faskes |

## 4. Aturan loading dan status

- Tampilkan teks status yang spesifik, misalnya "Menyimpan pendaftaran…", bukan hanya "Mohon tunggu".
- Tampilkan indikator (spinner atau meter) sejak proses dimulai.
- Setelah **15 detik** tanpa hasil, pindah ke layar pemulihan. Jangan terus berputar.
- Saat tombol ditekan, beri respons langsung (status berubah atau tombol nonaktif) agar tidak terkesan macet.
- Bedakan tiga hasil dengan jelas: **berhasil**, **gagal**, dan **lebih lama dari biasa**.

## 5. Aturan tombol dan alur pemulihan

- Urutan tombol di layar error: aksi utama (Coba Lagi), aksi kedua (Tunggu atau jalur alternatif), lalu Bantuan.
- **Coba Lagi** mengulang proses dengan data yang sama, tanpa mengisi ulang.
- **Jalur alternatif** (Daftar langsung di faskes) menampilkan ringkasan data yang bisa ditunjukkan ke petugas.
- Dilarang: dialog yang kembali ke dialog yang sama tanpa penjelasan, tombol OK yang tidak melakukan apa-apa, dan layar kosong.

## 6. Bahasa

- Bahasa Indonesia sehari-hari, kalimat pendek (maksimal sekitar 20 kata).
- Tanpa kode error atau istilah teknis (hindari "timeout", "server", "500").
- Gunakan "Anda" secara konsisten.
- Awali dengan kejadian, bukan permintaan maaf berlebihan.

| Hindari | Gunakan |
|---|---|
| Terjadi kesalahan, coba beberapa saat lagi | Layanan sedang ramai. Pendaftaran belum tersimpan. Coba lagi sekitar 5 menit lagi. |
| Error 504 timeout | Proses lebih lama dari biasanya |
| Anda salah mengisi data | Mohon periksa kembali isian ini |

## 7. Tampilan dan aksesibilitas

- Teks isi minimal **16 px**; judul lebih besar dan tebal.
- Area sentuh tombol minimal **48 px** tinggi, lebar penuh untuk aksi utama.
- Kontras warna memenuhi WCAG AA; status tidak hanya dibedakan lewat warna (tambahkan ikon dan teks).
- Gaya: hijau dan putih bersih, satu aksi utama per layar.
- Layar HP lebar 360–430 px; mendukung mode terang dan gelap.

## 8. Daftar periksa sebelum selesai

- [ ] Setiap proses punya indikator dan teks status.
- [ ] Tidak ada loading tanpa batas; 15 detik berpindah ke layar pemulihan.
- [ ] Setiap pesan error memuat empat bagian (kejadian, status data, perkiraan, langkah).
- [ ] Ada minimal satu aksi pemulihan yang berfungsi di setiap layar error.
- [ ] Coba Lagi tidak menghapus isian.
- [ ] Teks bebas istilah teknis dan tidak menyalahkan pengguna.
- [ ] Teks 16 px ke atas, tombol 48 px ke atas, kontras cukup.
- [ ] Hanya ada satu aksi utama per layar.

## 9. Cara AI memakai skill ini

1. Baca bagian 2 dan 3 sebelum membuat atau mengubah layar.
2. Kerjakan satu layar atau satu skenario per langkah.
3. Ambil teks dari bank pesan (bagian 3); jika perlu pesan baru, ikuti rumus empat bagian.
4. Setelah selesai, jalankan daftar periksa (bagian 8) dan sebutkan poin yang belum terpenuhi.
5. Jika ada konflik dengan permintaan pengguna, ikuti permintaan pengguna lalu catat ketidaksesuaiannya.

## 10. Batasan

- Prototipe konsep untuk tugas kuliah, bukan aplikasi resmi BPJS Kesehatan; teks pesan adalah rancangan, bukan teks resmi.
- Riset awal hanya dari 3 responden dewasa dan belum mewakili lansia.