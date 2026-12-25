# WAKTU — Jadwal Sholat Indonesia 2027

Static web app (HTML/CSS/JS murni, tanpa framework) yang menampilkan jadwal
sholat resmi Kemenag 2027 untuk 514 kota/kabupaten.

Desain terinspirasi bahasa visual template "Modulo" (grid Swiss, palet
four-inks navy/amber/sky/pink, tipografi grotesque berat, motif geometris,
pill rows, band warna full-bleed) dengan konten orisinal.

## Jalankan lokal

```bash
cd prayer-time-web
python3 -m http.server 8000
# buka http://localhost:8000
```

Harus lewat HTTP server (bukan `file://`) karena data dimuat via `fetch`.

## Deploy

Upload seluruh folder ini ke static hosting apa pun (Cloudflare Pages,
Netlify, GitHub Pages). Tidak ada build step. Ukuran total ±35 MB, hampir
semuanya data JSON per-lokasi di `data/per_location_2027/` — browser hanya
mengunduh file kota yang dipilih (±68 KB) plus `data/locations.json` (±75 KB).

Cache yang disarankan: `data/*.json` boleh di-cache lama (jadwal 2027
tidak berubah), `index.html` cache pendek.

## Fitur

- Pilih provinsi → kota/kabupaten (514 lokasi), tersimpan di localStorage
- Deteksi lokasi via GPS + reverse geocode
- Jadwal hari terpilih: 8 waktu (Imsak–Isya), penanda waktu berikutnya,
  countdown live, progress hari
- Tabel sebulan penuh, 12 bulan 2027
- Zona waktu WIB/WITA/WIT otomatis mengikuti provinsi
- Tanggal dibatasi 1 Jan – 31 Des 2027 (cakupan dataset)

## Data

Sumber: Bimas Islam, Kementerian Agama RI (SIHAT), dikumpulkan dengan
pipeline `kemenag-prayer-scraper` — 187.610 record, tervalidasi 100%.
Refresh tahun berikutnya: jalankan ulang scraper, ganti folder
`data/per_location_2027/` dan sesuaikan rentang tanggal di `index.html`.
