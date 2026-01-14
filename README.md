# 📰 Blog Berita Laravel

Aplikasi **Blog Berita** berbasis **Laravel 12** yang memiliki:
- Halaman **Front (User)** untuk melihat berita
- Halaman **Admin** untuk mengelola berita (CRUD)
- Sistem **Login & Proteksi Admin**
- Tampilan menggunakan **Bootstrap 5**
- Database **MySQL**

---

## 📌 Deskripsi Proyek

Aplikasi ini dibuat untuk mengelola dan menampilkan berita secara online.  
Admin dapat:
- Login ke sistem
- Menambah, mengedit, dan menghapus berita

Pengunjung (user) dapat:
- Melihat daftar berita
- Membaca detail berita

Aplikasi ini dikembangkan dengan standar Laravel terbaru dan struktur yang rapi.

---

## ⚙️ Teknologi yang Digunakan

- **Laravel** : 12.x  
- **PHP** : ≥ 8.2  
- **Database** : MySQL  
- **Frontend** : Bootstrap 5  
- **Authentication** : Custom Auth Controller  

---

## 🚀 Cara Instalasi

### 2️⃣ Install Dependency
```bash
composer install
```

### 4️⃣ Konfigurasi Database
Edit file `.env`:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=blog_reni
DB_USERNAME=root
DB_PASSWORD=
```

### 5️⃣ Generate App Key
```bash
php artisan key:generate
```

### 6️⃣ Migrasi Database
```bash
php artisan migrate
```

### 7️⃣ (Opsional) Seeder Data Berita
```bash
php artisan db:seed
```

### 8️⃣ Jalankan Server
```bash
php artisan serve
```

Akses aplikasi di:
```
http://127.0.0.1:8000
```

---

## 🔐 Akun Admin

Email    : admin@gmail.com  
Password : 123  

---

## 📂 Struktur Folder Penting

```text
app/
├── Http/
│   ├── Controllers/
│   │   ├── Admin/
│   │   ├── Front/
│   │   └── Auth/
│   └── Middleware/
resources/
├── views/
│   ├── admin/
│   ├── front/
│   └── auth/
routes/
├── web.php
```

---

## 🔒 Keamanan
- Route admin diproteksi dengan middleware `auth` dan `admin`
- User non-admin tidak dapat mengakses halaman admin

---

## 👨‍💻 Author
Dikembangkan oleh **Reni**  
Laravel 12 & Bootstrap 5
