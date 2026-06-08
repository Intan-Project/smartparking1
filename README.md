# 🅿️ Smart Parking

Aplikasi Android untuk **Sistem Manajemen Parkir Cerdas** berbasis QR Code dengan rekomendasi area parkir menggunakan **Fuzzy Logic Tsukamoto**. Dibangun menggunakan Java, Firebase Realtime Database, dan Firebase Authentication.

---

## 📋 Deskripsi

Smart Parking adalah aplikasi mobile yang dirancang untuk memudahkan pengelolaan parkir di lingkungan kampus. Aplikasi ini mendukung tiga peran pengguna (**Mahasiswa**, **Dosen**, dan **Satpam/Admin**) dengan fitur-fitur yang disesuaikan untuk masing-masing peran.

Sistem ini memanfaatkan **QR Code** untuk proses masuk dan keluar parkir, serta menerapkan **Fuzzy Logic metode Tsukamoto** untuk merekomendasikan area parkir terbaik berdasarkan kepadatan, laju kendaraan masuk/keluar, dan kesesuaian role pengguna.

---

## ✨ Fitur Utama

### 👤 Pengguna (Mahasiswa & Dosen)
- **Login & Register** dengan validasi role (Mahasiswa / Dosen)
- **Dashboard** real-time menampilkan status parkir, jam masuk/keluar, dan timer durasi parkir
- **Scan QR Code** untuk masuk dan keluar area parkir
- **Validasi Lokasi GPS** — memastikan user berada dalam radius gerbang parkir saat scan
- **Rekomendasi Area Parkir Otomatis** menggunakan Fuzzy Logic Tsukamoto
- **Profil** — lihat dan edit data pribadi, kendaraan, serta ganti password

### 🛡️ Admin (Satpam)
- **Dashboard Monitoring** — pantau kepadatan seluruh area parkir secara real-time
- **Manajemen Area Parkir** — tambah, edit, hapus area parkir beserta konfigurasi role & jenis kendaraan yang diizinkan
- **Manajemen User** — tambah, edit, hapus data pengguna (tanpa logout dari sesi admin)
- **Generate QR Code** — buat QR Code untuk gerbang masuk  dan gerbang keluar
- **Laporan & Grafik** — visualisasi trend parkir per jam dengan grafik interaktif (MPAndroidChart)
- **Export PDF** — export laporan parkir lengkap dengan grafik ke format PDF
- **Konfigurasi Lokasi GPS Gerbang** — atur koordinat GPS titik gerbang masuk & keluar

### 🌐 Umum
- **Pengecekan Koneksi Internet Global** — semua halaman otomatis memvalidasi koneksi internet melalui `BaseActivity`
- **Auto Login** — user yang sudah login akan langsung diarahkan ke halaman utama sesuai role
- **Splash Screen** dengan pengecekan sesi otomatis

---

## 🏗️ Arsitektur & Teknologi

