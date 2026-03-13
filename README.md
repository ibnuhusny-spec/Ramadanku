# 📖 Buku Amaliah Ramadan OnLine (Versi 12.0)
**Aplikasi Pemantauan Ibadah Harian, Hafalan, dan Kegiatan Siswa Berbasis Web & Google Sheets**

Aplikasi **Buku Amaliah Ramadan OnLine** adalah solusi digital lengkap untuk sekolah yang ingin memantau kegiatan ibadah murid selama bulan suci Ramadan. Dikembangkan menggunakan HTML/React di sisi *frontend* dan Google Apps Script di sisi *backend*, aplikasi ini sepenuhnya **gratis, tanpa server berbayar, dan tanpa database eksternal** (100% menggunakan Google Spreadsheet & Google Drive sekolah Anda).

Dikembangkan dari studi kasus dan kebutuhan **SDIT Qurratu A’yun Al-Islami Maros**.

---

## ✨ FITUR UNGGULAN

### 👦 Untuk Murid (Frontend)
* **Tanpa Instalasi Ribet:** Murid cukup membuka link web dari HP masing-masing.
* **Jurnal Ibadah Harian:** Checklist interaktif untuk Puasa, Shalat 5 Waktu, Tarawih, Qiyamul Lail, dan Amalan Harian.
* **Evaluasi Harian:** Sistem pengurangan poin otomatis jika murid melanggar aturan (misal: main game seharian, rewel, sengaja batal puasa).
* **Perekam Hafalan (Audio):** Rekam setoran hafalan langsung dari aplikasi **tanpa batas waktu** (file dikirim otomatis ke Google Drive).
* **Kirim Foto Kegiatan:** Unggah foto kegiatan (ngabuburit, bantu ortu) yang otomatis dikompres ke resolusi HD.
* **Rapor Pintar:** Murid bisa melihat total poin, riwayat ibadah, dan membaca "Nilai & Koreksi" yang diberikan langsung oleh guru.
* **Bebas Pilih Tema:** 4 Pilihan warna aplikasi (Hijau, Biru, Ungu, Pink) agar anak tidak bosan.
* **Logo Universal Permanen:** Desain logo Bulan Sabit & Buku (SVG) yang tertanam di dalam kode, sehingga tidak akan pernah *error* atau hilang.

### 👨‍🏫 Untuk Guru (Dashboard)
* **Panel Guru Terpusat:** Cek laporan semua murid dari satu halaman *dashboard* yang bersih.
* **Inline Audio Player:** Putar rekaman hafalan murid langsung di dalam dashboard (tidak perlu pindah/buka tab baru).
* **Fitur Zoom Gambar (Lightbox):** Klik foto kiriman murid untuk melihat layar penuh, lengkap dengan tombol close yang aman.
* **Beri Nilai & Koreksi:** Tambahkan poin ekstra dan catatan khusus untuk setiap tugas murid secara *real-time*.
* **Link Ajaib (Magic Link):** Bagikan satu link ini ke grup WhatsApp. Saat murid klik, aplikasi mereka akan otomatis tersetting dengan Nama Sekolah dan Link Database yang benar.

---

## 🛡️ SISTEM KEAMANAN TINGKAT TINGGI
Aplikasi ini didesain setara aplikasi profesional dengan pengamanan berlapis:
1. **Server-Secured PIN Master:** PIN Guru **TIDAK** disimpan di dalam kode HTML, melainkan dienkripsi di dalam Server (Spreadsheet). Kebal dari peretasan *Inspect Element*.
2. **Validasi Nama Absen (Anti-Penyusup):** Aplikasi menolak pengiriman jika nama yang diketik tidak terdaftar di database absen sekolah.
3. **Penyapu Spasi Siluman (Auto-Trim):** Sistem kebal terhadap kesalahan murid yang sering mengetik spasi berlebih di akhir namanya.
4. **Kunci Anti-Spam 30 Detik:** Mencegah murid menekan tombol "Kirim" berkali-kali yang dapat membebani server.
5. **Server-Side Class Override:** Apapun nama kelas yang diketik murid di HP, server akan mengabaikannya dan memaksakan kelas sesuai database absen asli agar data tetap rapi di Spreadsheet.
6. **Pelacak KTP Digital (Device ID):** Mencatat ID Perangkat dan Info HP pengirim untuk mencegah 1 HP digunakan untuk absen banyak anak secara curang.
7. **Limitasi File (Max 25MB):** Mencegah *hacker* iseng mengirim file raksasa yang bisa memenuhi kapasitas Google Drive.

