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

# PROSES DAN LANGKAH - LANGKAH

Proses pengembangan dan deployment aplikasi Shopping List ini mengikuti serangkaian langkah yang sistematis. Proses ini diawali dengan melakukan forking dari repositori aplikasi publik, dilanjutkan dengan pengembangan di lingkungan lokal, hingga proses deployment otomatis menggunakan CI/CD.

## 1. Forking dari Repository Publik Github

Langkah pertama adalah membuat salinan (fork) dari repositori open source `https://github.com/MiguelLamas/react-todo` ke akun GitHub pribadi. Proses ini memungkinkan pengembang untuk dengan bebas bereksperimen dengan proyek tanpa memengaruhi repositori aslinya.

Langkah-langkah untuk melakukan forking adalah sebagai berikut:
1. Buka peramban web dan kunjungi alamat repositori: `https://github.com/MiguelLamas/react-todo`.
2. Masuk ke akun GitHub (`https://github.com/mahdaf/shopping-list`).
3. Di sudut kanan atas halaman repositori, klik tombol "Fork".
4. Jika tergabung dalam sebuah organisasi, GitHub akan menanyakan di mana ingin membuat fork dari repositori tersebut. Pilih dengan akun pribadi.
5. GitHub akan secara otomatis membuat salinan repositori tersebut di bawah akun. Setelah selesai, akan diarahkan ke halaman repositori baru (`https://github.com/mahdaf/shopping-list`).

## 2. Setup CI Pipeline di GitHub Actions

Setelah proses forking, langkah selanjutnya adalah melakukan pengaturan pipeline Continuous Integration (CI) menggunakan GitHub Actions. Pada proyek ini, pendekatan DevOps dimanfaatkan untuk proses build, CI/CD, hingga monitoring aplikasi. Pipeline CI/CD ini memiliki dua alur kerja utama yang diatur oleh GitHub Actions: satu untuk lingkungan staging dan satu lagi untuk lingkungan produksi.

### a. Pengaturan Alur Kerja Staging (staging.yml)

Alur kerja ini dinamai "Build and Check Code Quality for Staging" dan berfungsi sebagai gerbang kendali mutu otomatis. Tujuannya adalah untuk secara proaktif melindungi integritas branch staging dengan memastikan setiap kode yang masuk telah memenuhi standar kualitas, fungsionalitas, dan konsistensi.

* **Pemicu Alur Kerja:** Alur kerja ini diatur untuk berjalan secara otomatis setiap kali ada aktivitas push ke branch staging. Hal ini didefinisikan dalam file konfigurasi `.github/workflows/staging.yml`.

* **Pekerjaan (Jobs) yang Diatur:**
    * **Analisis Kualitas Kode (SonarQube):** Sebuah pekerjaan (job) bernama `SonarQube Analysis` dikonfigurasi untuk menganalisis kualitas kode secara statis. Langkah-langkahnya meliputi instalasi dependensi, menjalankan pengujian unit yang juga menghasilkan laporan cakupan kode (`test:coverage`), dan mengirimkan hasil analisis ke platform SonarQube.
        * Siapkan Proyek di SonarCloud: Buat sebuah proyek baru di situs web SonarCloud yang terhubung dengan repositori GitHub.
        * Dapatkan Token: Dari pengaturan proyek di SonarCloud, buat sebuah token keamanan. Token ini akan digunakan oleh GitHub Actions untuk otentikasi.
        * Simpan Token di GitHub Secrets: Buka pengaturan repositori di GitHub, navigasi ke "Secrets and variables" > "Actions". Tambahkan token dari SonarCloud sebagai secret baru. Berdasarkan dokumentasi, secret ini dinamai `SONAR_TOKEN`.
        * Atur Skrip di `package.json`: Pastikan ada skrip di dalam file `package.json` yang menjalankan tes dan menghasilkan laporan cakupan, misalnya: `"test:coverage": "jest --coverage"`.
        * Buat Job di File Workflow (`staging.yml`): Tambahkan pekerjaan (job) baru bernama `sonarqube` ke dalam file alur kerja (misalnya `staging.yml`) dengan langkah-langkah berikut:
            * Unduh kode dengan riwayat lengkap menggunakan `actions/checkout@v4` dan `fetch-depth: 0`.
            * Instal semua dependensi proyek dengan `npm install`.
            * Jalankan tes dan buat laporan cakupan dengan `npm run test:coverage`.
            * Gunakan `SonarSource/sonarqube-scan-action@v5` untuk memindai proyek dan mengirimkan hasilnya ke SonarCloud, dengan mengonfigurasi `SONAR_TOKEN` dari GitHub Secrets.

    * **Pemeriksaan Gaya Kode (Linting):** Sebuah pekerjaan bernama `lint` diatur untuk memastikan kode ditulis secara bersih dan konsisten. Pekerjaan ini akan menjalankan ESLint untuk memindai semua file JavaScript (`.js`) dan JSX (`.jsx`) di dalam proyek.
        * Instal ESLint: Tambahkan ESLint dan plugin-plugin yang relevan sebagai dependensi pengembangan (dev dependencies) di dalam file `package.json` proyek.
        * Buat File Konfigurasi: Buat file konfigurasi ESLint di direktori utama proyek (misalnya, `eslint.config.js`) untuk mendefinisikan aturan-aturan (rules) yang ingin diterapkan.
        * Buat Job di File Workflow (`.yml`): Tambahkan pekerjaan baru bernama `lint` ke dalam file alur kerja dengan langkah-langkah berikut:
            * Unduh kode menggunakan `actions/checkout@v4`.
            * Siapkan lingkungan Node.js dengan versi spesifik (misalnya, '20') menggunakan `actions/setup-node@v4` untuk konsistensi.
            * Instal semua dependensi dengan `npm install`.
            * Jalankan ESLint untuk memindai semua file yang relevan (misalnya `.js` dan `.jsx`) dengan perintah `npx eslint . --ext .js,.jsx`.

    * Meskipun Jest tidak memiliki pekerjaan (job) terpisah, eksekusinya merupakan langkah penting yang terintegrasi ke dalam alur kerja CI untuk validasi fungsionalitas. Jest adalah framework pengujian JavaScript yang digunakan untuk menulis dan menjalankan unit test.
        * Instal Jest: Pastikan Jest dan library pendukungnya (seperti `@testing-library/react`) sudah terinstal sebagai dependensi pengembangan di `package.json`.
        * Buat File Tes: Tulis file-file pengujian untuk komponen atau fungsi aplikasi dan letakkan di dalam struktur proyek (misalnya, file dengan akhiran `.test.js`).
        * Atur Skrip di `package.json`: Definisikan skrip untuk menjalankan tes, misalnya `"test": "jest"` dan `"test:coverage": "jest --coverage"`.
        * Buat Job di File Workflow (`.yml`): Tambahkan pekerjaan baru bernama `test` ke dalam file alur kerja, idealnya setelah pekerjaan `lint` selesai.
            * Definisikan ketergantungan pada pekerjaan `lint` dengan `needs: [lint]`.
            * Lakukan langkah-langkah persiapan seperti `checkout` kode, `setup-node`, dan `npm install`.
            * Jalankan tes dan sekaligus hasilkan laporan cakupan kode dengan perintah `npm run test:coverage`.
            * (Opsional tapi direkomendasikan) Gunakan `actions/upload-artifact@v4` untuk menyimpan folder `coverage/` yang berisi laporan tes. Ini memungkinkan laporan tersebut bisa diunduh dan dianalisis setelah alur kerja selesai.

