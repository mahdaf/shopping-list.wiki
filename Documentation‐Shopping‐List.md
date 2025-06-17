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
- **Vite**  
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

<p align="center">
  <img src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEid0QPsjXkWu1NbHvWugsNZVU6X1c9KmzgZwdYyQD8WRQFMBVBl6QIcHQDzEkwmTVnLhSyiRguPk2IPokk192iT_NDQE2i_2rwRgbp2tYdlhVTYNu6tWD432Ud1QX5AHawRvQMfv5hBKdoBeSlhZF4y8pzCL_FxTyj41OArDOaYyY59Xunv3DTb8SUv/s522/ReactJS.png" alt="Logo React" 
width="200"
/>
</p>

React.js adalah library JavaScript untuk membangun antarmuka pengguna (UI).  
Kelebihan React.js:
1. **Komponen Reusable**  
   Memudahkan pengelolaan dan pengembangan UI yang kompleks dengan memecahnya menjadi komponen–komponen kecil.  
2. **Virtual DOM**  
   Meningkatkan performa dengan memperbarui hanya bagian DOM yang berubah.  
3. **Responsif**  
   Pengalaman pengguna yang lebih cepat dan interaktif.

Implementasi Kode : 
<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/kode-reactjs.webp" alt="Implementasi Kode React" 
width="800"
/>
</p>

Testing Run Lokal : 
<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/run-lokal-1.webp" alt="Run Lokal 1" 
width="800"
/>
</p>

<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/run-lokal-2.webp" alt="Run Lokal 2" 
width="800"
/>
</p>

---

## Tentang Vite

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/f/f1/Vitejs-logo.svg/1200px-Vitejs-logo.svg.png" alt="Logo Vite" 
width="200"
/>
</p>

Vite adalah sebuah build tool dan development server yang digunakan untuk pengembangan aplikasi front end modern. Vite bertanggung jawab dalam menjalankan server lokal selama proses pengembangan aplikasi (npm run dev), serta mengoptimalkan dan membundel semua file seperti JavaScript, CSS, dan gambar menjadi versi produksi yang siap untuk di-deploy (npm run build). Kami memilih menggunakan Vite karena proyek ini merupakan hasil forking dari repository publik yang telah menggunakan Vite sebagai tools utama dalam pengembangan front end. Dengan demikian, penggunaan Vite membantu menjaga kompatibilitas dan konsistensi dalam proses pengembangan, serta memanfaatkan keunggulan Vite dalam kecepatan dan efisiensi build.

Implementasi Kode : 
<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/screenshot-2025-06-17-211340.webp" alt="Implementasi Kode Vite" 
width="800"
/>
</p>

<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/screenshot-2025-06-17-211416.webp" alt="Run Code Vite" 
width="800"
/>
</p>

---


## Tentang Visual Studio Code (VSCode)

<p align="center">
  <img src="https://developer.valvesoftware.com/w/images/thumb/6/68/Vscode-logo.png/450px-Vscode-logo.png" alt="Logo VScode" 
width="200"
/>
</p>

Visual Studio Code (VSCode) adalah **text editor** gratis dari Microsoft untuk menulis dan mengedit kode.  
**Alasan pemilihan VSCode**:
1. **Ringan & Cepat** – Startup dan navigasi file yang responsif.  
2. **Multi-bahasa** – Dukungan untuk puluhan bahasa pemrograman.  
3. **Fitur Unggulan**:
   - **Auto-complete** (IntelliSense)  
   - **Debugging** terintegrasi  
   - **Integrasi Git** built-in  
   - **Ribuan ekstensi** untuk menambahkan fungsionalitas  

<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/kode-reactjs.webp" alt="Implementasi VScode" 
width="800"
/>
</p>


---

## Tentang GitHub Actions

<p align="center">
  <img src="https://miro.medium.com/v2/resize:fit:1400/1*7qk0-4XwCKWQO0GU5Hu39w.png" alt="Logo Github actions" 
width="200"
/>
</p>

