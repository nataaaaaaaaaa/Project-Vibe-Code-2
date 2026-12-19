# DESIGN-SYSTEM.md

Sistem desain prototipe Mobile JKN Recovery. Nilai sebenarnya ada di `public/css/app.css`; dokumen ini menjelaskan perannya.

## Prinsip visual

- Tampilan **mode gelap hijau** dengan satu warna aksen hijau-teal agar fokus ke aksi utama.
- Konten berada di dalam bingkai ponsel; panel developer hanya tampil di mode `/dev`.
- Kontras tinggi dan ruang napas yang lega agar mudah dibaca peserta awam dan lansia.

## Token warna (peran)

| Peran | Fungsi |
| --- | --- |
| Latar halaman | Hijau gelap |
| Latar kartu | Hijau gelap sedikit lebih terang |
| Aksen / aksi utama | Hijau-teal (header, tombol utama, nomor antrean, ikon sukses) |
| Teks utama | Putih kehijauan |
| Teks sekunder | Abu terang |
| Peringatan / error | Warna hangat untuk status gagal |
| Garis tepi | Hijau gelap tipis |

> Catatan: nilai hex persisnya mengikuti variabel CSS di `app.css`.

## Tipografi

- Teks isi minimal **16 px**; judul layar tebal (bold).
- Nomor antrean memakai ukuran sangat besar dan tebal.
- Teks disclaimer lebih kecil, di bawah bingkai ponsel.

## Komponen

| Komponen | Aturan |
| --- | --- |
| Header layar | Pita aksen dengan judul fitur ("Antrean Online") |
| Kartu | Sudut membulat, padding lega, berisi informasi satu topik |
| Tombol utama | Penuh warna aksen, tinggi minimal **48 px**, lebar penuh; hanya satu per layar |
| Tombol sekunder | Garis tepi atau latar netral, tinggi minimal 48 px |
| Tabel ringkasan | Dua kolom: label (redup) dan nilai (tebal) |
| Pil status | "Berhasil" dan "Belum selesai" pada Pendaftaran Saya; pil "Isian Anda masih aman di layar ini" pada layar error |
| Ikon status | Lingkaran dengan centang untuk sukses; ikon peringatan untuk gagal |
| Menu beranda | Ubin dengan ikon dan label; ubin tidak aktif (Info Iuran) tampak redup |
| Disclaimer | "Prototipe konsep untuk tugas kuliah, bukan aplikasi resmi BPJS Kesehatan." |

## Pola layar error

1. Ikon dan judul singkat (apa yang terjadi)
2. Alasan dan status data
3. Perkiraan waktu
4. Tombol utama (Coba Lagi)
5. Jalur alternatif (faskes) dan Bantuan

## Responsif

Pada layar sempit (maks. 480 px) bingkai ponsel mengikuti lebar layar dan panel developer disembunyikan.