## 3. Pengembangan Frontend dan Backend

Pengembangan Frontend untuk aplikasi Shopping List ini dibangun menggunakan React.js, sebuah library JavaScript. Proses pengembangan difokuskan untuk menciptakan pengalaman pengguna yang responsif dengan memanfaatkan konsep komponen yang dapat digunakan kembali (reusable components). Berikut adalah langkah-langkah utama dalam pengembangan frontend aplikasi ini:

### A. Pembangunan Antarmuka Berbasis Komponen

Antarmuka aplikasi dipecah menjadi beberapa komponen independen dan dapat digunakan kembali untuk membangun UI secara efisien. Berdasarkan dokumentasi, komponen-komponen utama yang dikembangkan adalah:

* **Login (`login.jsx`):** Sebuah komponen yang menyediakan antarmuka pengguna untuk autentikasi. Komponen ini menyertakan kolom untuk email dan kata sandi, memungkinkan pengguna yang sudah ada untuk masuk ke aplikasi menggunakan kredensial yang dikelola oleh Firebase Authentication.
* **Register (`register.jsx`):** Komponen ini menyajikan formulir untuk pendaftaran pengguna baru. Ini memungkinkan pengguna baru untuk membuat akun, yang kemudian disimpan dan dikelola melalui layanan Firebase Authentication.
* **Formulir Kustom (`CustomForm`):** Komponen yang digunakan untuk menambahkan barang baru ke dalam daftar belanja.
* **Formulir Edit (`EditForm`):** Komponen yang muncul saat pengguna ingin memperbarui detail barang yang sudah ada di dalam daftar.
* **Daftar Tugas (`TaskList`):** Komponen yang bertanggung jawab untuk menampilkan semua barang yang ada di dalam daftar belanja pengguna.
* **Pengalih Tema (`ThemeSwitcher`):** Komponen tambahan untuk mengubah tema tampilan aplikasi.
* **Filter Barang:** Menambahkan fungsi pencarian (search) agar pengguna dapat dengan mudah menyaring dan menemukan barang tertentu dalam daftar belanja mereka.
* **Upload Foto Barang:** Mengimplementasikan fitur untuk mengunggah gambar pada setiap item belanjaan, membuat tampilan daftar menjadi lebih visual dan informatif bagi pengguna.

### B. Manajemen State dan Logika Aplikasi

Logika utama dan pengelolaan data (state) aplikasi diatur di dalam komponen React, terutama menggunakan React Hooks.
* **`useState`:** Hook ini digunakan untuk mengelola state lokal di dalam komponen, seperti menyimpan data barang yang sedang diedit (`editedItem`), status mode edit (`isEditing`), dan input dari pengguna pada kolom pencarian (`searchQuery`).
* **Custom Hooks:** Sebuah custom hook bernama `useFirestoreCollection` dibuat untuk menangani semua logika interaksi dengan database Firebase Firestore. Hook ini menyediakan data barang (`items`) serta fungsi-fungsi untuk memanipulasi data tersebut.

### C. Implementasi Fungsi CRUD

Aplikasi ini menerapkan fungsionalitas CRUD (Create, Read, Update, Delete) secara penuh untuk mengelola daftar belanja.
* **Create:** Pengguna dapat menambahkan barang baru ke dalam daftar. Fungsi `addItem` yang disediakan oleh custom hook `useFirestoreCollection` digunakan untuk tujuan ini.
* **Read:** Aplikasi membaca dan menampilkan daftar barang belanja yang tersimpan di database.
* **Update:** Pengguna dapat memperbarui detail barang, seperti nama, harga, atau jumlah. Fungsi `updateItem` dari custom hook dipanggil saat pengguna menyimpan perubahan melalui `EditForm`.
* **Delete:** Pengguna dapat menghapus barang dari daftar belanja. Antarmuka menyediakan tombol hapus untuk setiap barang, yang akan memanggil fungsi `deleteItem`.

### D. Integrasi dengan Layanan Backend (Firebase)

