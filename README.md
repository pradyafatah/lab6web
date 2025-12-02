# lab6web
👨‍🏫 Mata Kuliah: Pemrograman Web

🧑‍🎓 Nama: Pradya Muhamad Fatah

📚 NIM: 312410408

🏫 Kelas: TI.24.A.5

📝 Dosen Pengampu: Agung Nugroho, S.Kom., M.Kom.

## ⭐ Praktikum 6 — Twitter Bootstrap

Pada praktikum ini, kita mempelajari CSS Framework, khususnya Bootstrap, untuk membuat layout website dengan lebih cepat dan responsif tanpa menulis CSS manual seperti float, padding, dan clear.

## 📌 Tujuan Praktikum

Memahami konsep CSS Framework

Mengenal Bootstrap dan kegunaannya

Mampu menghubungkan Bootstrap melalui CDN

Memahami Bootstrap Grid System

Menggunakan komponen-komponen dasar Bootstrap (Button, Card, Navbar, Form)

Membuat layout web sederhana menggunakan Bootstrap

## 🚀 1. Setup Bootstrap

Menyertakan CSS dan JS Bootstrap menggunakan CDN
```
 <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
```
🧱 2. Latihan & Implementasi Bootstrap
a. Container

Bootstrap menyediakan ```.container``` dan ```.container-fluid``` untuk pengaturan layout.

b. Grid System (12 kolom)

Mengatur layout menjadi responsif menggunakan kelas:

- ```.row```

- ```.col```

- ```.col-md-```

## 📸 Screenshot 

Contoh screenshot halaman refactor Bootstrap

## 📝 Kode Lengkap Refactor Layout Praktikum 4

File: ```index.html```

### 🧩 4. Refactor Form Praktikum 5 Menggunakan Bootstrap

Semua input form diubah menggunakan:

- ```.form-control```

- ```.form-label```

- ```.btn```

- ```.mb-3```

Tujuannya membuat form lebih rapi dan konsisten.

## Screenshot
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Form Praktikum 5 - Bootstrap</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
<div class="container mt-5">
    <h2 class="mb-4">Form Input (Bootstrap Version)</h2>
    <form>
        <div class="mb-3"><label class="form-label">Nama Lengkap</label><input type="text" class="form-control" placeholder="Masukkan nama Anda"></div>
        <div class="mb-3"><label class="form-label">Email</label><input type="email" class="form-control" placeholder="nama@example.com"></div>
        <div class="mb-3"><label class="form-label">Pesan</label><textarea class="form-control" rows="3"></textarea></div>
        <button class="btn btn-primary" type="submit">Kirim</button>
    </form>
</div>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```
## 📝 Kode Form Bootstrap

File: ```form.html```

### 🎨 5. Tugas: Membuat Halaman Portfolio Menggunakan Bootstrap

Portfolio terdiri dari:

🔹 Navbar
🔹 Section “Tentang Saya” (2 Kolom)

Kiri: foto dengan .img-fluid

Kanan: nama + deskripsi

🔹 Section “Portfolio Saya” (3 Card)

Setiap card berisi gambar + judul + deskripsi

## screenshot
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfolio Saya</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
<nav class="navbar navbar-expand-lg navbar-dark bg-primary">
    <div class="container">
        <a class="navbar-brand" href="#">Portfolio</a>
        <button class="navbar-toggler" data-bs-toggle="collapse" data-bs-target="#navbar">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbar">
            <ul class="navbar-nav ms-auto">
                <li class="nav-item"><a class="nav-link" href="#tentang">Tentang Saya</a></li>
                <li class="nav-item"><a class="nav-link" href="#portfolio">Portfolio</a></li>
            </ul>
        </div>
    </div>
</nav>

<div class="container mt-5" id="tentang">
    <div class="row align-items-center">
        <div class="col-md-4"><img src="https://via.placeholder.com/300" class="img-fluid rounded"></div>
        <div class="col-md-8"><h2>Pradya Muhamad Fatah</h2><p>Saya adalah mahasiswa Informatika.</p></div>
    </div>
</div>

<div class="container mt-5" id="portfolio">
    <h3 class="mb-4">Portfolio Saya</h3>
    <div class="row g-4">
        <div class="col-md-4"><div class="card"><img src="https://via.placeholder.com/350x200" class="card-img-top"><div class="card-body"><h5 class="card-title">Projek 1</h5><p class="card-text">Deskripsi projek pertama.</p></div></div></div>
        <div class="col-md-4"><div class="card"><img src="https://via.placeholder.com/350x200" class="card-img-top"><div class="card-body"><h5 class="card-title">Projek 2</h5><p class="card-text">Deskripsi projek kedua.</p></div></div></div>
        <div class="col-md-4"><div class="card"><img src="https://via.placeholder.com/350x200" class="card-img-top"><div class="card-body"><h5 class="card-title">Projek 3</h5><p class="card-text">Deskripsi projek ketiga.</p></div></div></div>
    </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```
📝 Kode Portfolio Lengkap

File:``` portfolio.html```
