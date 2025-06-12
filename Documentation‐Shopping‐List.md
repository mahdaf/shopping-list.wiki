# Shopping List App

## Deskripsi
Aplikasi **Shopping List** adalah aplikasi untuk daftar belanja agar pengguna dapat mengontrol dan mengatur aktivitas belanja harian.  
Aplikasi ini menerapkan operasi CRUD, di mana pengguna dapat:
- **C**reate (Membuat) barang baru ke dalam daftar  
- **R**ead (Membaca) daftar barang yang sudah dibuat  
- **U**pdate (Memperbarui) data barang  
- **D**elete (Menghapus) barang dari daftar  

Pada proyek ini, kami menggunakan pendekatan **DevOps** untuk proses build (CI/CD), deployment, dan monitoring aplikasi.

---

## Link Repository
[GitHub – mahdaf/shopping-list](https://github.com/mahdaf/shopping-list)

---

## Tools dan Software

### 1. Frontend
- **React.js**  
- **VS Code** (Code Editor)

### 2. Build & Testing (CI/CD)
- **GitHub Actions**  
- **SonarCloud**  
- **Jest**  
- **ESLint**

### 3. Deployment & Monitoring
- **Docker**  
- **Uptime Kuma**  
- **VPS** (Virtual Private Server)

### 4. Database & Authentication
- **Firebase Firestore**  
- **Firebase Authentication**

---

## Tentang React.js
React.js adalah library JavaScript untuk membangun antarmuka pengguna (UI).  
Kelebihan React.js:
1. **Komponen Reusable**  
   Memudahkan pengelolaan dan pengembangan UI yang kompleks dengan memecahnya menjadi komponen–komponen kecil.  
2. **Virtual DOM**  
   Meningkatkan performa dengan memperbarui hanya bagian DOM yang berubah.  
3. **Responsif**  
   Pengalaman pengguna yang lebih cepat dan interaktif.


---

## Tentang Visual Studio Code (VSCode)
Visual Studio Code (VSCode) adalah **text editor** gratis dari Microsoft untuk menulis dan mengedit kode.  
**Alasan pemilihan VSCode**:
1. **Ringan & Cepat** – Startup dan navigasi file yang responsif.  
2. **Multi-bahasa** – Dukungan untuk puluhan bahasa pemrograman.  
3. **Fitur Unggulan**:
   - **Auto-complete** (IntelliSense)  
   - **Debugging** terintegrasi  
   - **Integrasi Git** built-in  
   - **Ribuan ekstensi** untuk menambahkan fungsionalitas  

---

## Tentang GitHub Actions
GitHub Actions adalah platform **automasi workflow** milik GitHub yang berjalan berdasarkan event di repositori.  
**Fungsi dalam CI/CD**:
- **Otomatisasi Tes** – Menjalankan test suite setiap ada perubahan kode.  
- **Quality Gate** – Mendeteksi error dan regresi sejak tahap awal.  
- **Workflow-as-Code** – Definisi pipeline berbasis file YAML di repositori.  

---

## Tentang SonarCloud
SonarCloud adalah layanan **analisis kualitas kode** dan **keamanan** berbasis cloud.  
**Peran di pipeline CI/CD**:
- **Static Code Analysis** – Mendeteksi bug, duplikasi, dan code smells.  
- **Security Vulnerabilities** – Identifikasi kerentanan otomatis.  
- **Quality Gate** – Memblokir merge jika standar kode tidak terpenuhi.  

---

## Tentang ESLint
ESLint adalah tool **linting** untuk pemeriksaan **sintaksis** dan **standar kode** JavaScript/TypeScript.  
**Manfaat**:
- Menegakkan **konsistensi** gaya kode.  
- Mencegah **error** yang umum terlewat saat development.  
- **Integrasi CI** – Dijalan di pipeline untuk validasi sebelum merge.  

---

## Tentang Jest
Jest adalah **testing framework** JavaScript dari Facebook, populer di ekosistem React dan Node.js.  
**Fitur utama**:
1. **Unit & Integration Tests** – Runner dan assertion library terintegrasi.  
2. **Snapshot Testing** – Simpan dan bandingkan output UI/objek.  
3. **Mocking API** – Mudah membuat simulasi fungsi dan modul.  
4. **Code Coverage** – Laporan cakupan otomatis tanpa konfigurasi tambahan.  
5. **Paralel Execution** – Tes dijalankan di proses terpisah untuk kecepatan maksimum.  

![Kuma](https://upld.zone.id/uploads/zmiks6iq/kuma.webp)
---
*Dokumentasi ini mencakup keseluruhan proses pengembangan aplikasi Shopping List, mulai dari setup proyek, coding, hingga deployment dan monitoring.*
