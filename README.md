# Login Page — Python Flask + MySQL XAMPP

Website login sederhana menggunakan HTML, Python Flask, dan database MySQL dari XAMPP. Tersedia fitur register akun, login, dashboard setelah login, dan logout.

---

## Struktur Folder

```
login page/
├── app.py           → Backend utama (routing, logika, koneksi database)
├── login.html       → Halaman form login
├── register.html    → Halaman form register
└── dashboard.html   → Halaman setelah berhasil login
```

---

## Cara Setup & Menjalankan

**1. Siapkan database** — nyalakan MySQL di XAMPP, buka `http://localhost/phpmyadmin`, klik menu SQL, jalankan query dari bagian SQL di bawah.

**2. Install library:**
```bash
pip install flask mysql-connector-python werkzeug
```

**3. Jalankan project** — masuk ke folder `login page`, lalu:
```bash
python app.py
```

**4. Buka browser** ke `http://127.0.0.1:5000`

> MySQL XAMPP wajib nyala, karena login tanpa database itu sama aja kayak nyari akun di alam gaib.

---

## File: `app.py`

### Full Code

```python
from flask import Flask, render_template, request, redirect, session
import mysql.connector
from werkzeug.security import generate_password_hash, check_password_hash

app = Flask(__name__, template_folder=".")
app.secret_key = "kunci_rahasia_login"

def get_db():
    return mysql.connector.connect(
        host="localhost",
        user="root",
        password="",
        database="login_python"
    )

@app.route("/")
def home():
    return redirect("/login")

@app.route("/register", methods=["GET", "POST"])
def register():
    if request.method == "POST":
        username = request.form["username"]
        password = request.form["password"]

        hashed_password = generate_password_hash(password)

        db = get_db()
        cursor = db.cursor()

        cursor.execute(
            "INSERT INTO users (username, password) VALUES (%s, %s)",
            (username, hashed_password)
        )

        db.commit()
        cursor.close()
        db.close()

        return redirect("/login")

    return render_template("register.html")

@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        username = request.form["username"]
        password = request.form["password"]

        db = get_db()
        cursor = db.cursor(dictionary=True)

        cursor.execute(
            "SELECT * FROM users WHERE username = %s",
            (username,)
        )

        user = cursor.fetchone()

        cursor.close()
        db.close()

        if user and check_password_hash(user["password"], password):
            session["username"] = user["username"]
            return redirect("/dashboard")

        return "Username atau password salah."

    return render_template("login.html")

@app.route("/dashboard")
def dashboard():
    if "username" not in session:
        return redirect("/login")

    return render_template(
        "dashboard.html",
        username=session["username"]
    )

@app.route("/logout")
def logout():
    session.clear()
    return redirect("/login")

if __name__ == "__main__":
    app.run(debug=True)
```

### Penjelasan

**Import library** — tiga baris pertama mengimport semua yang dibutuhkan:
- `Flask`, `render_template`, `request`, `redirect`, `session` → tools bawaan Flask untuk bikin web, tampilkan HTML, ambil data form, redirect halaman, dan simpan status login
- `mysql.connector` → untuk menghubungkan Python ke database MySQL XAMPP
- `generate_password_hash`, `check_password_hash` → dari Werkzeug, untuk mengamankan password dengan hash sebelum disimpan, dan memverifikasinya saat login

**Inisialisasi app** — `Flask(__name__, template_folder=".")` membuat instance aplikasi. `template_folder="."` memberitahu Flask bahwa file HTML ada di folder yang sama dengan `app.py`, bukan di subfolder `templates`. `app.secret_key` wajib diisi agar fitur session bisa bekerja.

**`get_db()`** — fungsi yang membuat koneksi baru ke MySQL setiap kali dipanggil. Konfigurasi sesuai default XAMPP: user `root`, password kosong. Jika password MySQL sudah diubah, sesuaikan bagian `password=""`.

**Route `/`** — saat user buka `http://127.0.0.1:5000/`, langsung diarahkan ke halaman login. `@app.route("/")` adalah decorator yang menghubungkan URL ke fungsi di bawahnya.

**Route `/register`** — menangani dua kondisi:
- **GET** (user buka halaman) → tampilkan `register.html`
- **POST** (user klik Daftar) → ambil data dari form, hash password dengan `generate_password_hash`, simpan ke database dengan query `INSERT`, lalu redirect ke login. `%s` di query adalah placeholder aman untuk mencegah SQL Injection. `db.commit()` wajib dipanggil agar data benar-benar tersimpan

**Route `/login`** — menangani dua kondisi:
- **GET** → tampilkan `login.html`
- **POST** → ambil username dan password dari form, cari user di database dengan query `SELECT`. `cursor(dictionary=True)` membuat hasil query bisa diakses seperti dictionary (`user["username"]`), bukan tuple index (`user[0]`). `fetchone()` mengambil satu baris hasil — `None` jika tidak ditemukan. Jika user ada dan `check_password_hash` cocok, simpan username ke `session` dan redirect ke dashboard. Jika tidak cocok, tampilkan pesan error