Frontend aplikasi terhubung dengan layanan Firebase untuk fungsionalitas backend, database, dan autentikasi.
* **Autentikasi Pengguna:** Firebase Authentication digunakan untuk mengelola sistem login pengguna, khususnya menggunakan email dan kata sandi. Ini memastikan hanya pengguna yang terautentikasi yang dapat mengakses dan mengelola daftar belanjanya.
* **Database Real-time:** Cloud Firestore dimanfaatkan sebagai database NoSQL untuk menyimpan semua data daftar belanja. Firestore memungkinkan sinkronisasi data secara real-time, sehingga setiap perubahan data akan langsung ter-update di antarmuka pengguna.

## 4. Setup Containerization dan CD Pipeline

### Langkah 1: Konfigurasi Secrets di Repositori GitHub

Ini merupakan langkah paling penting. Alur kerja membutuhkan beberapa informasi rahasia (seperti kata sandi) untuk bisa berjalan. Secrets disimpan di GitHub Secrets. Buka repositori GitHub, lalu pergi ke `Settings` > `Secrets and variables` > `Actions`. Klik `New repository secret` untuk setiap secret di bawah ini:

**A. Kredensial Docker Hub**
* `DOCKER_USERNAME`: Isi dengan username Docker Hub.
* `DOCKER_PASSWORD`: Isi dengan kata sandi Docker Hub. (Untuk keamanan lebih, disarankan membuat dan menggunakan Access Token dari Docker Hub sebagai kata sandi).

**B. Kredensial Firebase**
Alur kerja yang tadi dilakukan menyuntikkan konfigurasi Firebase saat proses build. Setelah itu, perlu menambahkan semua secret ini:
* `VITE_FIREBASE_API_KEY`
* `VITE_FIREBASE_AUTH_DOMAIN`
* `VITE_FIREBASE_PROJECT_ID`
* `VITE_FIREBASE_STORAGE_BUCKET`
* `VITE_FIREBASE_MESSAGING_SENDER_ID`
* `VITE_FIREBASE_APP_ID`
* `VITE_FIREBASE_MEASUREMENT_ID`

Dapatkan semua nilai ini dari `Project settings` > `General` di konsol Firebase proyek, pada bagian `Your apps` > `SDK setup and configuration`.

**C. Kredensial Akses VPS Niagahoster**
Ini digunakan oleh `appleboy/ssh-action` untuk masuk ke server Niagahoster.
* `PRODUCTION_HOST`: Isi dengan alamat IP publik dari VPS Niagahoster.
* `PRODUCTION_USERNAME`: Isi dengan username untuk login ke VPS (misalnya, `root` atau nama pengguna lain yang gunakan).
* `PRODUCTION_PASSWORD`: Isi dengan kata sandi untuk pengguna di atas.

### Langkah 2: Instalasi Docker dan Konfigurasi VPS Niagahoster

Langkah ini mencakup seluruh proses persiapan server di VPS Niagahoster, mulai dari pembaruan sistem, instalasi Docker sesuai skrip yang diberikan, hingga konfigurasi izin dan firewall yang krusial agar GitHub Actions dapat melakukan deployment.

* **A. Pembaruan Sistem dan Instalasi Prasyarat**
    Langkah pertama adalah memastikan sistem operasi VPS dalam kondisi terbaru dan memiliki paket-paket yang dibutuhkan untuk menambahkan repositori Docker. Setelah masuk ke VPS melalui SSH, jalankan perintah berikut:
    ```bash
    sudo apt update && sudo apt upgrade -y
    sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
    ```
    Perintah ini akan memperbarui semua paket di server dan menginstal beberapa utilitas yang diperlukan untuk mengelola sumber perangkat lunak melalui HTTPS.

* **B. Menambahkan Repository Resmi Docker**
    Selanjutnya, GPG key resmi Docker perlu ditambahkan untuk verifikasi dan repositorinya didaftarkan ke dalam sistem. Ini memastikan versi Docker yang didapat adalah yang aman dan stabil. Jalankan perintah berikut di terminal VPS:
    ```bash
    curl -fsSL [https://download.docker.com/linux/ubuntu/gpg](https://download.docker.com/linux/ubuntu/gpg) | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
    ```
    ```bash
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] [https://download.docker.com/linux/ubuntu](https://download.docker.com/linux/ubuntu) $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
    ```

* **C. Instalasi Docker Engine**
    Setelah repositori ditambahkan, daftar paket perlu diperbarui lagi untuk kemudian menginstal Docker Engine. Jalankan perintah berikut:
    ```bash
    sudo apt update
    sudo apt install -y docker-ce docker-ce-cli containerd.io
    ```

* **D. Mengaktifkan dan Menjalankan Layanan Docker**
    Setelah instalasi selesai, layanan Docker perlu dipastikan berjalan dan akan otomatis aktif setiap kali VPS dinyalakan ulang. Jalankan perintah untuk mengaktifkan dan memulai Docker:
    ```bash
    sudo systemctl enable docker
    sudo systemctl start docker
    ```
    Verifikasi bahwa Docker sudah berjalan dengan baik dapat dilakukan menggunakan perintah:
    ```bash
    sudo systemctl status docker
    ```
    Pastikan statusnya menunjukkan `active (running)`.

* **E. Memberikan Izin Docker kepada Pengguna**
    Skrip GitHub Actions akan menjalankan perintah `docker` tanpa `sudo`. Oleh karena itu, pengguna yang ditentukan untuk login SSH di GitHub Actions (`${{ secrets.PRODUCTION_USERNAME }}`) harus ditambahkan ke grup `docker`. Variabel `$USER` perlu disesuaikan dengan username yang dimasukkan ke dalam secret `PRODUCTION_USERNAME` di GitHub.
    ```bash
    # Ganti $USER jika username di GitHub Secret berbeda dengan user yang sedang login
    sudo usermod -aG docker $USER
    ```
    **PENTING:** Setelah menjalankan perintah ini, sesi SSH harus ditutup dan dibuka kembali agar perubahan keanggotaan grup dapat diterapkan sepenuhnya.

