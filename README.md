# **PRODUCT REQUIREMENTS DOCUMENT (PRD) — PROJECT PRD ONLY**

## **Fitur: Penampil & Pengelola Dokumen Lampiran Regulasi PDF Terintegrasi pada Aplikasi OSS Indonesia**

**Versi:** 1.1.0 (PRD Only Edition)  
**Status:** Verified & Deployed  
**Jenis Produk:** Fitur aplikasi layanan perizinan berusaha secara elektronik (Mobile Application — OSS Indonesia)  
**Penyusun:** Nifail Eka Nafie (`202310370311344`) — Rekayasa Interaksi C

---

## 🔗 Navigasi Cepat & Kelengkapan Kriteria Penilaian Akhir (Poin 3.1 – 3.4)

| Komponen Wajib | Tautan / Lokasi di Repositori Ini |
| :--- | :--- |
| **3.1 PRD dalam bentuk `README.md`** | Dokumen ini (`README.md`) & salinan [PRD.md](./PRD.md) / [PRD.txt](./PRD.txt) |
| **3.2 `CHANGELOG.md`** | [CHANGELOG.md](./CHANGELOG.md) & [Semantic.txt](./Semantic.txt) |
| **3.3 Project Source Code (`oss-mobile/`)** | Folder [`oss-mobile/`](./oss-mobile/) (React 18 + Vite 6) |
| **3.4 Link Website Live (GitHub Pages)** | 🌐 **https://nifailekanafie.github.io/StudyCasePRD-OSS-Indonesia/** |
| **Pembanding — Repo 2 (PRD + UX Skill)** | https://github.com/NifailEkaNafie/StudyCasePRD-OSS-Indonesia-PRD-SKILL |

---

## **1\. Product Overview**

### **1.1 Latar Belakang**

Pelaku usaha yang mengurus Nomor Induk Berusaha (NIB) dan perizinan berusaha berbasis risiko melalui aplikasi mobile **OSS Indonesia (Online Single Submission)** sangat membutuhkan akses terhadap informasi regulasi resmi untuk memahami standar kegiatan usaha, kode KBLI, serta persyaratan hukum yang berlaku.

Namun, berdasarkan hasil observasi dan wawancara pengguna pada **Worksheet 1 hingga Worksheet 8**, ditemukan kendala kritis pada halaman **Detail Regulasi** (seperti pada *Peraturan Menteri Energi dan Sumber Daya Mineral Republik Indonesia Nomor 5 Tahun 2021*). Ketika pengguna memilih salah satu berkas lampiran regulasi berformat PDF, sistem mengalami kegagalan teknis dengan menampilkan pesan **`Terjadi Kesalahan: 403 : Authentication failed`** sehingga dokumen tidak dapat dibuka maupun dibaca.

Kondisi tersebut menyebabkan pelaku usaha kehilangan akses terhadap informasi persyaratan perizinan yang terdapat di dalam dokumen lampiran, merasa bingung karena pesan kesalahan menggunakan istilah teknis yang tidak menjelaskan solusi, serta terhambat dalam melanjutkan proses pengurusan legalitas usahanya secara mandiri.

Untuk mengatasi permasalahan tersebut, dikembangkan fitur **Penampil & Pengelola Dokumen Lampiran Regulasi PDF Terintegrasi** yang memungkinkan pengguna mengenali identitas dan format dokumen secara jelas, membuka serta membaca lampiran PDF langsung di dalam aplikasi (*In-App PDF Viewer*), memperoleh alternatif unduh atau pembukaan melalui aplikasi pembaca PDF lain, serta mendapatkan pesan kesalahan yang mudah dipahami beserta tombol pemulihan (*Coba Lagi*) ketika terjadi gangguan akses.

### **1.2 Product Vision**

Menyediakan satu pengalaman akses dan pembacaan dokumen lampiran regulasi berformat PDF yang andal, jelas, dan memiliki mekanisme pemulihan kendala (*error recovery*) yang mudah dipahami agar pelaku usaha dapat mempelajari persyaratan hukum perizinan berusaha secara mandiri tanpa hambatan.

### **1.3 Target Pengguna**

Pelaku usaha mandiri (termasuk pelaku UMKM dan mahasiswa wirausaha) yang menggunakan aplikasi mobile OSS Indonesia untuk mencari informasi regulasi dan mengurus perizinan berusaha (NIB) secara elektronik.

---

## **2\. User Problem**

Berdasarkan hasil observasi (*UX Detective*), wawancara pengguna (*User Interview* U1–U5), pemetaan empati (*Empathy Map*), dan *User Journey Map* pada **Worksheet 1–7**, ditemukan permasalahan utama:

1. Lampiran dokumen regulasi berformat PDF pada halaman detail regulasi tidak dapat dibuka dan hanya menampilkan pesan error teknis (`403 : Authentication failed`).  
2. Pengguna tidak dapat membaca rincian persyaratan perizinan dan standar KBLI yang tersimpan di dalam dokumen lampiran PDF tersebut (Responden **U5**: *"Aku mencoba membuka lampiran dokumen yang formatnya PDF ... kendalanya, lampiran PDF tersebut tidak bisa dibuka."*).  
3. Tidak tersedia pilihan alternatif yang jelas untuk mengunduh dokumen atau membukanya melalui aplikasi pembaca PDF lain ketika penampil internal mengalami kegagalan.  
4. Pesan kesalahan yang muncul menggunakan istilah teknis yang sulit dipahami pengguna awam dan tidak memberikan panduan tindakan selanjutnya.  
5. Informasi identitas nama dokumen, ukuran berkas, dan format file (`PDF`) pada daftar lampiran belum ditampilkan secara jelas sebelum pengguna memilih dokumen.

### **Problem Statement**

Pelaku usaha yang menggunakan aplikasi OSS Indonesia untuk mengakses layanan perizinan berusaha secara mandiri membutuhkan akses terhadap informasi regulasi yang tersedia pada aplikasi, tetapi mengalami hambatan ketika file lampiran regulasi berformat PDF tidak dapat dibuka atau ditampilkan setelah dipilih pada halaman detail regulasi, sehingga pengguna tidak dapat memperoleh informasi yang terdapat dalam dokumen dan proses pencarian maupun pemahaman informasi regulasi menjadi terganggu.

---

## **3\. User Persona**

**Nama:** Yuda (nama samaran)  
**Usia:** 21 tahun  
**Pekerjaan:** Mahasiswa yang buka usaha di rumah

### **Karakteristik**

* Mengakses layanan OSS Indonesia melalui aplikasi mobile di ponsel pintar dan laptop di sela-sela mengelola operasional usaha.  
* Berdedikasi melegalkan izin usahanya (NIB) secara resmi dan mandiri demi memangkas birokrasi serta biaya.  
* Memiliki keterbatasan waktu luang dan pemahaman teknis terkait istilah sistem maupun regulasi hukum.  
* Mengandalkan dokumen lampiran regulasi di halaman detail regulasi untuk mencocokkan kode KBLI dan persyaratan teknis usaha.

### **Goals**

* Menyelesaikan penerbitan Nomor Induk Berusaha (NIB) secara mandiri, cepat, dan sesuai ketentuan hukum.  
* Membaca dan memahami dokumen regulasi resmi secara lengkap melalui berkas lampiran PDF yang tersedia di aplikasi.  
* Memperoleh kepastian legalitas hukum bagi usaha yang dirintis agar dapat mengakses fasilitas pembiayaan dan kemitraan resmi secara aman.

### **Pain Points**

* Berkas lampiran PDF regulasi tidak dapat terbuka sama sekali sehingga kehilangan informasi penting mengenai syarat perizinan.  
* Merasa tidak berdaya (*helpless*), bingung, dan jengkel ketika menekan tautan lampiran PDF berulang kali namun terus gagal terbuka.  
* Tidak mendapatkan petunjuk pemulihan atau alternatif unduh dokumen yang jelas ketika sistem mengalami kendala.

---

## **4\. Product Goals**

Produk memiliki tujuan sebagai berikut:

1. Memastikan pengguna dapat membuka dan membaca lampiran regulasi berformat PDF secara langsung pada halaman detail regulasi (**UX-01 / Prioritas P1**).  
2. Menyediakan alternatif akses bagi pengguna untuk mengunduh dokumen PDF atau membukanya melalui aplikasi pembaca PDF lain di perangkat (**UX-02 / Prioritas P2**).  
3. Menampilkan pesan kesalahan dengan bahasa sederhana yang mudah dipahami serta pilihan tindakan pemulihan ketika dokumen gagal dibuka (**UX-03 / Prioritas P2**).  
4. Memungkinkan pengguna mencoba kembali membuka lampiran PDF langsung dari halaman detail regulasi tanpa mengulangi pencarian dari awal (**UX-03 / Prioritas P2**).  
5. Menampilkan informasi nama dokumen, ukuran berkas, dan format file (`PDF`) secara jelas sebelum pengguna membuka lampiran regulasi (**UX-04 / Prioritas P3**).

### **Success Metrics**