**Route `/dashboard`** — `if "username" not in session` adalah proteksi halaman (*authentication guard*). Jika user mencoba akses langsung tanpa login, session kosong dan langsung diarahkan ke login. Jika sudah login, render `dashboard.html` sambil mengirim data `username` dari session ke file HTML

**Route `/logout`** — `session.clear()` menghapus semua data session termasuk `username`, lalu redirect ke login. Setelah logout, proteksi di `/dashboard` otomatis memblokir akses karena session sudah kosong

**`if __name__ == "__main__"`** — memastikan server Flask hanya berjalan saat file dijalankan langsung (`python app.py`), bukan saat diimport file lain. `debug=True` membuat server otomatis restart saat kode diubah dan menampilkan error detail di browser. Matikan sebelum deploy ke server publik

---

## File: `login.html`

### Full Code

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Login</title>
</head>
<body>
    <h2>Login</h2>

    <form method="POST">
        <label>Username</label><br>
        <input type="text" name="username" required><br><br>

        <label>Password</label><br>
        <input type="password" name="password" required><br><br>

        <button type="submit">Login</button>
    </form>

    <p>
        Belum punya akun?
        <a href="/register">Daftar</a>
    </p>
</body>
</html>
```

### Penjelasan

`method="POST"` membuat form mengirim data ke route yang sama (`/login`) saat tombol diklik.

Atribut `name="username"` dan `name="password"` pada input harus sama persis dengan yang diambil di `app.py` menggunakan `request.form["username"]` dan `request.form["password"]`. Jika nama tidak cocok, data tidak akan terbaca dan muncul error.

Atribut `required` mencegah form terkirim jika field masih kosong — validasi di sisi browser sebelum data dikirim ke server.

---

## File: `register.html`

### Full Code

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Register</title>
</head>
<body>
    <h2>Register Akun</h2>

    <form method="POST">
        <label>Username</label><br>
        <input type="text" name="username" required><br><br>

        <label>Password</label><br>
        <input type="password" name="password" required><br><br>

        <button type="submit">Daftar</button>
    </form>

    <p>
        Sudah punya akun?
        <a href="/login">Login</a>
    </p>
</body>
</html>
```

### Penjelasan

Struktur identik dengan `login.html`. Form ini mengirim data ke route `/register` saat tombol Daftar diklik. Nama field `name="username"` dan `name="password"` harus sama dengan yang diambil di fungsi `register()` di `app.py` menggunakan `request.form["username"]` dan `request.form["password"]`.

---

## File: `dashboard.html`

### Full Code

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Dashboard</title>
</head>
<body>
    <h2>Selamat Datang, {{ username }}</h2>

    <p>Kamu berhasil login.</p>

    <a href="/logout">Logout</a>
</body>
</html>
```

### Penjelasan

`{{ username }}` adalah sintaks template **Jinja2** bawaan Flask. Saat Flask merender file ini, `{{ username }}` diganti otomatis dengan nilai yang dikirim dari `app.py` melalui `render_template("dashboard.html", username=session["username"])`.

Jinja2 hanya bisa digunakan di file HTML yang di-render Flask — tidak bisa dipakai di file HTML biasa yang dibuka langsung di browser.

---

## File: SQL Database

### Full Code

```sql
CREATE DATABASE login_python;

USE login_python;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL
);
```

### Penjelasan

Dijalankan sekali di phpMyAdmin untuk menyiapkan database sebelum menjalankan project.

- `CREATE DATABASE login_python` → buat database baru bernama `login_python`
- `USE login_python` → pilih database yang baru dibuat agar query berikutnya dijalankan di dalamnya
- `id INT AUTO_INCREMENT PRIMARY KEY` → kolom ID angka yang bertambah otomatis (1, 2, 3, ...) dan menjadi identitas unik setiap baris
- `username VARCHAR(100) NOT NULL UNIQUE` → kolom teks maksimal 100 karakter, tidak boleh kosong, dan tidak boleh ada dua user dengan username yang sama
- `password VARCHAR(255) NOT NULL` → kolom teks panjang 255 karakter. Harus sepanjang ini karena hasil hash dari Werkzeug jauh lebih panjang dari password asli

---

## Ringkasan Alur Sistem

```
Register  →  Hash password  →  Simpan ke MySQL
Login     →  Cari user di MySQL  →  Verifikasi hash  →  Simpan ke session
Dashboard →  Cek session  →  Tampilkan halaman
Logout    →  Hapus session  →  Redirect ke login
```

---

## Ringkasan Fungsi dan Route

| Bagian | Fungsi |
|---|---|
| `get_db()` | Membuka koneksi ke database MySQL |
| `@app.route("/")` | Redirect otomatis ke halaman login |
| `@app.route("/register")` | Tampilkan form dan proses registrasi akun baru |
| `@app.route("/login")` | Tampilkan form dan proses verifikasi login |
| `@app.route("/dashboard")` | Halaman utama setelah login (dilindungi session) |
| `@app.route("/logout")` | Hapus session dan kembali ke login |
| `generate_password_hash` | Ubah password asli menjadi hash sebelum disimpan |
| `check_password_hash` | Verifikasi password saat login |
| `session["username"]` | Menyimpan status login user di server |
| `{{ username }}` | Menampilkan data dari Python ke HTML (Jinja2) |
