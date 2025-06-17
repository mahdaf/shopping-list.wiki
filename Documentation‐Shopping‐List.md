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

**A. Pembaruan Sistem dan Instalasi Prasyarat**
Langkah pertama adalah memastikan sistem operasi VPS dalam kondisi terbaru dan memiliki paket-paket yang dibutuhkan untuk menambahkan repositori Docker. Setelah masuk ke VPS melalui SSH, jalankan perintah berikut:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common