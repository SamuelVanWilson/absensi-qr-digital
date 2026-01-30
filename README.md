# Sistem Absensi Digital QR Code

Sistem absensi digital berbasis QR Code yang modern, cepat, dan mudah digunakan. Cocok untuk ekstrakurikuler, kantor, event, kelas, atau organisasi apapun yang membutuhkan sistem kehadiran digital.

## Fitur Utama

- **QR Code Dynamic**: Generate QR code otomatis untuk absensi
- **Mobile-First**: Optimized untuk smartphone
- **Fast Check-in**: Absensi hanya 2-3 detik
- **LocalStorage**: Data tersimpan di browser, tidak perlu login berulang
- **Auto Registration**: Siswa baru otomatis terdaftar saat scan pertama
- **Admin Dashboard**: Monitoring kehadiran real-time
- **Excel Export**: Export data kehadiran dalam format matrix
- **Security**: Login admin dengan lockout system (3x failed attempts)
- **Auto Shutdown**: Server otomatis mati setelah waktu tertentu
- **Local Network**: Berjalan di jaringan lokal tanpa internet

## Requirements

### Software yang Dibutuhkan

- **Python 3.11+**
- **MySQL/MariaDB** (database server)
- **Web Browser** (Chrome, Firefox, Safari, Edge)

### Python Packages

```
Flask==3.0.0
Flask-CORS==4.0.0
Flask-SQLAlchemy==3.1.1
mysql-connector-python==8.2.0
openpyxl==3.1.2
qrcode==7.4.2
Pillow==10.1.0
```

Semua dependencies sudah tercantum di `requirements.txt`

## Instalasi

### 1. Clone/Download Project

```bash
cd c:\laragon\www
# Project sudah ada di: absensi qr prod
```

### 2. Install Python Dependencies

```bash
cd "c:\laragon\www\absensi qr prod"
pip install -r requirements.txt
```

### 3. Setup Database

Pastikan MySQL/MariaDB sudah running, kemudian jalankan schema SQL:

**Cara 1: Via Command Line**
```bash
mysql -u root -p < "database/schema.sql"
# Masukkan password MySQL Anda
```

