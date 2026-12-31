# KelasJS Android — Audit Fitur Website

## Sumber yang diaudit
- File sumber: `Javascript.html` (HTML, CSS, dan JavaScript dalam satu dokumen).
- Ukuran sumber saat audit: 104424 karakter.
- Bahasa antarmuka: Indonesia.
- Pendekatan migrasi: memuat salinan identik website sebagai aset lokal Android melalui Android WebView.

## Inventaris fitur teridentifikasi
- Beranda dengan ringkasan statistik, jalur belajar, kartu level, dan progres.
- Materi belajar bertingkat: 18 materi yang disebutkan dalam metadata dokumen.
- Navigasi materi, pencarian materi, resume materi terakhir, dan penanda materi selesai.
- Pertanyaan singkat pada materi beserta umpan balik jawaban.
- Assessment 24 soal, penghitung waktu, penilaian, rekor terbaik, pembahasan/review, filter hasil, dan pengulangan kuis.
- Referensi JavaScript dengan pencarian dan pemuatan contoh ke Playground.
- Playground kode dengan contoh/snippet, editor, nomor baris, pengaturan ukuran font, reset, salin, jalankan, dan output.
- Eksekusi kode melalui Web Worker berbasis Blob dengan batas waktu 2 detik serta fallback jika Worker tidak tersedia.
- Penyimpanan progres, hasil terbaik, materi terakhir, dan isi/pengaturan Playground melalui localStorage.
- Clipboard untuk menyalin kode.
- Navigasi tab internal, pencarian keyboard, toast/notifikasi, animasi, dan preferensi reduced-motion.

## Ketergantungan dan risiko migrasi
- Google Fonts dipanggil dari jaringan; saat offline browser menggunakan fallback system font. Konten dan fungsi inti tetap lokal.
- `localStorage` memerlukan DOM storage WebView aktif dan origin yang stabil.
- Playground memakai Web Worker dari Blob; perlu diuji pada Android System WebView.
- Clipboard API dapat berbeda dukungannya pada origin lokal. Aplikasi memakai origin HTTPS virtual AndroidX WebKit Asset Loader agar secure-context API dan Blob Worker bekerja tanpa mengaktifkan akses file lintas-origin.
- Sumber HTML tidak dimodifikasi dalam tahap pemindahan. Perubahan native hanya mengatur host Android.

## Kriteria verifikasi
1. Bandingkan file HTML di repository dengan sumber website untuk memastikan salinan identik.
2. Build Gradle release APK melalui GitHub Actions.
3. Uji WebView startup, navigasi, localStorage, Clipboard, dan Worker pada perangkat/emulator Android.
4. Pastikan semua materi, assessment, referensi, dan Playground tetap dapat diakses.

## Batasan audit
Audit ini merupakan pemeriksaan statis terhadap sumber HTML/JavaScript. Keberhasilan runtime pada perangkat Android belum dapat dinyatakan sebelum pengujian emulator/perangkat nyata.
