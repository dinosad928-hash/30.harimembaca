# KOMUNITAS 30 HARI MEMBACA - PABOBA
> *"Pantang Bobo Sebelum Baca"* • **اِقْرَأْ (Bacalah!)**

Website resmi **Komunitas 30 Hari Membaca (PABOBA)** yang dirancang responsif untuk Laptop, Tablet, dan Smartphone.

## Struktur File Repository
- `index.html` — File utama website (berisi tampilan, animasi, menu pendaftaran Google Form, dan penampil laporan PDF).
- `vercel.json` — Konfigurasi optimal untuk Vercel agar URL bersih dan file laporan `.pdf` dapat langsung dibaca di browser.
- `README.md` — Dokumentasi panduan pengelolaan repository ini.

## Cara Mengupdate Tautan Pendaftaran (Google Form)
1. Buka file `index.html` di GitHub lalu klik ikon **Edit (Pensil)**.
2. Cari tautan placeholder berikut dan ganti dengan link Google Form asli Anda:
   - `https://forms.gle/daftar-c30hm-paboba` (Join C30HM)
   - `https://forms.gle/daftar-nlc-paboba` (Join NLC)
   - `https://forms.gle/daftar-event-paboba` (Join Event PABOBA)
   - `https://forms.gle/daftar-saturasa-paboba` (Join Circle SATURASA)
3. Klik **Commit changes**.

## Cara Mengunggah Laporan PDF (C30HM, NPC, NLC)
1. Unggah file PDF laporan Anda ke repository ini (contoh: `laporan-c30hm.pdf`).
2. Buka `index.html` dan cari bagian `REPORT_PDF_LINKS` di dalam `<script>`:
   ```javascript
   const REPORT_PDF_LINKS = {
     'Laporan Challenge 30 Hari Membaca (C30HM)': 'laporan-c30hm.pdf',
     'Laporan Next Page Challenge (NPC)': '',
     'Laporan Next Line Challenge (NLC)': ''
   };
   ```
3. Simpan perubahan (**Commit changes**), dan Vercel otomatis menayangkan laporan tersebut lengkap dengan pratinjau serta tombol unduh.