GitHub Actions adalah platform **automasi workflow** milik GitHub yang berjalan berdasarkan event di repositori.  
**Fungsi dalam CI/CD**:
- **Otomatisasi Tes** – Menjalankan test suite setiap ada perubahan kode.  
- **Quality Gate** – Mendeteksi error dan regresi sejak tahap awal.  
- **Workflow-as-Code** – Definisi pipeline berbasis file YAML di repositori.  

<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/github-actions.webp" alt="Implementasi Github actions" 
width="800"
/>
</p>


---

## Tentang SonarCloud

<p align="center">
  <img src="https://miro.medium.com/v2/resize:fit:1200/0*0DxRdVyXV32BWxng.png" alt="Logo SonarCloud" 
width="200"
/>
</p>

SonarCloud adalah layanan **analisis kualitas kode** dan **keamanan** berbasis cloud.  
**Peran di pipeline CI/CD**:
- **Static Code Analysis** – Mendeteksi bug, duplikasi, dan code smells.  
- **Security Vulnerabilities** – Identifikasi kerentanan otomatis.  
- **Quality Gate** – Memblokir merge jika standar kode tidak terpenuhi.  

<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/sonarcube.webp" alt="SonarCube" 
width="800"
/>
</p>

<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/sonarcube-kode.webp" alt="SonarCube Kode" 
width="800"
/>
</p>


---

## Tentang ESLint

<p align="center">
  <img src="https://images.credly.com/images/e6eebd0c-6a17-4c06-b172-02ca9f6beb06/eslint.png" alt="Logo Eslint" 
width="200"
/>
</p>

ESLint adalah tool **linting** untuk pemeriksaan **sintaksis** dan **standar kode** JavaScript/TypeScript.  
**Manfaat**:
- Menegakkan **konsistensi** gaya kode.  
- Mencegah **error** yang umum terlewat saat development.  
- **Integrasi CI** – Dijalan di pipeline untuk validasi sebelum merge.  

<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/kode-lint.webp" alt="Eslint Kode" 
width="800"
/>
</p>

---

## Tentang Jest

<p align="center">
  <img src="https://miro.medium.com/v2/resize:fit:300/1*veOyRtKTPeoqC_VlWNUc5Q.png" alt="Logo Jest" 
width="200"
/>
</p>

Jest adalah **testing framework** JavaScript dari Facebook, populer di ekosistem React dan Node.js.  
**Fitur utama**:
1. **Unit & Integration Tests** – Runner dan assertion library terintegrasi.  
2. **Snapshot Testing** – Simpan dan bandingkan output UI/objek.  
3. **Mocking API** – Mudah membuat simulasi fungsi dan modul.  
4. **Code Coverage** – Laporan cakupan otomatis tanpa konfigurasi tambahan.  
5. **Paralel Execution** – Tes dijalankan di proses terpisah untuk kecepatan maksimum.  

<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/jest-testing.webp" alt="Jest Testing" 
width="800"
/>
</p>

<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/jest-kode.webp" alt="Jest Testing" 
width="800"
/>
</p>

---

## Tentang Docker

<p align="center">
  <img src="https://miro.medium.com/v2/resize:fit:1400/1*Op4kDY4K4d126AL8ohW4aw.png" alt="Logo Docker" 
width="200"
/>
</p>

Docker adalah platform **kontainerisasi** untuk menjalankan aplikasi beserta seluruh dependensinya dalam lingkungan terisolasi (container).  
**Manfaat di proyek ini**:
1. **Konsistensi Lingkungan** – Container berjalan sama di lokal, server, atau cloud.  
2. **Cepat & Ringan** – Tidak perlu konfigurasi ulang environment.  
3. **Isolasi** – Setiap container terpisah, mencegah konflik dependensi.  

<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/docker.webp" alt="Docker" 
width="800"
/>
</p>

<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/kode-docker.webp" alt="Docker Build" 
width="800"
/>
</p>


---

## Tentang Firebase Firestore

<p align="center">
  <img src="https://miro.medium.com/v2/resize:fit:936/1*knwCX-sPKW6ze1cq3FFoqA.png" alt="Logo Firebase Firestore" 