* **F. Konfigurasi Firewall**
    Langkah terakhir yang wajib dilakukan adalah membuka port yang akan digunakan oleh aplikasi. Alur kerja CD akan menjalankan kontainer dengan `-p 8080:8080`, yang berarti port 8080 di VPS harus dapat diakses dari luar. Buka port 8080 pada firewall UFW:
    ```bash
    sudo ufw allow 8080/tcp
    sudo ufw reload
    ```
    Setelah semua langkah ini selesai, VPS Niagahoster akan sepenuhnya siap untuk menerima deployment otomatis dari alur kerja GitHub Actions.

### Langkah 3: Proses Eksekusi Alur Kerja dan Verifikasi Deployment

Setelah Langkah 1 (Konfigurasi GitHub) dan Langkah 2 (Konfigurasi VPS) selesai, sistem CI/CD kini sepenuhnya siap. Langkah ini menguraikan proses otomatis yang terjadi setiap kali ada pembaruan pada branch `main` dan bagaimana cara memverifikasi hasilnya.

* **A. Pemicuan Alur Kerja Otomatis**
    Proses dimulai ketika ada commit baru yang dikirim (push) ke branch `main`. Sesuai konfigurasi `on: push: branches: main`, GitHub Actions akan secara otomatis mendeteksi perubahan ini dan memulai eksekusi alur kerja "Build and Deploy".

* **B. Eksekusi Tugas `build-and-push`**
    Tugas pertama yang dijalankan oleh GitHub Actions adalah `build-and-push`. Dalam tugas ini, mesin virtual Ubuntu akan disiapkan untuk:
    1.  Mengunduh kode sumber terbaru dari branch `main`.
    2.  Melakukan otentikasi ke Docker Hub menggunakan kredensial yang tersimpan di GitHub Secrets.
    3.  Membangun Docker image dari `Dockerfile` proyek. Selama proses ini, semua kunci API dan konfigurasi Firebase disuntikkan secara aman sebagai `build-args`.
    4.  Memberi tag pada image yang berhasil dibuat sebagai `production` dan mengunggahnya ke repositori Docker Hub.

* **C. Eksekusi Tugas `deploy-production`**
    Setelah tugas `build-and-push` berhasil, tugas `deploy-production` akan dimulai. Kondisi `needs: build-and-push` dan `if: github.ref_name == 'main'` memastikan tugas ini hanya berjalan pada waktu yang tepat. Prosesnya adalah sebagai berikut:
    1.  **Koneksi ke VPS:** GitHub Actions menggunakan `appleboy/ssh-action` untuk membuka koneksi SSH yang aman ke VPS Niagahoster menggunakan host, username, dan password dari GitHub Secrets.
    2.  **Eksekusi Skrip Deployment:** Serangkaian perintah dieksekusi secara berurutan di dalam terminal VPS:
        * `docker pull ...` Server VPS mengunduh image `shopping-list:production` yang baru saja diunggah ke Docker Hub.
        * `docker stop shopping-list`: Kontainer aplikasi versi lama yang sedang berjalan akan dihentikan.
        * `docker rm shopping-list`: Kontainer lama yang sudah berhenti akan dihapus untuk memberikan jalan bagi versi baru.
        * `docker run ...`: Kontainer baru dijalankan dari image yang baru diunduh. Aplikasi akan berjalan di latar belakang (`-d`) dengan nama `shopping-list` dan dapat diakses melalui port 8080 (`-p 8080:8080`).

* **D. Verifikasi Akhir**
    Setelah alur kerja di GitHub Actions menunjukkan bahwa semua tugas telah selesai dengan sukses (berwarna hijau), verifikasi akhir dapat dilakukan.
    1.  **Verifikasi di VPS:** Masuk ke VPS melalui SSH dan jalankan perintah `docker ps`. Hasilnya harus menunjukkan kontainer dengan nama `shopping-list` dalam status `Up`, yang menandakan aplikasi baru sedang berjalan.
    2.  **Verifikasi di Browser:** Buka peramban web dan akses alamat `http://<IP_VPS>:8080`. Halaman yang ditampilkan seharusnya adalah versi terbaru dari aplikasi Shopping List.

## 5. Monitoring dan Maintenance

Setelah aplikasi berhasil di-deploy, langkah selanjutnya adalah memastikan aplikasi berjalan dengan andal dan dapat dipelihara dengan baik. Proses ini dibagi menjadi dua kegiatan utama: monitoring aktif untuk memantau kesehatan aplikasi, dan maintenance untuk pemeliharaan serta pembaruan.

### A. Monitoring

Monitoring dilakukan secara proaktif menggunakan Uptime Kuma dan panel kontrol dari penyedia VPS untuk memantau ketersediaan aplikasi dan kesehatan server. Untuk memantau ketersediaan aplikasi, Uptime Kuma diinstal dan dikonfigurasi pada server VPS. Proses ini melibatkan login ke server, menjalankan kontainer Docker, dan mengatur notifikasi ke Telegram.

