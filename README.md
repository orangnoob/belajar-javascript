# KelasJS — Belajar JavaScript

Website pembelajaran JavaScript berbahasa Indonesia beserta aplikasi Android.

## Website
Buka `Javascript.html` di browser. Seluruh materi, gaya, dan logika website dipertahankan dalam file sumber tersebut.

## Android
Project Kotlin berada di direktori `android/`. Aplikasi memuat salinan website dari aset lokal menggunakan Android WebView + AndroidX WebKit Asset Loader.

- Audit fitur: [ANDROID_AUDIT.md](ANDROID_AUDIT.md)
- Petunjuk build: [android/README.md](android/README.md)
- APK: [GitHub Releases](https://github.com/orangnoob/belajar-javascript/releases/latest)

## Build otomatis
GitHub Actions menjalankan lint dan release APK setiap ada push yang mengubah `android/**` atau workflow Android. Build yang berhasil menerbitkan GitHub Release terbaru dengan APK terlampir. Pull request menjalankan build dan mengunggah APK sebagai Actions Artifact tanpa menerbitkan release.

Release CI saat ini menggunakan debug signing untuk preview/sideload. Gunakan release keystore privat sebelum distribusi produksi melalui Play Store.
