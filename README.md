# Portofolio Praktikum Keamanan Perangkat Lunak

Repositori ini disusun sebagai dokumentasi portofolio komprehensif praktikum mata kuliah **Keamanan Perangkat Lunak (RPL235404 — Semester 5)** pada program studi **D4 Rekayasa Perangkat Lunak, Jurusan Teknik Informatika, Politeknik Negeri Bengkalis**. Seluruh rangkaian pengujian, pemetaan kerentanan, dan penulisan *secure code* dilakukan secara etis dan bertanggung jawab dalam lingkungan laboratorium lokal terisolasi.

---

## 👥 Identitas Mahasiswa / Kelompok

| Data Mahasiswa | Keterangan |
| :--- | :--- |
| **Nama Anggota 1** | Aksha Andestian |
| **NIM 1** | 6304240083 |
| **Nama Anggota 2** | Muhammad Iqbal Syahbani |
| **NIM 2** | 6304240077 |
| **Kelas** | RPL 5C (RPL C 24) |
| **Program Studi** | D4 Rekayasa Perangkat Lunak |
| **Jurusan** | Teknik Informatika |
| **Institusi** | Politeknik Negeri Bengkalis |
| **Dosen Pengampu** | Muhammad Asep Subandri, M.Kom |
| **Tahun Akademik** | 2026/2027 |
| **Repositori GitHub** | [https://github.com/Shaforrr/KPPL-RPL5C-6304240083-6304240077](https://github.com/Shaforrr/KPPL-RPL5C-6304240083-6304240077) |

---

## 🎯 Lingkungan Lab & Aplikasi Sasaran

* **Aplikasi Sasaran:** **OWASP Juice Shop** (image Docker: `bkimminich/juice-shop` `v20.3.0` / `v20.5.0`)
* **Lingkungan Pengujian:** Lokal terisolasi (`http://localhost:3000` / `http://127.0.0.1:3000`)
* **Perangkat Bantu Audit:**
  * **Docker Desktop / Docker CLI** (container runtime terikat khusus ke `127.0.0.1:3000->3000/tcp`)
  * **Google Chrome DevTools** (inspeksi Network `Fetch/XHR`, Application/Storage, Security Headers, dan Console)
  * **OWASP ZAP (Zed Attack Proxy) v2.17.0** (proxy pasif `127.0.0.1:8080` / `127.0.0.1:8088` untuk pencatatan riwayat HTTP Request/Response)
  * **Python 3 & Playwright / curl.exe** (probe endpoint read-only, dekode JWT lokal, dan pengambilan bukti terotomatisasi)
* **Deskripsi Singkat:** OWASP Juice Shop adalah aplikasi web e-commerce modern berbasis Angular SPA, Node.js/Express (`^4.22.1`), dan SQLite/Sequelize yang sengaja dirancang mengandung kerentanan (*intentionally insecure web application*) oleh OWASP Foundation. Aplikasi ini dipakai sebagai sarana pembelajaran legal dan aman untuk mempraktikkan identifikasi risiko, pemodelan ancaman, pembuktian PoC terkendali, hingga rekayasa pertahanan (*secure coding*).

---

## ⚖️ Ringkasan Tata Tertib & Etika Laboratorium

Seluruh aktivitas observasi, verifikasi, dan pembuktian dalam repositori ini tunduk pada *Rules of Engagement* praktikum:

1. **Strictly Isolated Local Environment:** Seluruh pengujian hanya menargetkan instance **OWASP Juice Shop** di localhost (`127.0.0.1:3000`) menggunakan akun uji milik kelompok (`aksha.iqbal.kpl@lab.local` dan `AkshaUji@gmail`).
2. **Larangan Pengujian Non-Otoritas:** Dilarang keras melakukan *scanning*, *penetration testing*, atau eksploitasi terhadap SIAKAD kampus, portal Politeknik Negeri Bengkalis, maupun domain/IP publik eksternal mana pun.
3. **Pembuktian Terkendali (*Proof of Concept*):** Pengujian aktif (seperti SQL Injection pada Pertemuan 5) dihentikan tepat setelah bukti akses atau galat tercapai tanpa mengubah, menambah, atau menghapus data pengguna lain.
4. **Fokus pada Keamanan Defensif:** Tujuan utama portofolio adalah memahami akar penyebab celah, memetakannya ke OWASP Top 10:2025 & CWE, menghitung skor risiko / CVSS, serta menyusun mitigasi (*parameterized query*, *hardening* header, dan *error handling*).
5. **Integritas Bukti & Pelaporan:** Seluruh status HTTP, ukuran byte respons, ID ZAP History, dan tangkapan layar berasal langsung dari hasil eksekusi aktual pada perangkat lokal.

---

## 📂 Struktur Repositori

```text
.
├── README.md                                       # Dokumentasi utama dan navigasi portofolio praktikum
├── dokumen/                                        # Modul materi kuliah, jobsheet, dan slide presentasi
│   ├── p1/
│   │   ├── Jobsheet-P1-Pengantar-Setup-Lab.docx
│   │   └── P1-Pengantar-dan-Setup-Lab.pptx
│   ├── p2/
│   │   ├── Jobsheet-02-Asset-Threat-Vulnerability-Risk.docx
│   │   └── Pertemuan-02-Asset-Threat-Vulnerability-Risk.pptx
│   ├── p3/
│   │   ├── Jobsheet-03-Secure-SDLC-Attack-Surface-Threat-Modeling.docx
│   │   └── Pertemuan-03-Secure-SDLC-Attack-Surface-Threat-Modeling.pptx
│   ├── p4/
│   │   ├── Jobsheet-04-OWASP-Top-10-2025.docx
│   │   └── Pertemuan-04-OWASP-Top-10-2025.pptx
│   └── p5/
│       ├── Jobsheet-05-Injection.docx
│       └── Pertemuan-05-Injection.pptx
├── bukti/                                          # Bukti tangkapan layar hasil praktikum per pertemuan
│   ├── p1/                                         # Bukti Pertemuan 1 (4 gambar: Docker & Juice Shop)
│   │   ├── p1_01_page04.png
│   │   ├── p1_02_page04.png
│   │   ├── p1_03_page05.jpeg
│   │   └── p1_04_page05.png
│   ├── p2/                                         # Bukti Pertemuan 2 (12 gambar: observasi pasif & register)
│   │   └── p2_01_page03.png .. p2_12_page16.jpeg
│   ├── p3/                                         # Bukti Pertemuan 3 (4 gambar: ZAP History & DFD Level 1)
│   │   ├── p3_01_page03.png
│   │   ├── p3_02_page04.png
│   │   ├── p3_03_page05.png
│   │   └── p3_04_page06.png
│   ├── p4/                                         # Bukti Pertemuan 4 (7 gambar: OWASP Top 10:2025 pasif)
│   │   └── p4_01_page03.jpeg .. p4_07_page08.png
│   ├── p5/                                         # Bukti Pertemuan 5 (6 gambar: SQLi PoC & ZAP History)
│   │   ├── p5_01_verifikasi_env.png
│   │   ├── p5_02_login_normal.png
│   │   ├── p5_03_indikasi_login_sqli.png
│   │   ├── p5_04_bypass_login_sqli.png
│   │   ├── p5_05_search_sqli.png
│   │   └── p5_06_zap_history.png
│   └── UAS/                                        # Bukti Laporan Pengganti UTS / UAS (7 gambar)
│       ├── uts_01_beranda.png
│       ├── uts_02_about.png
│       ├── uts_03_feedback.png
│       ├── uts_04_scoreboard.png
│       ├── uts_05_apidocs.png
│       ├── uts_06_ftp.png
│       └── uts_07_metrics.png
└── laporan/                                        # Laporan resmi hasil praktikum (PDF)
    ├── Jobsheet-P1-Pengantar-Setup-Lab (1) (1).pdf
    ├── Jobsheet-02-Asset-Threat-Vulnerability-Risk.pdf
    ├── 6304240077_6304240083_Bab3.pdf
    ├── 6304240077_6304240083_Bab4.pdf
    ├── 6304240077_6304240083_Bab5.pdf
    └── UAS/
        └── UTS_5C_6304240083.pdf
```

---

## 📚 Ringkasan Portofolio Praktikum per Pertemuan

### 🔹 Pertemuan 1 — Pengantar Konsep dan Penyiapan Laboratorium
* **Fokus Utama:** Membedakan konsep **Ancaman, Kelemahan, dan Risiko**, memetakan kontrol **CIA Triad (Confidentiality, Integrity, Availability)** pada aset toko daring, serta menyiapkan kontainer Docker OWASP Juice Shop di localhost.
* **Aktivitas & Hasil:**
  * Pengelompokan 6 skenario kasus (`A1`–`A6`) ke dalam kategori Ancaman, Kelemahan, dan Risiko.
  * Pemetaan syarat kerahasiaan, keutuhan, dan ketersediaan pada aset **Akun pelanggan**, **Data pesanan**, dan **Katalog produk**.
  * Verifikasi `docker version`, `docker ps` berstatus `Up`, akses `http://localhost:3000`, serta inspeksi awal tab Network.
* **Laporan & Bukti:** `laporan/Jobsheet-P1-Pengantar-Setup-Lab (1) (1).pdf`, `bukti/p1/`

---

### 🔹 Pertemuan 2 — Asset, Threat, Vulnerability, dan Risk
* **Fokus Utama:** Inventarisasi aset, identifikasi *threat actor*, observasi pasif kelemahan pada Juice Shop beserta pemetaan CWE, penyusunan **Asset & Risk Register (`R-01` s.d. `R-10`)**, serta penilaian **CVSS v3.1**.
* **Aktivitas & Temuan:**
  * Inventarisasi **10 aset** (`A-01` s.d. `A-10`) pada kategori Data, Software, Infrastruktur, dan Manusia beserta nilai CIA.
  * Pemetaan **8 threat** (`T-01` s.d. `T-08`) yang menghubungkan aktor eksternal maupun bot otomatis ke aset terdampak.
  * Observasi pasif 10 item risiko (`R-01` s.d. `R-10`), dengan 3 temuan prioritas CVSS v3.1 tertinggi:
    * **CWE-307** (Tanpa pembatasan percobaan login) — Skor CVSS `9.1` (Kritis), Risk `16`.
    * **CWE-639** (Pola ID keranjang sekuensial / indikasi IDOR) — Skor CVSS `7.1` (Tinggi), Risk `9`.
    * **CWE-209** (Kebocoran informasi teknis pada pesan error) — Skor CVSS `5.3` (Sedang), Risk `8`.
* **Laporan & Bukti:** `laporan/Jobsheet-02-Asset-Threat-Vulnerability-Risk.pdf`, `bukti/p2/`

---

### 🔹 Pertemuan 3 — Secure SDLC, Attack Surface & Threat Modeling
* **Fokus Utama:** Analisis arsitektur alur **Login dan Checkout** OWASP Juice Shop menggunakan inventarisasi *Attack Surface*, **Data Flow Diagram (DFD) Level 1**, batas kepercayaan (**Trust Boundary**), dan pemodelan ancaman **STRIDE**.
* **Aktivitas & Temuan:**
  * **Attack Surface Map (`AS-01` s.d. `AS-12`):** Mendokumentasikan 12 titik masuk terverifikasi melalui rekaman pasif OWASP ZAP 2.17.0 (`76` entri HTTP), termasuk `/api/Users/`, `/rest/user/login`, `/rest/products/search?q=`, `/rest/basket/{id}`, `/api/BasketItems/`, `/api/Addresss/`, `/api/Cards/`, `/rest/basket/{id}/checkout`, `/rest/track-order/{orderId}`, dan `/api/Feedbacks/`.
  * **DFD Level 1 & Trust Boundary:** Memisahkan **Zona Tidak Tepercaya** (Browser `E1`–`E2`) dari **Zona Server Aplikasi** (`P1`–`P5`) melalui *Trust Boundary 1* (`F1`–`F7`), serta memisahkan **Zona Penyimpanan Data SQLite** (`D1`–`D4`) melalui *Trust Boundary 2* (`F9`–`F13`).
  * **Threat Model STRIDE (`TM-01` s.d. `TM-12`):** Menyusun 12 ancaman lintas kategori *Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service,* dan *Elevation of Privilege* beserta skor risiko dan respons mitigasinya.
* **Laporan & Bukti:** `laporan/6304240077_6304240083_Bab3.pdf`, `bukti/p3/`

---

### 🔹 Pertemuan 4 — OWASP Top 10:2025 & Pemetaan ke CWE
* **Fokus Utama:** Pengamatan pasif seluruh kategori **OWASP Top 10:2025 (`A01`–`A10`)**, pemetaan akar penyebab ke CWE, lanjutan register menjadi **Vulnerability Checklist (`R-11` s.d. `R-23`)**, serta pemetaan 9 label kategori Juice Shop.
* **Aktivitas & Temuan (8 kategori berbukti langsung):**
  * **A01:2025 Broken Access Control (`R-12`, `CWE-200`):** Direktori `/ftp` terbuka bebas tanpa autentikasi; `R-11` (`CWE-639`) dicatat sebagai hipotesis IDOR pada `/rest/basket/6`.
  * **A02:2025 Security Misconfiguration (`R-13`, `CWE-693` usulan):** Absennya header `Content-Security-Policy` dan konfigurasi CORS `Access-Control-Allow-Origin: *`.
  * **A03:2025 Software Supply Chain Failures (`R-14`, `CWE-1104`):** Berkas `/3rdpartylicenses.txt` terbuka dan memaparkan 104 dependensi klien serta versi `Express ^4.22.1`.
  * **A04:2025 Cryptographic Failures (`R-15`, `CWE-327`):** Dekode lokal token JWT `RS256` memperlihatkan payload berisi hash MD5 kata sandi dan ketiadaan klaim `exp`.
  * **A06:2025 Insecure Design (`R-18`, `CWE-522`):** `POST /api/Cards/` menerima payload kosong `{}` (`201 Created`) dan `GET /rest/captcha/` memaparkan jawaban CAPTCHA dalam JSON.
  * **A07:2025 Authentication Failures (`R-19`, `R-20`, `CWE-307`, `CWE-521`):** 10x gagal login tanpa lockout (`HTTP 401`) serta pendaftaran kata sandi lemah `'12345'` diterima (`201 Created`).
  * **A08:2025 Software or Data Integrity Failures (`R-21`, `CWE-830`):** Tag eksternal dan berkas skrip JS klien dimuat tanpa atribut Subresource Integrity (SRI).
  * **A10:2025 Mishandling of Exceptional Conditions (`R-23`, `CWE-209`):** Akses pasif `/rest/products/abc` memicu `HTTP 500` dengan *stack trace* internal.
* **Laporan & Bukti:** `laporan/6304240077_6304240083_Bab4.pdf`, `bukti/p4/`

---

### 🔹 Pertemuan 5 — Injection (SQL Injection, Teori Command Injection & Secure Code)
* **Fokus Utama:** Pembuktian terkendali kerentanan **SQL Injection (`CWE-89`)** pada form login dan pencarian produk melalui Chrome DevTools & OWASP ZAP `v2.17.0`, pembahasan teori **Command Injection (`CWE-78`)**, serta perbaikan kode aman (*parameterized query* / Sequelize ORM binding).
* **Aktivitas & Temuan:**
  * **P-01 (Indikasi Awal Login, ZAP ID 83):** Input `'` pada `POST /rest/user/login` memicu `HTTP 500` dengan `SequelizeDatabaseError: SQLITE_ERROR: unrecognized token` dan *stack trace* `sqlite/query.js:185:27`.
  * **P-02 (Coba-Amati-Sesuaikan, ZAP ID 84):** Input `' OR 1=1` tetap memicu `HTTP 500` (`near "' AND password = '": syntax error`) karena sisa klausa password masih dieksekusi.
  * **P-03 (Bypass Autentikasi, ZAP ID 89):** Payload `' OR 1=1--` menghasilkan `HTTP 200 OK` dan masuk sebagai akun `admin@juice-sh.op` (`id: 1`, `role: admin`); eksplorasi dihentikan tepat di titik ini.
  * **P-04 (Search Bar Produk, ZAP ID 99–100):** `GET /rest/products/search?q='` memberi `HTTP 200` kosong, sedangkan `q='))` memicu `HTTP 500` (`SQLITE_ERROR: near ")": syntax error`) beserta query mentah tabel `Products`.
  * **Secure Code & Teori Command Injection:** Implementasi pasangan kode before/after menggunakan `UserModel.findOne({ where: { email, password } })` serta *named bind parameter* (`replacements: { pattern }`), dan pembahasan mitigasi `CWE-78` (API non-shell `execFile`/`spawn` dengan `shell: false` serta validasi *allowlist*).
* **Laporan & Bukti:** `laporan/6304240077_6304240083_Bab5.pdf`, `bukti/p5/`

---

### 🔹 Laporan Pengganti UTS / UAS — Eksplorasi OWASP Juice Shop dan Pemetaannya
* **Fokus Utama:** Konsolidasi menyeluruh arsitektur aplikasi, peta 12 rute halaman, inventaris *read-only* 12 endpoint API (`GET`), verifikasi keamanan non-destruktif terhadap 10 area temuan, serta pemetaan terpadu Bab 2–Bab 5 ke **OWASP Top 10:2025 & CWE** lengkap dengan prioritas remediasi.
* **Ringkasan Fakta Aktual (`v20.3.0` di `127.0.0.1:3000`):**
  * Seluruh 12 endpoint yang diperiksa merespons `HTTP 200` tanpa login, dengan katalog berisi **46 item produk** (`/api/Products`), dan 3 respons terbesar adalah `/rest/admin/application-configuration` (`36.154` byte), `/api/Products` (`26.411` byte), dan `/metrics` (`26.130` byte).
  * Konsolidasi **10 area temuan terpadu**: **9 Terbukti** dan **1 Hipotesis** (`R-03/R-11` IDOR keranjang belanja `bid=7`), disandingkan dengan progres aktual **Score Board** (4 dari 116 *hacking challenges* terselesaikan).
* **Laporan & Bukti:** `laporan/UAS/UTS_5C_6304240083.pdf`, `bukti/UAS/`

---

## 🚀 Panduan Menjalankan Lingkungan Lab Lokal

1. **Prasyarat:**
   * Pastikan Docker Desktop telah terpasang dan berjalan.
   * Browser modern (Google Chrome / Chromium) dan OWASP ZAP (opsional untuk perekaman trafik).

2. **Menjalankan OWASP Juice Shop (terikat khusus ke `127.0.0.1`):**
   ```bash
   docker run -d -p 127.0.0.1:3000:3000 --name juice-shop bkimminich/juice-shop:v20.3.0
   ```

3. **Verifikasi Kontainer Aktif & Versi:**
   ```bash
   docker ps
   curl.exe -s http://127.0.0.1:3000/rest/admin/application-version
   ```

4. **Akses Antarmuka Web:**
   Buka peramban dan arahkan ke:
   ```text
   http://127.0.0.1:3000
   ```

5. **Menghentikan Kontainer Setelah Praktikum:**
   ```bash
   docker stop juice-shop
   ```

---

## 🤝 Kolaborasi & Kontak

Repositori ini dikelola dan dikembangkan bersama oleh mahasiswa Program Studi **D4 Rekayasa Perangkat Lunak, Politeknik Negeri Bengkalis**:
* **Aksha Andestian** ([@Shaforrr](https://github.com/Shaforrr)) — NIM: `6304240083`
* **Muhammad Iqbal Syahbani** — NIM: `6304240077`