1.  **Konfigurasi Monitoring Uptime dengan Uptime Kuma**
    Aplikasi monitoring self-hosted, Uptime Kuma, dijalankan di server untuk memantau ketersediaan (uptime) dan waktu respons aplikasi secara terus-menerus. Sebuah monitor diatur untuk melakukan pemeriksaan HTTP ke alamat aplikasi secara berkala (misalnya setiap 60 detik). Hasilnya ditampilkan dalam dasbor real-time yang menyajikan data historis dan metrik seperti waktu respons rata-rata dan persentase uptime.
    * **Instalasi Uptime Kuma di VPS**
        Langkah pertama adalah menginstal Uptime Kuma menggunakan Docker, yang memastikan proses instalasi yang bersih dan terisolasi.
        * a. **Login ke Server VPS:** Hubungkan ke server VPS menggunakan SSH (Secure Shell). Perintah yang digunakan umumnya adalah `ssh username@ip_address_server`.
        * b. **Jalankan Kontainer Docker:** Setelah berhasil login, jalankan perintah berikut untuk mengunduh dan memulai kontainer Uptime Kuma:
            ```bash
            docker run -d --restart=always -p 3001:3001 -v uptime-kuma:/app/data --name uptime-kuma louislam/uptime-kuma:1
            ```
        * c. Perintah ini akan menjalankan Uptime Kuma di latar belakang, memastikannya selalu aktif, dan membuat dasbornya dapat diakses melalui port 3001. Data konfigurasi akan tersimpan secara persisten di dalam volume Docker bernama `uptime-kuma`.

2.  **Pengaturan Notifikasi Gangguan**
    Uptime Kuma dikonfigurasi untuk mengirimkan notifikasi secara otomatis saat terdeteksi adanya gangguan atau downtime. Berdasarkan dokumentasi, notifikasi ini dikirimkan melalui bot Telegram, sehingga tim pengembang dapat segera mengambil tindakan yang diperlukan untuk mengatasi masalah.
    * **Konfigurasi Notifikasi Telegram**
        Agar tim dapat menerima notifikasi secara real-time saat terjadi gangguan, Uptime Kuma perlu dihubungkan dengan bot Telegram.
        * **Buat Bot Telegram:**
            * a. Buka aplikasi Telegram dan cari akun bernama `@BotFather`.
            * b. Mulai percakapan dan kirim perintah `/newbot`.
            * c. Ikuti instruksi untuk memberikan nama dan username untuk bot baru Anda.
            * d. Setelah selesai, BotFather akan memberikan sebuah Token API HΤΤΡ. Salin dan simpan token ini dengan aman.
        * **Dapatkan Chat ID:**
            * a. Cari bot baru yang telah Anda buat di Telegram dan kirimkan pesan apa pun kepadanya.
            * b. Buat sebuah grup baru di Telegram dan tambahkan bot tersebut sebagai anggota.
            * c. Cari bot bernama `@GetMyID_bot` atau sejenisnya, tambahkan ke grup, dan bot tersebut akan menampilkan Chat ID dari grup Anda. Salin ID ini.
        * **Hubungkan ke Uptime Kuma:**
            * a. Buka dasbor Uptime Kuma melalui peramban (`http://<ip_address_server>:3001`).
            * b. Navigasi ke `Settings` > `Notifications`.
            * c. Klik `Setup Notification` dan pilih `Telegram` sebagai tipe notifikasi.
            * d. Isi formulir dengan informasi berikut:
                * i. **Friendly Name:** Beri nama untuk notifikasi ini (misalnya, "Notif Tim DevOps").
                * ii. **Bot Token:** Masukkan Token API HTTP yang didapat dari BotFather.
                * iii. **Chat ID:** Masukkan Chat ID dari grup atau personal chat Anda.
            * e. Klik `Test` untuk memastikan konfigurasi sudah benar, lalu klik `Save`.

3.  **Pemantauan Kesehatan Server VPS**
    Selain monitoring aplikasi, kesehatan server juga dipantau langsung melalui panel manajemen VPS Niagahoster. Metrik-metrik dasar seperti penggunaan CPU, penggunaan memori (RAM), dan penggunaan penyimpanan (disk) dipantau dari dasbor ini untuk memastikan server berjalan dalam kondisi optimal.

### B. Maintenance

Kegiatan maintenance mencakup pencadangan data, pemulihan, dan proses pembaruan aplikasi yang dilakukan secara terstruktur.
1.  **Pencadangan dan Pemulihan Server**
    Untuk mengantisipasi kegagalan, penyedia VPS Niagahoster menyediakan fitur backup mingguan otomatis dan kemampuan untuk mengambil snapshot secara real-time. Fitur ini sangat penting untuk pemulihan data dan konfigurasi server jika terjadi masalah.
2.  **Pembaruan Aplikasi Melalui Pipeline CI/CD**
    Proses pembaruan atau perilisan versi baru aplikasi dilakukan secara otomatis melalui alur kerja produksi (`main.yml`). Ketika ada pembaruan kode yang digabungkan ke branch `main`, alur kerja ini akan secara otomatis:
    * Membangun image Docker baru yang berisi versi aplikasi terkini.
    * Terhubung ke server produksi melalui SSH.
    * Menghentikan dan menghapus kontainer aplikasi yang lama.
    * Menjalankan kontainer baru dari image yang telah diperbarui. Proses otomatis ini memastikan bahwa pembaruan aplikasi dapat dilakukan dengan cepat, konsisten, dan minim kesalahan.

---

Tentu, saya mengerti. Mohon maaf atas kesalahpahaman sebelumnya. Maksud Anda adalah agar teks penjelasan untuk setiap blok kode juga disertakan langsung di dalam format Markdown, bukan sebagai teks terpisah.

Berikut adalah format yang benar untuk keseluruhan bagian **"PENJELASAN PIPELINE"** yang menggabungkan blok kode dengan paragraf penjelasannya, siap untuk disalin-tempel ke wiki GitHub Anda.