| Komponen              | Teknologi                                      |
|-----------------------|------------------------------------------------|
| **Bahasa**            | Java 11                                        |
| **Platform**          | Android (Min SDK 24 / Android 7.0)             |
| **Target SDK**        | 35 (Android 15)                                |
| **UI Binding**        | ViewBinding                                    |
| **Backend / Database**| Firebase Realtime Database                     |
| **Autentikasi**       | Firebase Authentication (Email/Password)       |
| **QR Scanner**        | [code-scanner](https://github.com/yuriy-budiyev/code-scanner) 2.3.2 |
| **QR Generator**      | ZXing Core 3.5.2 + zxing-android-embedded 4.3.0 |
| **Lokasi GPS**        | Google Play Services Location 21.0.1           |
| **Grafik**            | MPAndroidChart v3.1.0                          |
| **Export PDF**        | iText7 Core 7.2.5                              |
| **Fuzzy Logic**       | Implementasi custom metode Tsukamoto           |

---

## 🧠 Fuzzy Logic Tsukamoto

Sistem rekomendasi area parkir menggunakan **metode Fuzzy Tsukamoto** dengan variabel input:

| No | Variabel Input            | Range           | Himpunan Fuzzy                |
|----|---------------------------|-----------------|-------------------------------|
| 1  | Laju Kendaraan Masuk      | 0–50 kend/jam   | Sedikit, Normal, Ramai        |
| 2  | Laju Kendaraan Keluar     | 0–50 kend/jam   | Sedikit, Normal, Ramai        |
| 3  | Kepadatan Area (terisi)   | 0–kapasitas     | Longgar, Sedang, Padat        |
| 4  | Role Match                | 0 atau 1        | Tidak Cocok, Cocok            |

**Output**: Skor Prioritas (0–100), semakin besar semakin direkomendasikan.

Proses inferensi menggunakan **9 aturan fuzzy** dengan defuzzifikasi **Weighted Average** khas Tsukamoto.

---

## 📁 Struktur Proyek

```
app/src/main/java/com/example/smartparking/
├── BaseActivity.java              # Activity induk dengan pengecekan internet global
├── SplashActivity.java            # Splash screen + auto-login check
├── LoginActivity.java             # Halaman login multi-role
├── RegisterActivity.java          # Halaman registrasi user baru
├── MainActivity.java              # Dashboard utama (Mahasiswa/Dosen)
├── AdminActivity.java             # Dashboard admin dengan monitoring real-time
├── ScanActivity.java              # Scanner QR Code + validasi GPS
├── ProfileActivity.java           # Halaman profil & edit data
├── GenerateQrActivity.java        # Generator QR Code (Admin)
├── LaporanActivity.java           # Laporan & grafik transaksi (Admin)
├── ManageAreaActivity.java        # CRUD area parkir (Admin)
├── ManageUserActivity.java        # CRUD data user (Admin)
├── FuzzyParkingRecommendation.java # Implementasi Fuzzy Logic Tsukamoto
├── ParkingArea.java               # Model data area parkir
├── TransaksiModel.java            # Model data transaksi parkir
└── User.java                      # Model data user
```

---

## 🗄️ Struktur Database (Firebase Realtime Database)

```
smartparking-db/
├── users/
│   └── {uid}/
│       ├── nim, nama, nopol, role
│       ├── jenis_kendaraan, merek_motor, warna_motor
│       ├── password (Base64 encoded)
│       ├── is_parked (boolean)
│       ├── current_area, current_area_id
│       ├── last_entry, last_exit (timestamp string)
│       └── ...
├── lokasi_parkir/
│   └── {area_id}/
│       ├── id, nama, kapasitas, terisi
│       ├── allowed_roles[] , allowed_vehicles[]
│       ├── entry_log/ (timestamp per kendaraan masuk)
│       └── exit_log/  (timestamp per kendaraan keluar)
├── transaksi_parkir/
│   └── {key}: "User: {uid} | Masuk/Keluar {area} | {timestamp}"
└── config_parkir/
    ├── lokasi_masuk/ { lat, lng }
    └── lokasi_keluar/ { lat, lng }
```

---

## ⚙️ Prasyarat & Instalasi

### Prasyarat
- **Android Studio** Hedgehog (2023.1.1) atau lebih baru
- **JDK 11** atau lebih baru
- **Android SDK** dengan API Level 35
- Akun **Firebase** dengan project yang sudah dikonfigurasi

### Langkah Instalasi

1. **Clone repository**
   ```bash
   git clone https://github.com/username/smartparking.git
   cd smartparking
   ```

2. **Konfigurasi Firebase**
   - Buat project baru di [Firebase Console](https://console.firebase.google.com/)
   - Aktifkan **Authentication** (Email/Password)
   - Aktifkan **Realtime Database** (region: `asia-southeast1`)
   - Download file `google-services.json` dan letakkan di folder `app/`

3. **Sesuaikan URL Database**
   Ganti `DATABASE_URL` di setiap Activity dengan URL database Firebase Anda:
   ```java
   private static final String DATABASE_URL = "https://your-project-id.firebasedatabase.app/";
   ```

4. **Build & Run**
   ```bash
   ./gradlew assembleDebug
   ```
   Atau buka proyek di Android Studio dan klik **Run ▶️**.

---

## 🔐 Izin Aplikasi (Permissions)

| Permission                  | Kegunaan                                |
|-----------------------------|-----------------------------------------|
| `INTERNET`                  | Koneksi ke Firebase                     |
| `ACCESS_NETWORK_STATE`      | Pengecekan status koneksi internet      |
| `CAMERA`                    | Scan QR Code                            |
| `ACCESS_FINE_LOCATION`      | Validasi GPS saat scan gerbang          |
| `ACCESS_COARSE_LOCATION`    | Fallback lokasi kasar                   |
| `VIBRATE`                   | Haptic feedback saat scan berhasil      |
| `WRITE_EXTERNAL_STORAGE`    | Export PDF (Android ≤ 9)                |

---

## 👥 Peran Pengguna

| Role          | Akses                                                        |
|---------------|--------------------------------------------------------------|
| **Mahasiswa** | Dashboard, Scan QR, Profil (kendaraan: Motor saja)           |
| **Dosen**     | Dashboard, Scan QR, Profil (kendaraan: Motor atau Mobil)     |
| **Admin**     | Dashboard Monitoring, Manajemen Area & User, QR Generator, Laporan, Export PDF, Konfigurasi GPS |

---

## 📄 Lisensi

Proyek ini dibuat untuk keperluan akademik.