| Indikator | Target Awal |
| :---- | :---- |
| Peserta pengujian dapat membuka dan membaca dokumen lampiran PDF secara langsung tanpa bantuan (**UX-01**) | Minimal 4 dari 5 peserta (≥ 80%) |
| Peserta pengujian dapat menemukan dan menggunakan pilihan unduh / alternatif akses dokumen tanpa bantuan (**UX-02**) | Minimal 4 dari 5 peserta (≥ 80%) |
| Peserta pengujian dapat memahami pesan kesalahan saat PDF gagal dibuka dan menentukan tindakan selanjutnya (**UX-03**) | Minimal 4 dari 5 peserta (≥ 80%) |
| Peserta pengujian dapat mengidentifikasi dokumen yang tepat berdasarkan nama dan format file tanpa bantuan (**UX-04**) | Minimal 4 dari 5 peserta (≥ 80%) |

---

## **5\. Functional Requirements**

* **FR-01 (`UX-01` — Prioritas 1): Penampil Dokumen PDF Terintegrasi (*In-App PDF Viewer*)** — Membuka dan menampilkan isi dokumen lampiran PDF langsung di dalam aplikasi lengkap dengan navigasi halaman, pencarian kata kunci, pengaturan *zoom*, dan tombol kembali tanpa kehilangan konteks.
* **FR-02 (`UX-02` — Prioritas 2): Alternatif Unduh & Akses Pembaca PDF Eksternal** — Menyediakan tombol **Unduh** langsung pada kartu lampiran, di dalam *viewer*, dan pada modal error, opsi **Buka di Aplikasi Pembaca PDF Lain**, notifikasi *feedback* unduhan, serta opsi membaca ringkasan inti persyaratan.
* **FR-03 (`UX-03` — Prioritas 2): Pesan Kesalahan & Mekanisme Pemulihan (*Error Recovery*)** — Mengganti error teknis `403 : Authentication failed` dengan bahasa Indonesia sederhana beserta tombol **Coba Lagi** (tanpa mengulang pencarian dari awal) dan **Unduh Dokumen PDF**.
* **FR-04 (`UX-04` — Prioritas 3): Identitas Nama & Format Dokumen Lampiran** — Menampilkan nama resmi dokumen, nama file `.pdf`, label/badge format **`PDF`**, ukuran berkas, dan jumlah halaman sebelum dokumen dibuka.
* **FR-05: Daftar & Detail Informasi Regulasi Perizinan** — Menyediakan halaman daftar regulasi, halaman detail regulasi (Judul, Nomor Peraturan, Sektor/KBLI, Tanggal Pengundangan), filter kata kunci, serta *Simulator Panel* (Mode Normal vs Error 403).

---

## **6\. Non-Functional Requirements**