```markdown
# PENJELASAN PIPELINE

[cite_start]Pada proyek pipeline CI/CD ini memiliki dua alur kerja utama yang diatur oleh GitHub Actions: satu untuk lingkungan staging dan satu lagi untuk lingkungan produksi (production). [cite: 510, 799] [cite_start]Masing-masing alur kerja ini memiliki pemicu dan serangkaian tugas (job) yang berbeda. [cite: 511, 800]

## Alur Kerja Staging (staging.yml)
[cite_start]Alur kerja "Build and Check Code Quality for Staging" merupakan sebuah fondasi krusial dalam siklus pengembangan aplikasi Shopping List ini, yang berfungsi sebagai gerbang kendali mutu otomatis. [cite: 223, 512, 801] [cite_start]Pengertian "gerbang kendali mutu" di sini adalah sebuah sistem yang secara otomatis akan memeriksa setiap perubahan kode yang dikirimkan ke branch staging, sebagaimana didefinisikan oleh pemicu `on: push` dalam file `.github/workflows/staging.yml`. [cite: 224, 513, 802] [cite_start]Fungsi utamanya adalah untuk secara proaktif melindungi integritas branch staging, yang sering kali menjadi cerminan dari versi yang akan dirilis ke produksi. [cite: 225, 514, 803] [cite_start]Dengan kata lain, sebelum sebuah kode bisa menyatu dengan branch ini, ia harus terlebih dahulu membuktikan bahwa ia memenuhi tiga pilar standar utama yaitu kualitas, fungsionalitas, dan konsistensi. [cite: 226, 515, 804] [cite_start]Standar kualitas diverifikasi melalui analisis kode mendalam oleh SonarQube untuk mendeteksi bug dan kerentanan, fungsionalitas dipastikan dengan menjalankan serangkaian pengujian unit otomatis (`npm test`) untuk menjamin tidak ada fitur yang rusak, dan konsistensi dijaga dengan memindai kode menggunakan ESLint untuk memastikan keseragaman gaya penulisan. [cite: 227, 516, 805] [cite_start]Dengan demikian, alur kerja ini secara sistematis mencegah kode yang belum teruji atau tidak standar untuk masuk ke lingkungan pra-produksi, memastikan bahwa branch staging selalu dalam kondisi stabil dan terverifikasi. [cite: 228, 229, 517, 518, 806, 807]

### 1. Pemicu Alur Kerja Staging
```yaml
name: Build and Check Code Quality for Staging
on:
  push:
    branches:
      - staging
```
[cite_start]Blok kode ini berfungsi sebagai pemicu utama untuk seluruh alur kerja (pipeline). [cite: 231, 520, 809] [cite_start]Bagian `name` memberikan nama "Build and Check Code Quality for Staging" yang akan muncul di antarmuka GitHub Actions. [cite: 231, 520, 809] [cite_start]Bagian `on` secara spesifik menginstruksikan agar alur kerja ini hanya berjalan ketika ada aktivitas `push` (pengiriman kode baru) ke branch yang bernama `staging`. [cite: 232, 521, 810] [cite_start]Ini memastikan bahwa setiap kode yang masuk ke staging akan secara otomatis melalui proses pengecekan kualitas. [cite: 233, 522, 811]

### 2. Job untuk Analisis Kualitas Kode dengan SonarQube
```yaml
jobs:
  sonarqube:
    name: SonarQube Analysis
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Install dependencies
        run: npm install
      - name: Run tests and coverage
        run: npm run test:coverage
      - name: Run SonarQube Scan
        uses: SonarSource/sonarqube-scan-action@v5
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```
[cite_start]Blok kode ini mendefinisikan sebuah tugas (job) bernama `Sonarqube Analysis` yang bertujuan untuk menganalisis kualitas kode secara mendalam menggunakan SonarQube. [cite: 236, 525, 814] [cite_start]Tugas ini berjalan di lingkungan Ubuntu dan dimulai dengan mengunduh seluruh riwayat kode (`fetch-depth: 0`) agar analisis lebih relevan. [cite: 237, 526, 815] [cite_start]Setelah itu, ia menginstal semua dependensi yang dibutuhkan proyek dengan `npm install`. [cite: 238, 527, 816] [cite_start]Langkah krusial berikutnya adalah menjalankan `npm run test:coverage`, yang tidak hanya mengeksekusi pengujian tetapi juga menghasilkan laporan cakupan kode (coverage report). [cite: 239, 528, 817] [cite_start]Terakhir, action dari SonarSource digunakan untuk memindai kode dan mengirimkan hasil analisis beserta laporan cakupan ke platform SonarQube, menggunakan `SONAR_TOKEN` yang tersimpan aman di GitHub Secrets untuk otentikasi. [cite: 240, 529, 818]

### 3. Job untuk Pemeriksaan Gaya Kode dengan Lint
```yaml
  lint:
    name: Linting
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
      - name: Install dependencies
        run: npm install
      - name: Run ESLint
        run: npx eslint . --ext .js,.jsx
      - name: Run Unit Test
        run: npm test
