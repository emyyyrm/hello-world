# Rancangan Pipeline CI/CD — Toko Online Sederhana

## Nama Proyek
**Toko Online Sederhana (PHP & MySQL)** — aplikasi katalog produk, keranjang belanja, dan checkout dasar.

## Trigger
* **Branch:** `main` (atau `master` jika branch utama menggunakan nama tersebut)
* **Event pemicu:** `push` dan `pull_request` ke branch utama

## Tahapan Pipeline

### 1. Source Control
* Mengelola kode sumber di repository GitHub (`hello-world`) dengan alur branch fitur lalu *merge* ke branch utama.
* Perintah / alat: `git status`, `git checkout -b`, `git commit`, `git push`, GitHub.

### 2. Build
* Menyiapkan dependensi aplikasi dan memverifikasi kelengkapan struktur file proyek sebelum dijalankan.
* Perintah / alat: `composer install` (jika memakai paket PHP) atau pengecekan sintaks file dengan `php -l`.

### 3. Test
* Menjalankan pengujian otomatis untuk memastikan fitur utama (koneksi database, katalog produk, dan logika keranjang) berjalan tanpa regresi.
* Perintah / alat: `php -l` dan `./vendor/bin/phpunit` (atau skrip pengujian unit/integrasi).

### 4. Security Scanning
* Memindai kerentanan pada dependensi pihak ketiga, *secret* yang tidak sengaja ter-commit, serta celah keamanan umum pada kode.
* Perintah / alat: `composer audit`, Gitleaks atau TruffleHog, dan GitHub Code Scanning / SonarLint.

### 5. Artifact Generation
* Mengemas hasil rilis aplikasi yang sudah lulus uji (tanpa file sementara atau kredensial lokal) menjadi paket arsip siap deploy.
* Perintah / alat: `tar -czf toko-online-artifact.tar.gz ...` atau GitHub Actions `upload-artifact`.

### 6. Deployment
* Mengirim dan mengaktifkan paket artefak terbaru ke lingkungan target (server staging/produksi atau runner lokal).
* Perintah / alat: `scp` / `rsync`, skrip deploy SSH, atau GitHub Actions self-hosted runner (`my-laptop`).