* **NFR-01 (Performance):** Halaman detail regulasi dan daftar lampiran dimuat cepat (< 1 detik) dan aksi *Coba Lagi* tidak memuat ulang keseluruhan aplikasi.
* **NFR-02 (Usability):** Antarmuka mudah dipahami oleh pelaku usaha mandiri dengan pesan kesalahan solutif (*Nielsen's Heuristic #9*).
* **NFR-03 (Responsive):** Tata letak bingkai mobile OSS Indonesia yang nyaman diakses melalui smartphone maupun browser desktop.
* **NFR-04 (Reliability):** Selalu menyediakan jalur alternatif akses (unduh, pembaca eksternal, cache sesi) tanpa layar kosong (*dead-end UI*).
* **NFR-05 (Security):** Lampiran regulasi publik dapat diakses tanpa hambatan error autentikasi `403` dengan nama dan format berkas `.pdf` yang utuh.

---

## **7\. Business Rules**

1. Setiap regulasi wajib memiliki judul peraturan, nomor peraturan, tanggal pengundangan, dan minimal satu berkas lampiran resmi.  
2. Setiap lampiran wajib mencantumkan identitas nama dokumen, ukuran berkas, dan label format file (`PDF`).  
3. Lampiran regulasi publik dapat dibuka dan diunduh tanpa dihalangi error autentikasi `403`.  
4. Apabila penampil PDF gagal memuat dokumen, sistem wajib otomatis menampilkan dialog pemulihan kendala (*Error Recovery Modal*).  
5. Dialog pemulihan wajib menyediakan minimal tombol **Coba Lagi** dan **Unduh PDF**.  
6. Aksi **Coba Lagi** dieksekusi langsung pada dokumen terkait tanpa mengembalikan pengguna ke halaman awal.  
7. Dokumen yang telah dibuka/diunduh dicatat pada cache sesi agar mudah diakses ulang.  
8. Prioritas fitur mengikuti matriks **Worksheet 8**: **P1 (`UX-01`)** → **P2 (`UX-02` & `UX-03`)** → **P3 (`UX-04`)**.

---

## **8\. User Stories**

* **US-01 (`UX-01` — P1):** Sebagai pengguna aplikasi OSS Indonesia yang membutuhkan informasi regulasi, saya ingin membuka lampiran PDF secara langsung dari halaman detail regulasi agar saya dapat membaca informasi yang dibutuhkan untuk memahami persyaratan perizinan usaha.
* **US-02 (`UX-02` — P2):** Sebagai pengguna aplikasi OSS Indonesia, saya ingin mengunduh dokumen PDF atau membukanya melalui aplikasi pembaca PDF lain ketika dokumen tidak dapat ditampilkan secara langsung agar saya tetap dapat memperoleh informasi regulasi yang dibutuhkan.
* **US-03 (`UX-03` — P2):** Sebagai pengguna aplikasi OSS Indonesia, saya ingin mendapatkan pesan yang jelas ketika lampiran PDF gagal dibuka agar saya dapat memahami kendala yang terjadi dan mengetahui tindakan selanjutnya.
* **US-04 (`UX-03` — P2):** Sebagai pengguna aplikasi OSS Indonesia, saya ingin mencoba kembali membuka lampiran PDF dari halaman detail regulasi agar saya tidak perlu mengulangi proses pencarian dokumen dari awal.
* **US-05 (`UX-04` — P3):** Sebagai pengguna aplikasi OSS Indonesia, saya ingin melihat nama dan format dokumen pada bagian lampiran regulasi agar saya dapat mengenali dokumen yang sesuai sebelum membukanya.

---

## **9\. Scope**

* **In Scope:** Beranda OSS Indonesia, Daftar Regulasi + pencarian, Detail Regulasi (*Permen ESDM No. 5/2021*, *PP No. 5/2021*), Kartu Lampiran beridentitas `PDF`, *In-App PDF Viewer*, Unduh PDF & Pembaca Eksternal, *Error Recovery Modal*, serta *Simulator Panel*.
* **Out of Scope:** Integrasi formulir NIB lintas web eksternal, fitur peta koordinat lokasi, pemulihan akun/rate limit login, dan perbaikan crash *Floating Button* Tatap Muka.

---

## **10\. Assumptions & Dependencies**

* **Assumptions:** Pelaku usaha mengakses menu Informasi Regulasi melalui perangkat terhubung internet; berkas regulasi berformat `PDF`; perangkat mendukung pengunduhan atau aplikasi pembaca PDF bawaan.
* **Dependencies:** React 18, Vite 6, Lucide Icons, Browser File Download API, dan GitHub Pages untuk *Web Deployment*.

---

## **11\. Expected Deliverables**

1. Halaman Beranda (`HomeView.jsx`), Daftar Regulasi (`RegulationListView.jsx`), dan Detail Regulasi (`RegulationDetailView.jsx`).
2. Kartu Lampiran Regulasi (`AttachmentCard.jsx` — `UX-04`).
3. Penampil Dokumen PDF Terintegrasi (`DocumentPreviewModal.jsx` — `UX-01`) dan Ringkasan Inti (`QuickSummaryModal.jsx` — `UX-02`).
4. Dialog Pemulihan Kesalahan (`ErrorRecoveryModal.jsx` — `UX-03`) dan Panel Simulasi (`SimulatorPanel.jsx`).

---

## **12\. Product Acceptance Criteria**

1. Nama dokumen, ukuran berkas, dan badge format `PDF` tampil jelas sebelum dokumen dibuka (`UX-04 / US-05`).
2. Menekan **Buka Lampiran PDF** membuka *In-App PDF Viewer* secara langsung pada kondisi normal (`UX-01 / US-01`).
3. Pengguna dapat mengunduh dokumen PDF atau memilih pembaca PDF eksternal (`UX-02 / US-02`).
4. Saat terjadi simulasi `Error 403`, pesan berbahasa sederhana tampil dengan opsi **Coba Lagi** (tanpa mengulang pencarian dari awal) dan **Unduh Dokumen PDF** (`UX-03 / US-03 / US-04`).
5. Aplikasi dapat dijalankan secara lokal maupun melalui tautan website live GitHub Pages.

---

## 🚀 Cara Menjalankan Aplikasi Lokal

```powershell
cd oss-mobile
npm install
npm run dev
```

Buka `http://localhost:5173/` atau akses langsung versi live di:  
👉 **https://nifailekanafie.github.io/StudyCasePRD-OSS-Indonesia/**