```
[cite_start]Blok kode ini mendefinisikan tugas `lint` yang berfungsi untuk memastikan kode yang ditulis bersih dan konsisten sesuai standar yang ditetapkan. [cite: 243, 532, 821] [cite_start]Tugas ini juga berjalan di lingkungan Ubuntu, menyiapkan Node.js versi 20 untuk konsistensi lingkungan eksekusi. [cite: 244, 533, 822] [cite_start]Setelah mengunduh kode dan menginstal dependensi, langkah utamanya adalah menjalankan perintah `npx eslint`. [cite: 245, 534, 823] [cite_start]Perintah ini akan memindai semua file JavaScript dan JSX di dalam proyek dan melaporkan setiap baris kode yang tidak sesuai dengan aturan yang telah didefinisikan dalam file `eslint.config.js`, sehingga membantu menjaga kualitas dan keterbacaan kode. [cite: 246, 535, 824]

### 4. Job untuk Pembangunan dan Publikasi Image Docker Staging
```yaml
  build-and-push:
    name: Docker Build and Push
    runs-on: ubuntu-latest
    needs: [sonarqube, lint]
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
      - name: Login to DockerHub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      - name: Build and push Docker image
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: ${{ secrets.DOCKER_USERNAME }}/shopping-list:staging
```
[cite_start]Blok kode ini mendefinisikan tugas `build-and-push`, yang merupakan tahap akhir dari alur kerja untuk staging. [cite: 249, 538, 827] [cite_start]Fungsinya adalah untuk mengemas aplikasi yang telah lolos semua pemeriksaan kualitas ke dalam sebuah Docker image yang siap pakai. [cite: 250, 539, 828] [cite_start]Bagian `needs: [sonarqube, lint]` adalah instruksi kritis yang memastikan tugas ini hanya akan berjalan jika dua tugas sebelumnya, `sonarqube` dan `lint`, telah berhasil diselesaikan, menjadikannya gerbang terakhir sebelum artefak dibuat. [cite: 251, 540, 829] [cite_start]Prosesnya dimulai dengan mengunduh kode, lalu menyiapkan lingkungan Docker Buildx. [cite: 252, 541, 830] [cite_start]Setelah itu, alur kerja akan melakukan login secara aman ke Docker Hub menggunakan kredensial yang disimpan dalam GitHub Secrets. [cite: 253, 542, 831] [cite_start]Langkah finalnya adalah menggunakan `docker/build-push-action` untuk membangun image dari `Dockerfile` di dalam proyek dan mengunggahnya ke Docker Hub dengan tag `staging`, yang secara efektif menciptakan versi aplikasi yang siap untuk di-deploy atau diuji lebih lanjut di lingkungan staging[cite: 254, 543, 832].

## Alur Kerja Produksi (main.yml)

[cite_start]Alur kerja "Build and Deploy" adalah pipeline otomatisasi yang dirancang khusus untuk proses rilis aplikasi Shopping List ke lingkungan produksi. [cite: 255, 544, 833] [cite_start]Berbeda dengan staging yang berfungsi sebagai gerbang kualitas, alur kerja ini berfungsi sebagai jembatan akhir antara kode yang telah terverifikasi dan pengguna akhir. [cite: 256, 545, 834] [cite_start]Pemicunya adalah aksi `push` ke branch `main`, yang merupakan sinyal bahwa sebuah versi baru telah siap untuk diluncurkan. [cite: 257, 546, 835] [cite_start]Fungsi utamanya adalah untuk mengotomatiskan seluruh proses deployment secara aman dan konsisten, dimulai dari pembuatan paket aplikasi hingga menjalankannya di server produksi. [cite: 258, 547, 836] [cite_start]Proses ini terbagi menjadi dua tahap berurutan: pertama, tugas `build-and-push` akan membuat sebuah Docker image yang spesifik untuk produksi. [cite: 259, 548, 837] [cite_start]Selama proses ini, kredensial dan variabel lingkungan yang sensitif seperti kunci API Firebase disuntikkan secara aman melalui `build-args` dari GitHub Secrets, dan image yang dihasilkan diberi tag `production`. [cite: 260, 549, 838] [cite_start]Setelah image produksi berhasil dibuat dan diunggah ke Docker Hub, tugas kedua yaitu `deploy-production` akan berjalan. [cite: 261, 550, 839] [cite_start]Tugas ini akan terhubung ke server produksi melalui SSH, lalu secara sistematis menarik image baru, menghentikan dan menghapus kontainer aplikasi yang lama, dan terakhir menjalankan kontainer baru. [cite: 262, 551, 840] [cite_start]Dengan demikian, alur kerja ini memastikan proses rilis yang cepat, andal, dan minim kesalahan manusia, mengubah penggabungan kode ke branch `main` menjadi langkah final untuk mengirimkan pembaruan kepada pengguna. [cite: 263, 552, 841]

### 1. Pemicu Alur Kerja Produksi
```yaml
name: Build and Deploy
on:
  push:
    branches:
      - main
