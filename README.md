# Aplikasi Bank Sampah RT 26 RW 08 Winongo

## Identitas Mahasiswa

- Nama: Syahrul Haris Wijaya
- NIM: 2305101021
- Kelas: 7B
- Program Studi: [Program Studi]
- Mata Kuliah: Pemrograman Mobile
- Tahun Akademik: [Tahun Akademik]

## Deskripsi Proyek

Aplikasi Bank Sampah RT 26 RW 08 Winongo merupakan aplikasi berbasis mobile yang dikembangkan untuk membantu proses pengelolaan bank sampah secara digital.

Aplikasi ini bertujuan untuk mempermudah pengelolaan kegiatan bank sampah yang sebelumnya dapat dilakukan secara manual, sehingga proses pengelolaan data menjadi lebih terstruktur dan efisien.

Dengan adanya aplikasi ini, diharapkan pengelolaan bank sampah di lingkungan RT 26 RW 08 Winongo dapat berjalan lebih mudah, praktis, dan terorganisir.

## Fitur Aplikasi

1. Pengelolaan data bank sampah.
2. Pengelolaan informasi jenis dan harga sampah.
3. Pencatatan data dan transaksi sampah.
4. Penyimpanan dan pengelolaan data menggunakan Firebase.

*Catatan: Daftar fitur perlu disesuaikan kembali dengan fitur yang benar-benar tersedia di dalam aplikasi.*

## Teknologi yang Digunakan

### Mobile
- Bahasa Pemrograman: [Perlu disesuaikan dengan source code]
- Framework: Native Android
- Tools: Android Studio
- Build System: Gradle Kotlin DSL
- Android SDK: Compile SDK 37, Minimum SDK 24

### Backend (Jika ada)
- Backend: Firebase
- Layanan: Firebase Realtime Database
- API: Firebase SDK

### Database (Jika ada)
- DBMS: Firebase Realtime Database
- Nama Database: Bank Sampah RT 26 RW 08 Winongo (nama database perlu disesuaikan dengan konfigurasi Firebase).

## Arsitektur Aplikasi

Aplikasi Bank Sampah RT 26 RW 08 Winongo menggunakan arsitektur aplikasi mobile yang terintegrasi dengan Firebase Realtime Database.

Hubungan antarbagian aplikasi adalah sebagai berikut:

1. **Mobile Application:** Berfungsi sebagai antarmuka pengguna untuk mengakses dan mengelola fitur aplikasi.
2. **Firebase:** Berfungsi sebagai layanan penghubung aplikasi dengan penyimpanan data.
3. **Firebase Realtime Database:** Berfungsi untuk menyimpan dan mengelola data aplikasi secara online.

Alur komunikasi dilakukan melalui aplikasi Android yang terhubung langsung dengan Firebase menggunakan Firebase SDK.

## Struktur Repository

Berikut struktur folder utama repository:

```text
2305101021-7B-BankSampahRT26RW08Winongo-Final/
│
├── .idea/
│   └── Konfigurasi project Android Studio
│
├── Screenshot/
│   └── Dokumentasi tampilan aplikasi
│
├── app/
│   └── Source code dan resource aplikasi Android
│
├── gradle/
│   └── Konfigurasi Gradle Wrapper
│
├── .gitignore
├── build.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
└── settings.gradle.kts
```

## Persyaratan Menjalankan Aplikasi

Perangkat lunak dan tools yang diperlukan:

1. Android Studio.
2. Java Development Kit (JDK) 11 atau kompatibel dengan konfigurasi Gradle.
3. Android SDK.
4. Android Emulator atau perangkat Android.
5. Koneksi internet.
6. Konfigurasi Firebase Realtime Database.
7. Gradle untuk proses build aplikasi.

## Cara Menjalankan Aplikasi

1. Clone repository dari GitHub:

   ```bash
   git clone https://github.com/SyahrulHW/2305101021-7B-BankSampahRT26RW08Winongo-Final.git
   ```

2. Masuk ke direktori project:

   ```bash
   cd 2305101021-7B-BankSampahRT26RW08Winongo-Final
   ```

3. Buka project menggunakan Android Studio.
4. Tunggu proses Gradle Sync hingga selesai.
5. Pastikan konfigurasi Firebase sudah tersedia dan sesuai dengan project.
6. Hubungkan perangkat Android atau jalankan emulator.
7. Klik tombol **Run** pada Android Studio untuk menjalankan aplikasi.

## Konfigurasi Database

Aplikasi ini menggunakan Firebase Realtime Database, sehingga konfigurasi database dilakukan melalui Firebase Console.

Langkah-langkah konfigurasi:

1. Buat project baru melalui Firebase Console.
2. Tambahkan aplikasi Android menggunakan application ID yang sesuai.
3. Unduh file `google-services.json`.
4. Letakkan file `google-services.json` ke dalam folder `app/`.
5. Aktifkan Firebase Realtime Database melalui Firebase Console.
6. Sesuaikan aturan akses database dengan kebutuhan aplikasi.
7. Jalankan aplikasi melalui Android Studio.

## Referensi

1. Dokumentasi resmi Android Developer: https://developer.android.com/
2. Dokumentasi Firebase: https://firebase.google.com/docs
3. Dokumentasi Firebase Realtime Database: https://firebase.google.com/docs/database

---
