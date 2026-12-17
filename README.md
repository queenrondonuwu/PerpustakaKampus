# PustakaKampus – Sistem Informasi Perpustakaan Kampus

Website perpustakaan kampus yang memudahkan mahasiswa dan dosen mencari buku, meminjam, dan mengembalikan buku secara mandiri. Aplikasi ini dibuat sebagai tugas **Ujian Akhir Semester** mata kuliah **UI/UX dan Interaksi Manusia dan Komputer (IMK)**.

## Anggota Kelompok

| No | Nama | NIM | Bagian yang Dijelaskan |
|----|------|-----|------------------------|
| 1 | Gloria Kalangi | 25208047 | Latar belakang aplikasi |
| 2 | Gloria Rondonuwu | 25208018 | Target pengguna |
| 3 | Syalomita Sampow | 25208021 | Fitur utama |
| 4 | Senia Sumual | 25208015 | Desain UI/UX |


## 1. Latar Belakang Aplikasi

Proses peminjaman buku di perpustakaan kampus sering masih manual: pencatatan di buku, sulit mengetahui stok yang tersedia, dan tidak ada pengingat batas pengembalian. Hal ini menyulitkan pengguna maupun pengelola.

**PustakaKampus** hadir sebagai sistem informasi berbasis web yang menyatukan pencarian koleksi, peminjaman, pengembalian, dan riwayat dalam satu tampilan yang sederhana dan mudah dipahami.

## 2. Target Pengguna

- **Mahasiswa**: meminjam buku dengan durasi 7 atau 14 hari.
- **Dosen**: meminjam buku dengan durasi hingga 30 hari.
- **Pengelola perpustakaan**: mengelola koleksi dan memantau status peminjaman.

## 3. Fitur Utama

- **Akun pengguna**: daftar, masuk, keluar, fitur "Ingat Saya", dan tampilkan/sembunyikan kata sandi.
- **Dashboard**: ringkasan koleksi per kategori, status peminjaman, koleksi terbaru, dan peminjaman aktif.
- **Pencarian dan filter buku**: berdasarkan judul, penulis, atau kategori.
- **Detail buku**: informasi buku, stok, dan tombol pinjam (otomatis nonaktif jika stok habis).
- **Tambah koleksi**: judul, penulis, kategori, tahun terbit, jumlah eksemplar, dan deskripsi.
- **Formulir peminjaman**: NIM/NIP, nama, status, dan lama peminjaman, dengan validasi (misalnya 30 hari hanya untuk dosen).
- **Pengembalian buku**: stok otomatis bertambah kembali setelah buku dikembalikan.
- **Riwayat peminjaman**: dipisahkan per status (dipinjam dan dikembalikan).
- **Mode terang/gelap** mengikuti pengaturan perangkat.

## 4. Desain UI/UX

Penerapan prinsip UI/UX dan IMK pada aplikasi:

| Prinsip | Penerapan |
|---------|-----------|
| Visibilitas status sistem | Notifikasi *toast* (sukses/gagal), indikator *loading* pada tombol, dan menu aktif yang ditandai |
| Pencegahan kesalahan | Dialog konfirmasi sebelum membatalkan pengisian atau mengembalikan buku, tombol dinonaktifkan saat stok habis |
| Validasi dan umpan balik error | Kolom wajib diberi tanda `*`, pesan error spesifik per kolom, dan fokus otomatis ke kolom yang salah |
| Konsistensi | Warna, tipografi (Poppins dan Inter), komponen kartu, tombol, dan tata letak seragam di semua halaman |
| Pengenalan daripada pengingat | Navigasi samping dengan ikon dan label, placeholder berisi contoh pengisian |
| Kontrol dan kebebasan pengguna | Tombol kembali, batal, dan keluar tersedia di setiap alur |
| Empty state yang informatif | Pesan ramah dan arahan tindakan saat data kosong atau hasil pencarian tidak ditemukan |
| Aksesibilitas | Label pada setiap input, `aria-label`, `aria-live` pada notifikasi, kontras warna yang baik |
| Responsif | Tata letak menyesuaikan layar desktop, tablet, dan ponsel |

**Palet warna:** biru (`#1d4ed8`) sebagai warna utama, oranye (`#f97316`) sebagai aksen tombol aksi utama, hijau untuk sukses, dan merah untuk error.

## 5. Cara Menjalankan

Aplikasi berbasis HTML, CSS, dan JavaScript murni, tanpa instalasi tambahan.

1. Unduh atau *clone* repository ini:
   ```bash
   git clone https://github.com/queenrondonuwu/PerpustakaKampus.git
   ```
2. Buka file `index.html` di browser (Chrome, Firefox, atau Edge).
3. Daftar akun baru, lalu masuk.
4. Tambahkan koleksi buku, lalu coba pinjam dan kembalikan buku.

> Data tersimpan di **LocalStorage** browser, sehingga data awal kosong dan hanya tersimpan di perangkat yang digunakan.

## 6. Alur Demo

1. Daftar akun, lalu masuk.
2. Lihat dashboard.
3. Tambah koleksi buku.
4. Cari buku dengan kata kunci atau filter.
5. Pinjam buku melalui formulir.
6. Lihat riwayat, lalu kembalikan buku.
7. Keluar dari akun.

## 7. Teknologi

- HTML5, CSS3, JavaScript (Vanilla)
- LocalStorage untuk penyimpanan data
- Google Fonts (Poppins dan Inter)

## 8. Struktur Repository

```
PerpustakaKampus/
├── index.html   # Source code aplikasi
└── README.md    # Dokumentasi
```
