# 🤲 Aplikasi Doa Sehari-hari (Doa Harian)

Aplikasi Android yang ringan dan mudah digunakan untuk membantu mahasiswa dalam membaca, menghafal, dan mengamalkan doa sehari-hari.

[![Build Status](https://img.shields.io/travis/com/ReizeJS/Doa-Harian/main.svg?style=flat-square)](https://travis-ci.com/ReizeJS/Doa-Harian)
[![Version](https://img.shields.io/github/v/release/ReizeJS/Doa-Harian?style=flat-square)](https://github.com/ReizeJS/Doa-Harian/releases)
[![License](https://img.shields.io/github/license/ReizeJS/Doa-Harian?style=flat-square)](https://github.com/ReizeJS/Doa-Harian/blob/main/LICENSE)


---

## ✨ Fitur Utama

*   **Kumpulan Doa Lengkap:** Menyediakan berbagai doa harian, mulai dari aktivitas sehari-hari, perjalanan, hingga doa untuk kuliah dan ibadah.
*   **Teks Arab, Latin & Terjemahan:** Setiap doa dilengkapi dengan teks Arab yang jelas, transliterasi Latin, dan terjemahan bahasa Indonesia.
*   **Mode Offline:** Akses semua doa kapan saja dan di mana saja, bahkan tanpa koneksi internet.
*   **Rekomendasi Kontekstual:** Menampilkan doa yang relevan berdasarkan waktu dan aktivitas harian pengguna.
*   **Pencarian & Filter:** Kemampuan untuk mencari doa berdasarkan kata kunci dan memfilter berdasarkan kategori.
*   **Fitur Favorit (Bookmark):** Simpan doa yang paling sering dibaca untuk akses cepat.
*   **Mode Gelap (Dark Mode):** Pilihan tema gelap untuk kenyamanan mata di malam hari.
*   **Pengaturan Ukuran Font:** Sesuaikan ukuran teks Arab sesuai preferensi pengguna.
*   **Tips Menghafal Doa:** Menyediakan tips praktis untuk membantu pengguna menghafal doa dengan lebih efektif.

---

## 🚀 Cara Menjalankan Proyek

Proyek ini dikembangkan menggunakan Jetpack Compose dan Kotlin untuk Android.

### 1. Prasyarat

*   **Android Studio:** Versi terbaru direkomendasikan.
*   **JDK:** Terinstal di sistem Anda.
*   **Git:** Untuk mengkloning repositori.

### 2. Instalasi & Setup

1.  **Kloning Repositori:**
    ```bash
    git clone https://github.com/ReizeJS/Doa-Harian.git
    ```
2.  **Buka Proyek di Android Studio:**
    Buka Android Studio dan pilih `Open an existing project`, lalu arahkan ke direktori `Doa-Harian` yang baru saja dikloning.
3.  **Sinkronisasi Gradle:**
    Android Studio akan secara otomatis memulai sinkronisasi Gradle. Pastikan semua dependensi terunduh dengan benar.
4.  **Jalankan Aplikasi:**
    *   Hubungkan perangkat Android Anda atau gunakan Android Emulator.
    *   Klik tombol `Run 'app'` di Android Studio untuk membangun dan menjalankan aplikasi.

---

## 💡 Teknologi yang Digunakan

*   **Bahasa Pemrograman:** Kotlin
*   **UI Toolkit:** Jetpack Compose
*   **Arsitektur:** MVVM (Model-View-ViewModel)
*   **State Management:** StateFlow, SharedFlow
*   **Asynchronous Programming:** Coroutines
*   **Data Persistence:** DataStore (untuk preferensi aplikasi)
*   **Dependency Injection:** Hilt (implisit melalui ViewModel Factory)
*   **Testing:** JUnit, Robolectric

---

## 📂 Struktur Folder

Struktur proyek mengikuti konvensi pengembangan Android modern:

```text
app/
├── src/
│   ├── main/
│   │   ├── java/com/example/
│   │   │   ├── data/       # Repository, NetworkMonitor, TimeMonitor, PreferencesRepository
│   │   │   ├── model/      # Data classes (Prayer, AppTimeZone, etc.) and Enums
│   │   │   ├── ui/
│   │   │   │   ├── components/ # Reusable UI components (BrandLogo, HeaderBar, etc.)
│   │   │   │   ├── theme/      # App theme, colors, typography
│   │   │   │   └── DoaHarianApp.kt # Main app entry point
│   │   │   │   └── DoaHarianViewModel.kt # ViewModel for managing UI state
│   │   │   │   └── MainScreen.kt # Main screen composable
│   │   │   └── ...         # Other main package files
│   │   ├── res/
│   │   │   ├── drawable/     # App icons and background resources
│   │   │   ├── font/         # Custom font files (PlusJakartaSans, Amiri)
│   │   │   ├── mipmap-
│   │   │   ├── values/       # Strings, themes, colors
│   │   │   └── xml/          # Backup and data extraction rules
│   │   └── AndroidManifest.xml
│   ├── test/
│   │   ├── java/com/example/
│   │   │   ├── ...         # Unit and instrumentation tests
│   └── ...
├── build.gradle.kts
├── gradle.properties
├── gradle/ 
├── LICENSE
├── README.md
└── settings.gradle.kts
```

---

## 🤝 Kontribusi

Kontribusi sangat diterima! Jika Anda ingin berkontribusi, silakan:

1. *Fork* repositori ini.
2. Pindah ke *branch* `dev` dan pastikan sudah paling baru (`git checkout dev && git pull origin dev`).
3. Buat *branch* fitur baru dari `dev` (`git checkout -b fitur-baru`).
4. *Commit* perubahan Anda (`git commit -m 'Menambahkan fitur X'`).
5. *Push* ke *branch* fitur Anda (`git push origin fitur-baru`).
6. Buat **Pull Request** dengan target tujuan ke *branch* **`dev`**.

Kami menghargai setiap masukan, baik itu perbaikan *bug*, penambahan fitur, maupun peningkatan dokumentasi.

---

## 📄 Lisensi

Proyek ini dilisensikan di bawah lisensi [MIT License](LICENSE). Anda bebas menggunakan, memodifikasi, dan mendistribusikan kode ini untuk tujuan pribadi maupun komersial.

---

## 🌟 Penting

*   **Aplikasi ini dirancang khusus untuk mahasiswa**, sehingga konten dan fitur disesuaikan dengan kebutuhan mereka.
*   **Data doa tersimpan secara lokal**, memastikan privasi dan aksesibilitas offline.
*   **Pengembangan aktif:** Kami terus berupaya untuk meningkatkan aplikasi ini dengan fitur-fitur baru dan perbaikan.

---

**Dibuat dengan ❤️ oleh [ReizeJS](https://github.com/ReizeJS)**

*   **Repositori:** [Doa-Harian](https://github.com/ReizeJS/Doa-Harian)
*   **Kontak:** lutfihamzah952@gmail.com

Jangan lupa untuk memberi ★ **star** jika Anda menyukai proyek ini!


---
**<p align="center">Generated by [ReadmeCodeGen](https://www.readmecodegen.com/)</p>**
