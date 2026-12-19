# Perbandingan: PRD Only vs PRD + UX Skill

| Aspek | PRD Only (repo 1) | PRD + UX Skill (repo 2) |
| --- | --- | --- |
| Dokumen yang memandu AI | README (PRD) | README (PRD) + AGENTS.md + SKILL.md + ACCEPTANCE-CRITERIA + DESIGN-SYSTEM + INTERACTION-SPEC + UX-SPEC |
| Aturan pesan error | Hanya tertulis di PRD secara umum | Rumus 4 bagian (peristiwa, status data, waktu, langkah berikutnya) wajib diterapkan |
| Aturan loading | Tidak ditentukan rinci | Batas 15 detik dengan teks status dan hitungan waktu |
| Aksi pada layar | Bebas | Satu aksi utama per layar; Coba Lagi sebagai aksi utama saat error |
| Ukuran tampilan | Bebas | Teks minimal 16 px, tombol minimal 48 px |
| Cakupan fitur | Pendaftaran antrean dengan skenario gagal | Ditambah Konfirmasi, Kartu Digital, dan Pendaftaran Saya (riwayat dan Lanjutkan) |
| Konsistensi visual | Ditentukan saat membuat | Mengikuti DESIGN-SYSTEM.md (token, komponen, pola layar error) |
| Kriteria selesai | Tidak ada | ACCEPTANCE-CRITERIA.md dengan target terukur (80%) |
| Perilaku yang bisa diuji | Sebagian | Dijabarkan di INTERACTION-SPEC.md (state, waktu, rute) |
| Bukti hasil | - | Uji kuesioner 5 responden (lihat UX-SPEC.md) |

## Apa yang berubah karena UX Skill

- Pesan error menjadi lengkap dan konsisten ("belum tersimpan", "isian masih aman", perkiraan waktu, langkah berikutnya).
- Layar loading tidak lagi berhenti tanpa kabar karena ada batas 15 detik dan jalur timeout.
- Pengguna selalu punya jalan keluar: Coba Lagi, daftar langsung di faskes, dan Bantuan.
- Kartu Digital dan Pendaftaran Saya ditambahkan untuk menutup kasus error nyata dari riset (kartu tidak tampil dan status pendaftaran tidak jelas).

## Bukti dari pengujian

Pengujian pengguna dijalankan pada versi **PRD + UX Skill** (5 responden, 19 Desember 2026):

- Layanan sibuk dan persetujuan tidak tersimpan dipahami 5 dari 5 responden (target 80%).
- Kartu digital gagal: 3 dari 5 berhasil menunjukkan data ke petugas, belum memenuhi target.

## Batasan perbandingan

Versi PRD Only tidak diuji dengan responden, jadi tidak ada angka perbandingan langsung antar versi. Perbandingan di atas bersifat kualitatif, berdasarkan perbedaan dokumen panduan dan fitur yang dihasilkan.
