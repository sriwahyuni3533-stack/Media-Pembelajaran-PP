# CIVICS HUKUM – Kuis Interaktif Pancasila

Aplikasi web statis berbasis HTML/CSS/JS yang berisi kuis pilihan ganda (20 soal HOTS), esai dengan penilaian otomatis sederhana, ruang kolaborasi lokal, dan rekap hasil.

## Struktur Folder
```
civics-hukum-quiz/
├── index.html
├── styles/
│   └── style.css
├── scripts/
│   └── app.js
├── assets/
│   └── (tempatkan aset lokal Anda di sini, opsional)
├── .github/
│   └── workflows/
│       └── pages.yml
├── .gitignore
├── LICENSE
└── README.md
```

## Cara Menjalankan Secara Lokal
1. **Opsi mudah:** buka `index.html` langsung di browser (Chrome/Edge/Firefox).
2. **Dengan server lokal (disarankan untuk TTS/fitur tertentu):**
   - VS Code + ekstensi *Live Server* → klik **Go Live**.
   - atau gunakan Python:
     ```bash
     python -m http.server 5500
     # lalu buka http://localhost:5500
     ```

> Catatan: Aset gambar/suara saat ini diambil dari URL daring. Jika ingin **offline**, unduh aset ke folder `assets/` lalu ubah sumbernya di `index.html` / `app.js` / `style.css` sesuai kebutuhan.

## Deploy ke GitHub Pages
1. Buat repo baru di GitHub, mis. `civics-hukum-quiz`.
2. Unggah seluruh isi folder ini.
3. Pastikan terdapat workflow **Pages** (`.github/workflows/pages.yml`) yang sudah disediakan.
4. Buka tab **Actions** → jalankan workflow **Deploy to GitHub Pages** (jika belum otomatis).
5. Masuk ke **Settings → Pages** dan pastikan **Source**: *GitHub Actions*.
6. Situs akan tersedia di: `https://<username>.github.io/civics-hukum-quiz/`

## Kustomisasi
- **Soal PG** ada di `scripts/app.js` (array `questions`).
- **Rubrik Esai** ada di `essayRules` dan fungsi `scoreEssay` di `app.js`.
- **Gaya tampilan** ada di `styles/style.css`.

## Lisensi
Proyek ini dirilis di bawah lisensi **MIT** (bebas digunakan & dimodifikasi).
