# APLIKASI PERPUSTAKAAN MINI

## Identitas
- **Nama:** Seno Titis Nugroho
- **Nomor Absen:** 32
- **Kelas:** X-PPLG

## Deskripsi Aplikasi
Perpustakaan Mini merupakan aplikasi berbasis Java yang digunakan untuk mengelola data buku secara sederhana melalui menu terminal atau console.

Aplikasi ini memiliki fitur untuk menambahkan, menampilkan, mengubah, menghapus, meminjam, dan mengembalikan buku. Setiap buku memiliki kode, judul, penulis, dan status peminjaman.

## Use Case Diagram
Use Case Diagram menggambarkan interaksi pengguna dengan sistem Perpustakaan Mini.

Fitur yang terdapat dalam diagram:
1. Menambahkan buku
2. Menampilkan daftar buku
3. Mengubah data buku
4. Menghapus buku
5. Meminjam buku
6. Mengembalikan buku
7. Keluar dari aplikasi
8. Mencari buku
9. Memvalidasi kode buku
10. Memeriksa status buku

**Gambar Use Case Diagram:**

![Contoh](use_case.png)

## Flowchart
Flowchart menggambarkan alur kerja aplikasi mulai dari menampilkan menu, memilih fitur, menjalankan proses, hingga keluar dari program.

**Alur utama:**
1. Mulai.
2. Menampilkan menu utama.
3. Pengguna memilih menu.
4. Sistem menjalankan fitur sesuai pilihan.
5. Sistem memproses data buku.
6. Menampilkan hasil proses.
7. Kembali ke menu utama.
8. Jika memilih keluar, program selesai.

**Gambar Flowchart:**

<!-- Masukkan gambar flowchart di sini -->

## Rancangan UI
Rancangan UI (User Interface) merupakan desain tampilan aplikasi Perpustakaan Mini.

Rancangan terdiri dari lima tampilan:
1. **Dashboard:** Menampilkan ringkasan jumlah buku.
![Contoh](UIMockupA.png)

2. **Daftar Buku:** Menampilkan data dan status buku.
![Contoh](UIMockupB.png)

3. **Tambah Buku:** Form untuk memasukkan data buku.
![Contoh](UIMockupC.png)

4. **Ubah Buku:** Form untuk mengubah judul dan penulis.
![Contoh](UIMockupD.png)

5. **Hapus Buku:** Tampilan untuk menghapus data buku.
![Contoh](UIMockupE.png)

**Link Rancangan UI Figma:**
Link Mockup:

https://www.figma.com/proto/fFnvdMdAbCHDesoIFEJQwa/Perpustakaan-Mini-%E2%80%94-UI-Mockup?node-id=1-2&p=f&t=kBK9mSSOffEafhav-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1

## Cara Menggunakan Aplikasi

### 1. Menambahkan Buku
- Pilih menu Tambah Buku.
- Masukkan kode buku.
- Masukkan judul buku.
- Masukkan nama penulis.
- Sistem menyimpan buku dengan status **Tersedia**.
- Kode buku tidak boleh sama dengan kode buku lain.
![Contoh](OutPut1.png)

### 2. Menampilkan Daftar Buku
- Pilih menu Tampilkan Buku.
- Sistem menampilkan seluruh data buku.
- Data yang ditampilkan meliputi kode, judul, penulis, dan status.
![Contoh](OutPut2.png)

### 3. Mengubah Data Buku
- Pilih menu Ubah Buku.
- Masukkan kode buku yang ingin diubah.
- Masukkan judul dan penulis yang baru.
- Sistem menyimpan perubahan data.
- Status buku tidak dapat diubah secara langsung.
![Contoh](OutPut3.png)

### 4. Menghapus Buku
- Pilih menu Hapus Buku.
- Masukkan kode buku yang ingin dihapus.
- Sistem memeriksa status buku.
- Buku hanya dapat dihapus jika statusnya **Tersedia**.
![Contoh](OutPut4.png)

### 5. Meminjam Buku
- Pilih menu Pinjam Buku.
- Masukkan kode buku.
- Sistem memeriksa status buku.
- Jika tersedia, status berubah menjadi **Dipinjam**.
- Buku yang sedang dipinjam tidak dapat dipinjam kembali.
![Contoh](OutPut5.png)

### 6. Mengembalikan Buku
- Pilih menu Kembalikan Buku.
- Masukkan kode buku.
- Sistem memeriksa status buku.
- Jika sedang dipinjam, status berubah menjadi **Tersedia**.
![Contoh](OutPut6.png)

### 7. Keluar dari Aplikasi
- Pilih menu Keluar.
- Sistem menampilkan pesan penutup.
- Program berhenti dijalankan.
![Contoh](OutPut7.png)

## Aturan Status Buku

| Status Awal | Aksi | Status Akhir |
|---|---|---|
| Tersedia | Dipinjam | Dipinjam |
| Dipinjam | Dikembalikan | Tersedia |
| Dipinjam | Dipinjam lagi | Ditolak |
| Tersedia | Dikembalikan | Ditolak |

## Teknologi yang Digunakan
- Bahasa Pemrograman: Java
- IDE: Visual Studio Code
- Penyimpanan Data: Array
- Antarmuka: Console / Terminal

## Kesimpulan
Aplikasi Perpustakaan Mini dibuat untuk membantu pengelolaan data buku secara sederhana. Melalui aplikasi ini, pengguna dapat mengelola data buku serta melakukan proses peminjaman dan pengembalian dengan aturan status yang telah ditentukan.
