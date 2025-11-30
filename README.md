# 🌦 Weather Dashboard Interaktif

Deskripsi singkat  
Weather Dashboard Interaktif adalah aplikasi web berbasis HTML, CSS, dan JavaScript yang menampilkan informasi cuaca terkini dan prakiraan 5 hari menggunakan API OpenWeather. Aplikasi ini menyediakan fitur pencarian kota, penyimpanan favorit, mode terang/gelap, konversi suhu, dan pembaruan otomatis.

## Fitur Utama
- Menampilkan cuaca saat ini (suhu, kelembaban, kecepatan angin)
- Ikon cuaca dan deskripsi kondisi
- Prakiraan 5 hari
- Pencarian kota dengan saran otomatis
- Simpan kota favorit di localStorage
- Toggle theme Light / Dark
- Konversi suhu °C ↔ °F
- Auto-update (default: setiap 5 menit) dan tombol refresh manual
- Indikator loading dan log aktivitas kecil

## Prasyarat
- Browser modern (Chrome, Firefox, Edge, Safari)
- Koneksi internet (mengambil data dari API OpenWeather)
- API Key OpenWeather (daftar: https://openweathermap.org/api)

## Konfigurasi API Key
- Buka file `index.html`\
- Temukan baris:
```javascript
var API_KEY='YOUR_API_KEY_DI_SINI';
```
- Ganti `'YOUR_API_KEY_DI_SINI'` dengan API Key dari OpenWeather.

Catatan: API key akan terlihat di front-end. Untuk produksi, pertimbangkan menyimpan key di server side atau gunakan proxy untuk menyembunyikannya.

## Menjalankan Aplikasi (lokal)
- Metode 1 — Buka file langsung:
  - Buka `index.html` di browser.  
  - Jika fetch untuk API gagal karena pembatasan file://, gunakan server lokal.
- Metode 2 — Jalankan server lokal (direkomendasikan):
  - Python 3:
    ```
    python3 -m http.server 8000
    ```
    kemudian buka: `http://localhost:8000/index.html`.
  - Node (http-server):
    ```
    npx http-server -p 8000
    ```
    lalu buka `http://localhost:8000/index.html`.

## Struktur Proyek
- /index.html — Halaman utama (HTML + inline JavaScript)
- /styles.css — Styling aplikasi
- /README.md — Dokumentasi proyek

(Opsional) Jika Anda menempatkan JavaScript di file eksternal, gunakan `script.js` dan tambahkan:
```html
<script src="script.js"></script>
```

## Pengembangan Selanjutnya (Ide)
- Deteksi lokasi pengguna via geolocation
- Background dinamis berdasarkan kondisi cuaca
- Menambahkan grafik suhu harian
- Notifikasi cuaca ekstrem
- Sinkronisasi favorite ke backend / ekspor daftar favorite

## Troubleshooting
- "Tidak dapat mengambil data" — Pastikan API key benar, dan jalankan lewat server lokal bila perlu.
- "Saran kota kosong" — Daftar kota disarankan secara statis dalam aplikasi; Anda bisa memperluas daftar atau memanfaatkan endpoint geocoding OpenWeather.

## Lisensi
- Silakan gunakan dan modifikasi untuk keperluan pembelajaran. Pertimbangkan menambahkan lisensi (mis. MIT) sesuai kebutuhan.

---

Author: Eugenia Grasela Maia — 2025
