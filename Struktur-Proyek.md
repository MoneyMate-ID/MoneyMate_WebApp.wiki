# Arsitektur & Struktur Direktori Proyek

MoneyMate dibangun menggunakan framework **Laravel** dengan arsitektur MVC (Model-View-Controller) yang diperluas menggunakan beberapa design pattern seperti *Services*, *Observers*, dan *Livewire*.

### 📂 File-File Krusial yang Perlu Diperhatikan:

* **Console Commands (`app/Console/Commands/`)**
  * `GenerateDailyReminder.php`: Menangani cron job pengingat harian jam 20:00 WIB.
  * `CleanStorage.php`: Membersihkan log notifikasi lama (> 2 bulan).
  * `GenerateDailyWarning.php`: Peringatan batas anggaran.

* **Sistem Notifikasi & Event (`app/Services/` & `app/Events/`)**
  * `BudgetWarningService.php`: Logika perhitungan batas pengeluaran sebelum notifikasi dipicu.
  * `WebPushNotification.php`: Implementasi Web Push ke browser pengguna.

* **Database Layer (`database/migrations/`)**
  * Migrasi disusun secara kronologis dari pembentukan tabel inti (`users`, `kategoris`, `keuangans`, `anggarans`) hingga penambahan fitur premium dan kolom OTP di tahun 2026.

* **Frontend Views (`resources/views/application/`)**
  * Halaman aplikasi utama dipisah secara modular: `pencatatan_keuangan.blade.php`, `pengelolaan_anggaran.blade.php`, `tujuan_finansial.blade.php`, dan `visualisasi_data.blade.php`.