```
[cite_start]Blok kode ini merupakan bagian inisiasi yang mendefinisikan identitas dan pemicu untuk alur kerja produksi aplikasi Shopping List. [cite: 265, 554, 843] [cite_start]Atribut `name` memberinya label nama "Build and Deploy", yang secara jelas mengkomunikasikan fungsinya di antarmuka GitHub Actions. [cite: 265, 554, 843] [cite_start]Bagian terpenting adalah `on`, yang menetapkan kondisi kapan alur kerja ini akan dijalankan. [cite: 266, 555, 844] [cite_start]Secara spesifik, `push: branches: - main` menginstruksikan bahwa pipeline ini akan terpicu secara otomatis hanya ketika ada aktivitas `push`, seperti penggabungan (merge) kode baru, ke branch `main`. [cite: 267, 556, 845] [cite_start]Ini adalah praktik fundamental dalam CI/CD yang menandakan bahwa branch `main` adalah sumber kebenaran (source of truth) untuk versi produksi, dan setiap pembaruan padanya secara otomatis memulai proses untuk membangun dan merilis aplikasi ke pengguna akhir. [cite: 268, 557, 846]

### 2. Tahap Persiapan dan Otentikasi Build Produksi
```yaml
jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
```
[cite_start]Blok kode ini mendefinisikan tugas (job) pertama dalam alur kerja produksi, yaitu `build-and-push`, yang berfungsi untuk mempersiapkan dan mengotentikasi lingkungan sebelum proses pembuatan Docker image `.github/workflows/main.yml`. [cite: 271, 560, 849] [cite_start]Tugas ini dieksekusi di mesin virtual Ubuntu dan diawali dengan langkah `Checkout code` untuk mengunduh kode sumber terbaru dari branch `main`. [cite: 272, 561, 850] [cite_start]Setelah kode tersedia, langkah `Set up Docker Buildx` menyiapkan engine Docker dengan fungsionalitas tambahan untuk proses build yang lebih efisien. [cite: 273, 562, 851] [cite_start]Langkah krusial berikutnya adalah `Login to Docker Hub`, di mana alur kerja secara aman melakukan otentikasi ke registri Docker Hub menggunakan nama pengguna dan kata sandi yang disimpan sebagai rahasia (secrets) di GitHub `.github/workflows/main.yml`. [cite: 274, 563, 852] [cite_start]Proses ini memastikan bahwa setelah image selesai dibuat, pipeline memiliki izin yang diperlukan untuk mengunggahnya ke repositori Docker Hub yang dituju. [cite: 275, 564, 853]

### 3. Tahap Pembangunan dan Publikasi Image Docker Produksi
```yaml
      - name: Build and push Docker image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ secrets.DOCKER_USERNAME }}/shopping-list:${{ github.ref_name == 'main' && 'production' || 'staging' }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          build-args: |
            VITE_FIREBASE_API_KEY=${{ secrets.VITE_FIREBASE_API_KEY }}
            VITE_FIREBASE_AUTH_DOMAIN=${{ secrets.VITE_FIREBASE_AUTH_DOMAIN }}
            VITE_FIREBASE_PROJECT_ID=${{ secrets.VITE_FIREBASE_PROJECT_ID }}
            VITE_FIREBASE_STORAGE_BUCKET=${{ secrets.VITE_FIREBASE_STORAGE_BUCKET }}
            VITE_FIREBASE_MESSAGING_SENDER_ID=${{ secrets.VITE_FIREBASE_MESSAGING_SENDER_ID }}
            VITE_FIREBASE_APP_ID=${{ secrets.VITE_FIREBASE_APP_ID }}
            VITE_FIREBASE_MEASUREMENT_ID=${{ secrets.VITE_FIREBASE_MEASUREMENT_ID }}
```
[cite_start]Blok kode ini adalah inti dari tugas `build-and-push`, di mana ia secara langsung bertanggung jawab untuk membangun dan mempublikasikan Docker image. [cite: 278, 567, 856] [cite_start]Langkah ini menggunakan action `docker/build-push-action` yang sangat kuat, yang dikonfigurasi dengan beberapa parameter penting. [cite: 279, 568, 857] [cite_start]`context: .` memberi tahu Docker untuk menggunakan direktori saat ini sebagai konteks build, dan `push: true` menginstruksikannya untuk langsung mengunggah image ke Docker Hub setelah berhasil dibuat `.github/workflows/main.yml`. [cite: 280, 569, 858] [cite_start]Bagian `tags` secara dinamis memberi nama pada image sebagai `.../shopping-list:production` karena alur kerja ini berjalan pada branch `main`. [cite: 281, 570, 859] [cite_start]Penggunaan `cache-from` dan `cache-to` adalah sebuah optimisasi yang cerdas, di mana ia memanfaatkan cache dari GitHub Actions untuk menyimpan lapisan-lapisan image agar proses build di masa mendatang bisa berjalan lebih cepat. [cite: 282, 571, 860] [cite_start]Fungsi yang paling krusial di sini adalah `build-args`, yang secara aman menyuntikkan semua kredensial Firebase (seperti `VITE_FIREBASE_API_KEY`) ke dalam aplikasi pada saat proses build. [cite: 283, 572, 861] [cite_start]Nilai-nilai ini diambil dari GitHub Secrets, sebuah praktik keamanan yang sangat baik karena mencegah kredensial sensitif terekspos langsung di dalam kode sumber `.github/workflows/main.yml`. [cite: 284, 573, 862]

### 4. Tugas Deployment Aplikasi ke Server Produksi
```yaml
  deploy-production:
    needs: build-and-push
    if: github.ref_name == 'main'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Production
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.PRODUCTION_HOST }}
          username: ${{ secrets.PRODUCTION_USERNAME }}
          password: ${{ secrets.PRODUCTION_PASSWORD }}
          port: 22
          script: |
            docker pull ${{ secrets.DOCKER_USERNAME }}/shopping-list:production
            docker stop shopping-list || true
            docker rm shopping-list || true
            docker run -d --name shopping-list -p 8080:8080 ${{ secrets.DOCKER_USERNAME }}/shopping-list:production
```
[cite_start]Blok kode ini mendefinisikan tugas `deploy-production`, yang merupakan langkah final dan paling krusial dalam alur kerja untuk merilis aplikasi ke server yang dapat diakses oleh pengguna. [cite: 286, 575, 864] [cite_start]Tugas ini memiliki dua kondisi penting: `needs: build-and-push` memastikan bahwa proses deployment hanya akan dimulai setelah Docker image produksi berhasil dibuat, dan `if: github.ref_name == 'main'` berfungsi sebagai pengaman untuk menjamin bahwa deployment hanya terjadi jika ada perubahan pada branch `main` `.github/workflows/main.yml`. [cite: 287, 576, 865] [cite_start]Fungsi utamanya adalah menggunakan action `appleboy/ssh-action` untuk membuka koneksi SSH yang aman ke server produksi, menggunakan kredensial (seperti host, username, dan password) yang disimpan dengan aman di GitHub Secrets. [cite: 288, 577, 866] [cite_start]Setelah terhubung, serangkaian perintah di dalam `script` dieksekusi secara berurutan di server: pertama, ia mengunduh (pull) image `production` terbaru dari Docker Hub, kemudian menghentikan dan menghapus kontainer lama yang bernama `shopping-list`, dan terakhir menjalankan kontainer baru dari image yang telah diperbarui, memastikan versi aplikasi terbaru berjalan dan dapat diakses oleh pengguna `.github/workflows/main.yml`. [cite: 289, 578, 867]
```
