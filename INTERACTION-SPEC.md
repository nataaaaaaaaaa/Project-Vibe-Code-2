# INTERACTION-SPEC.md

Spesifikasi interaksi prototipe Mobile JKN Recovery (Laravel, state di session, tanpa database).

## Alur pendaftaran antrean (state)

```
idle (form) -> konfirmasi -> loading -> sukses
                                  \-> error: sibuk | offline | simpan | timeout
error --Coba Lagi--> loading (percobaan ke-2) -> sukses
error --Tunggu (timeout)--> loading -> sukses
error --Daftar langsung di faskes--> manual (ringkasan untuk petugas)
```

| State | Layar | Aksi pengguna |
| --- | --- | --- |
| idle | Form: faskes, poli, tanggal | Daftar |
| konfirmasi | Ringkasan data + persetujuan | Setuju dan kirim / kembali |
| loading | Teks status, hitung "X dari 15 detik" | Menunggu (batas 15 detik) |
| sukses | Nomor antrean + ringkasan | Selesai |
| error | Judul, alasan, status data, perkiraan waktu | Coba Lagi (utama), jalur faskes, Bantuan |
| manual | Ringkasan data + dokumen yang dibawa | Kembali |

## Waktu dan aturan

- Batas loading: **15 detik**. Lewat batas, layar berpindah ke hasil timeout.
- Jeda sebelum hasil ditampilkan: sibuk 3 detik, offline 2 detik, simpan 3 detik, timeout 15 detik, sukses 3 detik.
- Kegagalan **pulih pada percobaan ke-2** (Coba Lagi) atau saat memilih Tunggu. Hitungan percobaan tidak di-nol-kan saat melanjutkan dari riwayat.
- Data form tetap tersimpan di session selama error; pengguna tidak mengisi ulang.

## Alur Kartu Digital

```
muat -> sukses (kartu tampil)
muat -> gagal --Coba Lagi--> muat (percobaan ke-2) -> sukses
gagal --Tunjukkan ke petugas--> halaman data cadangan
```
Skenario `kartu`: percobaan pertama gagal (jeda 4 detik), percobaan ke-2 berhasil (jeda 2 detik).

## Pendaftaran Saya

Setiap pendaftaran disimpan di session dengan status `sukses` atau `gagal`. Yang gagal menampilkan tombol **Lanjutkan** yang memulihkan data dan membuka layar loading.

## Rute

| Rute | Fungsi |
| --- | --- |
| `GET /` | Beranda |
| `GET /skenario/{nama}` | Mengatur skenario (sukses, sibuk, offline, simpan, timeout, kartu), lalu masuk ke layar awal tugas |
| `GET /reset` | Menghapus session |
| `GET /dev`, `/dev/keluar` | Menampilkan atau menyembunyikan panel developer (cookie) |
| `GET/POST /antrean` | Form dan simpan data |
| `GET /antrean/konfirmasi` | Konfirmasi |
| `GET /antrean/proses`, `POST /antrean/kirim` | Loading dan pengiriman (JSON) |
| `GET /antrean/hasil/{status}` | Layar hasil |
| `GET /antrean/manual` | Daftar langsung di faskes |
| `GET /kartu`, `POST /kartu/muat`, `GET /kartu/hasil/{status}`, `GET /kartu/cadangan` | Kartu Digital |
| `GET /riwayat`, `GET /riwayat/lanjut/{id}` | Pendaftaran Saya |

## Perilaku tombol

- Satu **aksi utama** per layar (warna penuh); aksi lain berupa tombol sekunder.
- Coba Lagi selalu menjadi aksi utama pada layar error.
- Tombol Bantuan selalu tersedia pada layar error.