---

## 🚀 PANDUAN INSTALASI (SETUP GUIDE)

### Langkah 1: Siapkan Server & Database (Google Sheets)
1. Buat file **Google Spreadsheet** baru di Google Drive Anda.
2. Klik menu **Ekstensi > Apps Script**.
3. Hapus seluruh kode bawaan, lalu *Copy-Paste* isi dari file `code.gs.txt` yang ada di repositori ini ke dalam editor tersebut.
4. Klik tombol **Simpan** (ikon disket).
5. Klik **Terapkan (Deploy) > Deployment Baru (New Deployment)**.
    * Pilih jenis: **Aplikasi Web (Web App)**.
    * Akses (*Who has access*): Pilih **Siapa saja (Anyone)**.
    * Klik **Terapkan/Deploy**. (Izinkan otorisasi peringatan keamanan Google jika diminta).
6. **Salin (Copy) URL Web App** yang muncul. Ini adalah "Link Script" utama Anda.

### Langkah 2: Atur Daftar Nama Murid
Kembali ke Google Spreadsheet Anda.
1. Buat sebuah *Sheet/Tab* baru di bagian bawah dan beri nama persis: **`Data_Siswa`**
2. Di baris pertama (Judul), ketik:
   * Kolom A1: `Nama Siswa`
   * Kolom B1: `Kelas`
3. Mulai dari baris ke-2 ke bawah, masukkan daftar nama murid Anda beserta kelasnya.

### Langkah 3: Setting Aplikasi Frontend (HTML)
1. Buka aplikasi/file `index.html` menggunakan browser. (Atau buka link website jika Anda sudah men-*deploy*-nya di GitHub Pages/Vercel).
2. Klik ikon **Pengaturan (⚙️)** di sudut kanan atas layar beranda.
3. Masukkan PIN Master Default: **`12345`**
4. Di dalam Panel Guru, isi **Nama Sekolah**, tempelkan **Link Script** (URL Web App dari Langkah 1), dan atur **Tanggal 1 Ramadan**.
5. Klik **Simpan Pengaturan Koneksi**. 
6. *(Opsional)* Gulir ke bagian bawah pengaturan, dan ganti PIN Master default (`12345`) menjadi PIN rahasia sekolah Anda.

**Selesai!** Anda tinggal membagikan aplikasi ini ke murid menggunakan tombol **"Salin Link Ajaib"** yang ada di dalam Dashboard Guru.

---

## 📝 CATATAN PENTING PEMELIHARAAN
* Setiap kali Anda mengedit/memperbarui kode di `code.gs`, Anda **WAJIB** menekan **Terapkan (Deploy) > Deployment Baru (New deployment)**. Jangan pernah menggunakan "Kelola deployment".
* Seluruh file audio hafalan dan foto kiriman murid akan tersimpan di dalam folder bernama `Berkas_Jurnal_Ramadhan` di Google Drive si pembuat Script. Pastikan kapasitas Drive Anda (15GB gratis) masih mencukupi.

---

## 📄 LISENSI
Didistribusikan di bawah **Lisensi MIT (MIT License)**. Anda bebas menggunakan, memodifikasi, dan menyebarkan kode ini secara gratis untuk keperluan pendidikan dan amal, dengan syarat tetap menyertakan nama pengembang asli.

**Dikembangkan & Dirancang oleh:** Ibnu Husny
