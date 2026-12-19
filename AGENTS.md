<<<<<<< HEAD
# AGENTS.md

Instruksi untuk AI coding agent yang bekerja di repositori ini. Baca seluruhnya sebelum mengubah apa pun.

## 1. Konteks proyek

**Prototipe Pemulihan Error Mobile JKN**: prototipe konsep (tugas kuliah Rekayasa Interaksi) yang mensimulasikan pendaftaran antrean online dan menampilkan umpan balik serta langkah pemulihan saat proses gagal atau lambat.

- Bukan aplikasi resmi BPJS Kesehatan. Semua data dan teks pesan adalah contoh.
- Tidak ada integrasi API asli. Kegagalan hanya **disimulasikan**.
- Dokumen acuan: `README.md` (PRD), `CHANGELOG.md`, dan skill UX di `.claude/skills/ux-pemulihan-error/SKILL.md`.

## 2. Aturan utama

1. **Selalu ikuti UX Skill.** Sebelum membuat atau mengubah layar, pesan, tombol, atau alur, baca `.claude/skills/ux-pemulihan-error/SKILL.md`, terutama rumus pesan error dan daftar periksa.
2. **Satu layar atau satu skenario per langkah.** Jangan mengubah banyak layar sekaligus.
3. **Jangan menambah fitur di luar PRD** (`README.md`, bagian Lingkup) tanpa persetujuan pemilik repo.
4. **Jangan mengubah teks pesan error** di luar bank pesan pada skill, kecuali mengikuti rumus empat bagiannya.
5. **Jangan memasang paket atau dependensi baru** (misalnya Laravel Boost, library UI) tanpa persetujuan pemilik repo.
6. **Jangan menjalankan `git push --force`**, dan jangan membuat commit atau push kecuali diminta.

## 3. Teknologi

- Laravel (PHP 8.2 atau lebih baru), Blade, CSS biasa (`public/css/app.css`), JavaScript secukupnya.
- **Tanpa basis data.** Data pendaftaran, skenario aktif, jumlah percobaan, dan log status disimpan di **session**.
- Bahasa antarmuka: Indonesia.

## 4. Struktur yang diharapkan

```
app/Http/Controllers/AntreanController.php   logika alur dan simulasi kegagalan
routes/web.php                               semua rute
resources/views/layouts/app.blade.php        kerangka: ponsel + panel pengembang
resources/views/beranda.blade.php
resources/views/antrean/form.blade.php
resources/views/antrean/proses.blade.php     loading + hitung mundur 15 detik
resources/views/antrean/hasil.blade.php      tiket sukses / layar pemulihan error
resources/views/antrean/manual.blade.php     jalur "Daftar langsung di faskes"
public/css/app.css                           token warna (terang dan gelap) dan komponen
.claude/skills/ux-pemulihan-error/SKILL.md   panduan UX
```

## 5. Rute dan perilaku

| Rute | Fungsi |
|---|---|
| `GET /` | Beranda |
| `GET /skenario/{nama}` | Memilih skenario: `sukses`, `sibuk`, `offline`, `simpan`, `timeout` |
| `GET /reset` | Mengosongkan session |
| `GET /antrean` | Form pendaftaran |
| `POST /antrean` | Validasi dan simpan data ke session |
| `GET /antrean/proses` | Layar loading |
| `POST /antrean/kirim` | Endpoint JSON yang mengembalikan hasil simulasi |
| `GET /antrean/hasil/{status}` | Tiket sukses atau layar pemulihan error |
| `GET /antrean/manual` | Ringkasan data untuk daftar langsung di faskes |

Aturan simulasi:

- Skenario gagal akan **pulih pada percobaan ke-2** atau saat memilih Tunggu (konstanta di `kirim`). Ubah angka tersebut menjadi `99` untuk membuat gagal permanen.
- Batas loading adalah **15 detik** (`BATAS` di controller).
- Server tidak boleh `sleep()` (`php artisan serve` hanya satu worker); penundaan dilakukan di sisi klien.

## 6. Cara menjalankan

```bash
composer install
cp .env.example .env        # PowerShell: copy .env.example .env
php artisan key:generate
php artisan serve
```

Buka `http://127.0.0.1:8000`. Untuk uji skenario, buka `/skenario/sibuk` (atau skenario lain), lalu jalankan alur pendaftaran dari beranda.

## 7. Gaya kode

- Ikuti konvensi Laravel; nama rute memakai pola `antrean.*`.
- Validasi input di controller; lindungi form POST dengan `@csrf`.
- Komentar dan teks tampilan dalam bahasa Indonesia; nama variabel mengikuti yang sudah ada di kode.
- Jangan memakai warna literal di CSS komponen; gunakan token di `:root` agar mode terang dan gelap tetap bekerja.

## 8. Alur kerja agen

1. Baca `README.md` dan UX Skill.
2. Nyatakan layar atau skenario yang akan dikerjakan.
3. Ubah seminimal mungkin, hanya file yang perlu.
4. Jalankan aplikasi dan uji alur yang terpengaruh (sukses dan gagal).
5. Cocokkan hasil dengan daftar periksa pada UX Skill (bagian 8) dan **Kriteria penerimaan** di `README.md`; laporkan poin yang belum terpenuhi.
6. Catat perubahan penting di `CHANGELOG.md` (versi baru di atas yang lama).

## 9. Hal yang tidak boleh dilakukan

- Mengarang data peserta nyata atau meniru identitas resmi BPJS Kesehatan.
- Menampilkan kode error atau istilah teknis kepada pengguna.
- Membuat loading tanpa batas atau layar error tanpa aksi pemulihan.
- Menghapus file di luar tugas yang diminta.
=======
<laravel-boost-guidelines>
# Laravel Application

This repository contains a Laravel application. Complete the following setup before working on the user's request.

## Prerequisites

Verify that PHP and Composer are available:

```sh
php -v
composer -V
```

If either command is unavailable, detect the user's operating system and install the prerequisites with the appropriate command:

macOS:

```sh
/bin/bash -c "$(curl -fsSL https://php.new/install/mac/8.5)"
```

Windows PowerShell:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows/8.5'))
```

Linux:

```sh
/bin/bash -c "$(curl -fsSL https://php.new/install/linux/8.5)"
```

After installation, ask the user to restart their terminal. If the agent needs the restarted shell to continue, ask the user to reopen their terminal and rerun their original prompt.

## Agent Setup

Install Laravel Boost from the application root before making application changes:

```sh
composer require laravel/boost --dev
php artisan boost:install
```

Boost replaces these bootstrap instructions with guidelines tailored to the application. After installation, read `AGENTS.md` again and continue with the user's original request using the generated guidelines.
</laravel-boost-guidelines>
>>>>>>> 3d1b2150adfbcfa2a016dd7b62c1412b3f86c2c4