width="200"
/>
</p>

Firebase Firestore adalah database **NoSQL terkelola penuh** dari Google, ideal untuk aplikasi web dan mobile.  
**Fitur Utama**:
- **Dokumen & Koleksi** – Data disimpan dalam dokumen JSON dan dikelompokkan di koleksi, skema fleksibel tanpa migrasi.  
- **Sinkronisasi Real-time** – Perubahan data otomatis dipush ke semua klien.  
- **Mode Offline** – Baca/tulis data lokal, lalu sinkronisasi saat online.  
- **Kueri Kompleks** – Filter, urut, dan batasi hasil query.  
- **Replikasi Global** – Skalabilitas tinggi dan ketersediaan data.  
- **Security Rules** – Kontrol akses terintegrasi dengan Firebase Authentication.  

<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/firebase-firestore.webp" alt="Firebase Firestore" 
width="800"
/>
</p>


---

## Tentang Firebase Authentication

<p align="center">
  <img src="https://miro.medium.com/v2/resize:fit:401/1*gyY2rWWROFNuJu04e_dA8w.png" alt="Logo Firebase Auth" 
width="200"
/>
</p>

Firebase Authentication adalah layanan **autentikasi terkelola** dari Google untuk login di aplikasi web & mobile.  
**Metode Sign-in**:
- Email/Password  
- Nomor Telepon (SMS)  
- OAuth (Google, Facebook, Twitter, GitHub)  

**Keunggulan**:
- **Token JWT** – Verifikasi identitas di client & server.  
- **SDK Terintegrasi** – Mudah kontrol akses UI.  
- **Security Rules** – Atur izin baca/tulis di Firestore & Storage.  
- **Skalabilitas & Keamanan** – Google menangani penyimpanan kredensial dan proteksi. 

<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/firebase-authentication.webp" alt="Firebase Auth" 
width="800"
/>
</p>
 

---

## Tentang Uptime Kuma

<p align="center">
  <img src="https://static-00.iconduck.com/assets.00/uptime-kuma-icon-2048x1892-iigw6pmz.png" alt="Logo Uptime Kuma" 
width="200"
/>
</p>

Uptime Kuma adalah aplikasi **monitoring self-hosted** untuk memantau ketersediaan (uptime) dan waktu respons layanan.  
**Kemampuan**:
- **Beragam Pemeriksaan** – HTTP(S), TCP, ICMP ping, DNS, skrip kustom.  
- **Dashboard Real-time** – Grafik uptime dan latency historis.  
- **Notifikasi Otomatis** – Bot Telegram, email, dan lain-lain.  
- **Kontrol Penuh** – Data monitoring disimpan di server Anda, cocok untuk privasi dan kepatuhan.  

<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/uptime-kuma.webp" alt="Uptime Kuma" 
width="800"
/>
</p>

---

## Tentang VPS Niagahoster

<p align="center">
  <img src="https://dt2sdf0db8zob.cloudfront.net/wp-content/uploads/2018/08/niagahoster-logo.png" alt="VPS Niagahoster" 
width="200"
/>
</p>


VPS Niagahoster adalah layanan **Virtual Private Server** berbasis KVM dengan resource dedicated dan akses root penuh.  
**Fitur**:
- **vCPU, RAM, NVMe SSD** – Performa tinggi.  
- **Jaringan 1 Gbps** – Koneksi stabil.  
- **Backup & Snapshot** – Backup mingguan otomatis dan snapshot real-time.  
- **Keamanan** – Firewall & proteksi DDoS.  
- **Manajemen** – hPanel & terminal web, API publik untuk automasi.  
- **Pilihan Lokasi** – Data center di berbagai region.  

<p align="center">
  <img src="https://upld.zone.id/uploads/zmikf1iq/vps-niagahoster.webp" alt="VPS Niagahoster" 
width="800"
/>
</p>

---


*Dokumentasi ini mencakup keseluruhan proses pengembangan aplikasi Shopping List, mulai dari setup proyek, coding, hingga deployment dan monitoring.*
