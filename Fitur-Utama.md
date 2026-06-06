# Spesifikasi Fitur Utama & Fungsional

MoneyMate mengimplementasikan sistem manajemen keuangan berbasis *real-time* dengan klasifikasi fitur sebagai berikut:

## 1. Sistem Autentikasi (Auth)
* **Email & OTP:** Pendaftaran menggunakan email valid dan password dengan verifikasi kode OTP (*One-Time Password*).
* **Google OAuth:** Mendukung login instan menggunakan akun Google.
* **Akun Linking:** Pengguna dapat menautkan akun email biasa ke akun Google mereka.

## 2. Halaman Pencatatan Keuangan & Dashboard
* **Input Transaksi:** Mencatat Pemasukan/Pengeluaran dengan atribut: Tanggal, Jenis, Kategori, Nominal, Keterangan, dan Bukti Nota (Gambar: PNG/JPG).
* **Sistem Kategori:** * *Versi Dasar (Gratis):* Hanya menggunakan kategori bawaan yang dikunci.
  * *Versi Premium:* Dapat membuat kategori kustom secara fleksibel.
* **Limitasi Saldo (Anti-Abuse):** Pengguna dasar dibatasi maksimal total saldo input sebesar **Rp 6.000.000**. Jika melebihi, sistem akan melempar `SaldoTerlaluBesarException` dan mewajibkan langganan.
* **Fitur Pendukung:** Pencarian data (*Search Box*) dan filter periode (Per hari, Per minggu, Per bulan, serta Bulan tertentu).

## 3. Pengelolaan Anggaran (Budgeting)
* Menetapkan anggaran bulanan per kategori yang terintegrasi langsung dengan data pencatatan untuk menghitung **Anggaran Terpakai** dan **Anggaran Tersisa**.
* Anggaran bulanan bisa di-breakdown otomatis menjadi anggaran harian/mingguan.
* Riwayat anggaran bulan-bulan sebelumnya tetap tersimpan dan dapat diakses kembali.

## 4. Tujuan Finansial (Goals Tracking)
Fitur menabung secara terarah dengan visualisasi progress bar.
* **Alokasi Saldo:** Menambah saldo tabungan otomatis memotong saldo utama pada Pencatatan Keuangan.
* **Skema Pencapaian Target:** Saat target terpenuhi, pengguna diberikan 2 opsi:
  1. *Pakai Tabungan:* Status berubah jadi "Sudah Terpakai", memotong total tabungan.
  2. *Masukkan sebagai Pemasukan:* Saldo tabungan dikembalikan ke saldo utama sebagai pemasukan baru.
* **Skema Penghapusan Goals:** Opsi menghapus mutlak beserta catatan atau mengembalikan dana terkumpul ke saldo utama.
* **Limitasi:** Pengguna gratis hanya bisa membuat **1 Goals**, sedangkan pengguna premium tidak terbatas.

## 5. Grafik Visualisasi Data & Ekspor Laporan
* **Pie Chart Interaktif (Chart.js):** Menampilkan distribusi pengeluaran per kategori (bisa difilter berdasarkan rentang hari/minggu/bulan).
* **Bar Chart (Anggaran vs Pengeluaran):** Jika pengeluaran melampaui batas anggaran, grafik batang kategori tersebut otomatis **berubah menjadi warna merah**.
* **Ekspor PDF (DomPDF):** * *Gratis:* Hanya bisa mengunduh 1 laporan per bulan (periode tunggal).
  * *Premium:* Tanpa batas (*unlimited*) dan mendukung cetak laporan multi-periode (contoh: Desember 2025 – Februari 2026).

## 6. Sistem Notifikasi & Otomatisasi (Cron Jobs)
* **Daily Reminder:** Mengirim pengingat otomatis setiap pukul **20:00 WIB** jika pengguna belum melakukan pencatatan pada hari tersebut.
* **Budget Alert:** Notifikasi instan saat pengeluaran mendekati, pas, atau melewati batas anggaran.
* **Saluran Notifikasi:** Push Notification, In-App Notification, Email (dan WhatsApp khusus pengguna Premium).
* **Housekeeping:** Notifikasi yang berumur lebih dari 2 bulan akan dihapus otomatis dari database (`CleanStorage.php`).