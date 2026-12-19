# ACCEPTANCE-CRITERIA.md

Kriteria penerimaan prototipe **Mobile JKN Recovery** (pemulihan error pendaftaran antrean dan kartu digital).
Format: Given (kondisi awal), When (aksi), Then (hasil yang harus terjadi).

## Pendaftaran antrean

**AC-01 Pendaftaran berhasil**
- Given pengguna di beranda dan skenario `sukses`
- When memilih Antrean Online, mengisi faskes, poli, dan tanggal, lalu menyetujui dan mendaftar
- Then muncul layar "Pendaftaran berhasil" dengan nomor antrean, ringkasan faskes, poli, tanggal, dan tombol Selesai.

**AC-02 Konfirmasi sebelum kirim**
- Given form pendaftaran sudah diisi
- When menekan Daftar
- Then pengguna melihat ringkasan data dan harus menyetujui sebelum data dikirim.

**AC-03 Loading informatif**
- Given data sudah dikirim
- When sistem memproses
- Then layar menampilkan teks status dan batas tunggu "dari 15 detik", dan proses berakhir pada layar hasil paling lambat 15 detik.

**AC-04 Layanan sibuk**
- Given skenario `sibuk`
- When pendaftaran dikirim pada percobaan pertama
- Then muncul pesan bahwa layanan sedang ramai, pendaftaran belum tersimpan, perkiraan waktu, tombol Coba Lagi sebagai aksi utama, jalur daftar langsung di faskes, dan tombol Bantuan.

**AC-05 Koneksi terputus**
- Given skenario `offline`
- When pendaftaran dikirim
- Then pesan menyatakan koneksi terputus, data yang sudah diisi masih aman di layar, dan ada aksi Coba Lagi.

**AC-06 Persetujuan tidak tersimpan**
- Given skenario `simpan`
- When pendaftaran dikirim
- Then pesan menyatakan persetujuan belum tersimpan, pengguna tidak perlu mengisi data dari awal, dan ada aksi Coba Lagi.

**AC-07 Timeout**
- Given skenario `timeout`
- When proses melewati 15 detik
- Then pengguna ditawari menunggu sebentar lagi atau mencoba lagi, tidak dibiarkan pada layar loading tanpa akhir.

**AC-08 Pemulihan**
- Given layar gagal ditampilkan
- When pengguna menekan Coba Lagi (percobaan ke-2) atau memilih Tunggu
- Then pendaftaran berhasil dan data tidak perlu diisi ulang.

**AC-09 Daftar langsung di faskes**
- Given layar gagal
- When pengguna memilih jalur daftar langsung
- Then muncul ringkasan data pendaftaran dan dokumen yang perlu dibawa untuk ditunjukkan ke petugas.

## Kartu digital

**AC-10 Kartu tampil**
- Given skenario `sukses`
- When membuka Kartu Digital
- Then kartu peserta (data contoh) tampil.

**AC-11 Kartu gagal dan data cadangan**
- Given skenario `kartu`
- When kartu dimuat pada percobaan pertama
- Then muncul pesan gagal dengan Coba Lagi dan jalur "data untuk petugas"; Coba Lagi berhasil pada percobaan ke-2.

## Pendaftaran Saya

**AC-12 Riwayat dan lanjutkan**
- Given ada pendaftaran yang gagal
- When membuka Pendaftaran Saya
- Then setiap pendaftaran punya status (Berhasil atau Belum selesai), dan yang belum selesai punya tombol Lanjutkan yang memakai data yang sama.

## Aturan umum UX

**AC-13 Rumus pesan error (4 bagian)**: setiap pesan error memuat (1) apa yang terjadi, (2) status data, (3) perkiraan waktu, (4) langkah berikutnya.
**AC-14 Satu aksi utama** per layar.
**AC-15 Ukuran**: teks isi minimal 16 px; tombol minimal 48 px.
**AC-16 Disclaimer**: layar menyebut bahwa ini prototipe tugas kuliah, bukan aplikasi resmi BPJS Kesehatan.

## Status hasil uji (kuesioner 5 responden, 19 Desember 2026)

| Kriteria | Hasil | Target | Status |
| --- | --- | --- | --- |
| AC-01 daftar berhasil | 5/5 | 80% | Terpenuhi |
| AC-04 layanan sibuk dipahami | 5/5 | 80% | Terpenuhi |
| AC-06 persetujuan tidak tersimpan dipahami | 5/5 | 80% | Terpenuhi |
| AC-11 kartu gagal berujung data tertunjukkan ke petugas | 3/5 | 80% | **Belum terpenuhi** |

Catatan: hasil dinilai dari jawaban tertulis, waktu tidak diukur, dan responden berusia 21-34 tahun.
