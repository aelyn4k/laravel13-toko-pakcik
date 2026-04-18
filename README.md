### 1. Persiapan
Pastikan software berikut sudah terpasang:

- PHP 8.2+
- Composer
- Node.js dan npm
- MySQL

### 2. Install dependency project
Jalankan perintah berikut di root project:

```bash
composer install
npm install
```

### 3. Konfigurasi environment
Salin file env, lalu generate application key:

```bash
cp .env.example .env
php artisan key:generate
```

Jika menggunakan Windows PowerShell bisa memakai:

```powershell
Copy-Item .env.example .env
php artisan key:generate
```

Setelah itu sesuaikan konfigurasi database pada file `.env`:

- `DB_DATABASE`
- `DB_USERNAME`
- `DB_PASSWORD`

### 4. Migrasi dan seeding database
Jalankan migrasi serta data awal:

```bash
php artisan migrate --seed
php artisan storage:link
```

### 5. Menjalankan aplikasi
Gunakan 2 terminal:

Terminal 1 (Vite dev server):

```bash
npm run dev
```

Terminal 2 (Laravel server):

```bash
php artisan serve
```

Aplikasi dapat diakses di:

- `http://127.0.0.1:8000`

### 6. Akun admin bawaan (hasil seeder)

- Email: `admin@festival-ngawi.id`
- Password: `password123`

### 7. Perintah tambahan (opsional)

```bash
php artisan test
php artisan config:clear
php artisan cache:clear
```
### Screenshot Output

#### Halaman Publik
1. **halaman1.jpeg** - Tampilan beranda/landing page aplikasi Festival Kuliner Ngawi Timur.
<img src="assets/halaman1.jpeg" alt="halaman1" style="width:100%; max-width:900px;">

2. **halaman2.jpeg** - Tampilan halaman produk dengan daftar katalog yang dapat dijelajahi pengguna.
<img src="assets/halaman2.jpeg" alt="halaman2" style="width:100%; max-width:900px;">

3. **halaman3.jpeg** - Tampilan halaman informasi lanjutan publik (tentang/detail konten festival).
<img src="assets/halaman3.jpeg" alt="halaman3" style="width:100%; max-width:900px;">

4. **detailproduk.jpeg** - Halaman detail produk yang menampilkan informasi lengkap satu produk.
<img src="assets/detailproduk.jpeg" alt="detailproduk" style="width:100%; max-width:900px;">

#### Halaman Autentikasi
5. **login.jpeg** - Halaman login admin untuk masuk ke panel pengelolaan sistem.
<img src="assets/login.jpeg" alt="login" style="width:100%; max-width:900px;">

6. **daftar.jpeg** - Halaman pendaftaran akun baru (register).
<img src="assets/daftar.jpeg" alt="daftar" style="width:100%; max-width:900px;">

7. **lupapw.jpeg** - Halaman lupa password untuk meminta tautan reset password.
<img src="assets/lupapw.jpeg" alt="lupapw" style="width:100%; max-width:900px;">

8. **reset-email.jpeg** - Tampilan email reset password yang diterima pengguna.
<img src="assets/reset-email.jpeg" alt="reset-email" style="width:100%; max-width:900px;">

#### Halaman Admin
9. **dashboard.jpeg** - Dashboard admin yang menampilkan ringkasan data sistem.
<img src="assets/dashboard.jpeg" alt="dashboard" style="width:100%; max-width:900px;">

10. **kategori1.jpeg** - Halaman daftar kategori produk pada panel admin.
<img src="assets/kategori1.jpeg" alt="kategori1" style="width:100%; max-width:900px;">

11. **tambahkategori.jpeg** - Form tambah kategori baru pada panel admin.
<img src="assets/tambahkategori.jpeg" alt="tambahkategori" style="width:100%; max-width:900px;">

12. **editKategori.jpeg** - Form edit data kategori pada panel admin.
<img src="assets/editKategori.jpeg" alt="editKategori" style="width:100%; max-width:900px;">

13. **produk1.jpeg** - Halaman daftar produk pada panel admin.
<img src="assets/produk1.jpeg" alt="produk1" style="width:100%; max-width:900px;">

14. **tambahProduk.jpeg** - Form tambah produk baru pada panel admin.
<img src="assets/tambahProduk.jpeg" alt="tambahProduk" style="width:100%; max-width:900px;">

15. **editProduk.jpeg** - Form edit produk pada panel admin.
<img src="assets/editProduk.jpeg" alt="editProduk" style="width:100%; max-width:900px;">