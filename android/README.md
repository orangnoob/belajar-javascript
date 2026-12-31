# KelasJS Android

Android wrapper untuk website KelasJS. Sumber website disimpan sebagai aset lokal di `app/src/main/assets/Javascript.html` dan ditampilkan melalui Android WebView.

## Build

Diperlukan JDK 17, Android SDK 35, dan Gradle 8.9.

Dari direktori `android/`:

```bash
gradle assembleDebug
gradle assembleRelease
```

APK release berada di `app/build/outputs/apk/release/app-release.apk`.

## Implementasi

- Kotlin + Android WebView.
- AndroidX WebKit Asset Loader menyediakan origin HTTPS virtual untuk konten lokal.
- JavaScript, DOM storage, Clipboard API, dan Blob Web Worker didukung.
- Aset HTML berjalan secara offline; Google Fonts tetap opsional dan memerlukan internet untuk font aslinya.
- Splash screen AndroidX dan adaptive launcher icon.
- Build release preview memakai debug signing seperti pola CI KeepLife; bukan signing produksi Play Store.

Jangan mengaktifkan akses file lintas-origin pada WebView. Konten dijalankan dari AndroidX Asset Loader agar origin lokal tetap terisolasi.