**Cara 2: Via phpMyAdmin / MySQL Workbench**
1. Buka phpMyAdmin (http://localhost/phpmyadmin)
2. Klik tab "SQL"
3. Copy-paste isi file `database/schema.sql`
4. Klik "Go" / "Kirim"

**Cara 3: Via MySQL Client**
```bash
mysql -u root -p
# Setelah login, jalankan:
source c:/laragon/www/absensi qr prod/database/schema.sql
```

### 4. Konfigurasi Database (Opsional)

Edit file `config.py` jika MySQL Anda menggunakan kredensial berbeda:

```python
MYSQL_HOST = 'localhost'      # Host MySQL
MYSQL_PORT = 3306            # Port MySQL
MYSQL_USER = 'root'          # Username MySQL
MYSQL_PASSWORD = ''          # Password MySQL
MYSQL_DB = 'absensi_digital' # Nama database
```

Atau gunakan environment variables:
```bash
set MYSQL_USER=your_username
set MYSQL_PASSWORD=your_password
set MYSQL_DB=absensi_digital
```

## Cara Menjalankan

### Start Server

```bash
cd "c:\laragon\www\absensi qr prod"
python app.py
```

Server akan berjalan di:
- **Local**: http://localhost:5000
- **Network**: http://192.168.x.x:5000 (IP lokal Anda)

### Akses Aplikasi

1. **Halaman Absen**: http://localhost:5000/absen
   - Untuk siswa/anggota melakukan absensi
   
2. **Admin Login**: http://localhost:5000/admin
   - Username: `admin`
   - Password: `admin123`
   
3. **Admin Dashboard**: http://localhost:5000/admin/dashboard
   - Monitoring kehadiran real-time
   - Export data Excel
   - Manajemen siswa

## Cara Penggunaan

### Untuk Siswa/Anggota

1. Scan QR Code yang ditampilkan di proyektor/layar admin
2. Jika pertama kali:
   - Isi nama lengkap
   - Pilih kelas/divisi
   - Klik "Daftar & Absen"
3. Jika sudah pernah daftar:
   - Otomatis absen begitu scan QR
   - Muncul konfirmasi kehadiran

### Untuk Admin

1. Login ke dashboard admin
2. QR Code otomatis ter-generate
3. Tampilkan QR di layar/proyektor (mode fullscreen tersedia)
4. Monitor kehadiran real-time di dashboard
5. Export data kehadiran ke Excel
6. Kelola data siswa (lihat/hapus)

## Kustomisasi

### 1. Branding & Nama Aplikasi

**File yang perlu diubah:**

- `templates/absen.html` (line 19): Ubah nama di header
  ```html
  <h1 class="student-title">Nama Organisasi Anda</h1>
  ```

- `templates/admin.html` (line 314): Ubah logo text
  ```html
  <div class="logo-text">Nama<span>Anda</span></div>
  ```

- `app.py` (line 35): Ubah startup banner
  ```python
  print("Sistem Absensi Nama Organisasi Anda")
  ```

### 2. Logo

Ganti file logo di:
```
static/assets/logo.webp
```

Format yang didukung: `.webp`, `.png`, `.jpg`

Ukuran rekomendassi: 512x512 px atau 1:1 ratio

### 3. Daftar Kelas/Divisi

Edit file `models.py` (line 8):

```python
AVAILABLE_CLASSES = [
    'Kelas A',
    'Kelas B', 
    'Divisi IT',
    'Divisi Marketing',
    # Tambahkan sesuai kebutuhan
]
```

### 4. Warna & Styling

Edit file `static/css/style.css`:

```css
:root {
    --primary-color: #ffffff;    /* Warna utama */
    --secondary-color: #a3a3a3;  /* Warna sekunder */
    --bg-color: #0a0a0f;         /* Warna background */
    --error-color: #ef4444;      /* Warna error */
    /* ... dan lainnya */
}
```

### 5. Default Admin Credentials

**PENTING: Ubah password default sebelum production!**

Edit file `models.py` di function `create_default_admin()`:

```python
def create_default_admin():
    admin = User.query.filter_by(name='admin', role='admin').first()
    if not admin:
        admin = User(
            id=str(uuid.uuid4()),
            name='admin',           # Ubah username
            password='admin123',    # UBAH PASSWORD INI!
            role='admin'
        )
```

> **Best Practice**: Gunakan password yang kuat dengan kombinasi huruf besar, kecil, angka, dan simbol.

### 6. Timezone

Default timezone: Jakarta (UTC+7)

Untuk mengubah, edit `models.py`:

```python
JAKARTA_TZ = timezone(timedelta(hours=7))  # Ubah offset sesuai zona waktu
```

### 7. Auto Shutdown Timer

Default: 2 jam

Admin bisa mengubah via dashboard (tombol settings icon di header)

Atau ubah di code `static/js/admin.js`:

```javascript
const DEFAULT_DURATION = 120;  // dalam menit
```

## Database Schema

### Tabel: `users`
| Field | Type | Description |
|-------|------|-------------|
| id | VARCHAR(36) | User ID (UUID) |
| name | VARCHAR(100) | Nama user |
| password | VARCHAR(100) | Password (untuk admin) |
| role | VARCHAR(20) | Role: 'student' atau 'admin' |
| created_at | TIMESTAMP | Waktu pendaftaran |

### Tabel: `students`
| Field | Type | Description |
|-------|------|-------------|
| id | VARCHAR(36) | Student ID (sama dengan user.id) |
| kelas | VARCHAR(20) | Kelas/divisi |

### Tabel: `attendance`
| Field | Type | Description |
|-------|------|-------------|
| id | INT | Attendance ID (auto increment) |
| user_id | VARCHAR(36) | Reference ke users.id |
| timestamp | TIMESTAMP | Waktu absen |

## Troubleshooting

### MySQL Connection Error

**Error**: `Can't connect to MySQL server`

**Solusi**:
1. Pastikan MySQL/MariaDB service running
2. Check credentials di `config.py`
3. Pastikan database `absensi_digital` sudah dibuat

### Port 5000 Already in Use

**Solusi**: Ubah port di `app.py`:

```python
app.run(host='0.0.0.0', port=5001, debug=True)  # Ganti ke port lain
```

### QR Code Tidak Muncul

**Solusi**:
1. Clear browser cache
2. Check file `static/js/qrcode.min.js` ada
3. Check console browser untuk error JavaScript

### LocalStorage Tidak Bekerja

**Solusi**:
1. Jangan gunakan mode Incognito/Private
2. Enable cookies di browser
3. Clear browser data dan coba lagi

## Struktur Project

```
absensi qr prod/
├── app.py                 # Main application
├── config.py             # Configuration
├── models.py             # Database models
├── requirements.txt      # Python dependencies
├── README.md            # Documentation
│
├── database/
│   └── schema.sql       # Database schema
│
├── routes/
│   ├── views.py         # Page routes
│   └── api.py           # API endpoints
│
├── static/
│   ├── assets/
│   │   └── logo.webp    # Logo aplikasi
│   ├── css/
│   │   └── style.css    # Styling
│   └── js/
│       ├── absen.js     # Student page logic
│       ├── admin.js     # Admin page logic
│       ├── icons.js     # Icon utilities
│       └── qrcode.min.js # QR code library
│
└── templates/
    ├── absen.html       # Student attendance page
    ├── login.html       # Admin login page
    └── admin.html       # Admin dashboard
```

## Security Notes

1. **Change default admin password** sebelum production
2. **Gunakan HTTPS** jika deploy ke internet (saat ini HTTP untuk local network)
3. **Database credentials** jangan di-commit ke Git (gunakan .env file)
4. **Session key** ubah `SECRET_KEY` di `config.py` ke random string yang kuat

## Production Deployment

Untuk production, gunakan production-grade server seperti:

```bash
# Install gunicorn
pip install gunicorn

# Run dengan gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

Atau gunakan:
- **Nginx** sebagai reverse proxy
- **systemd** untuk auto-start service
- **Let's Encrypt** untuk SSL certificate

## License

MIT License - Silakan gunakan, modifikasi, dan distribusikan sesuai kebutuhan.

## Contributing

Kontribusi sangat diterima! Silakan:
1. Fork project ini
2. Buat branch fitur baru
3. Commit perubahan
4. Push ke branch
5. Buat Pull Request

## Support

Untuk pertanyaan, bug report, atau feature request, silakan buat issue di repository ini.

---

**Happy Coding!**

Dibuat dengan semangat untuk memudahkan sistem kehadiran digital
