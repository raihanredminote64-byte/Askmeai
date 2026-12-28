# AskMeAI — Website Resmi

Website resmi AskMeAI (statis, satu file `index.html`) dengan tombol download APK Android.

## APK yang dihosting

- Versi: **1.8.3**
- File: `AskMeAI-v1.8.3.apk`, 21.961.480 byte
- SHA-256: `62a53d75668bd55ca15c84f16325c38f1d4e9fdf812eb37bf40d6b8c86814dae`

APK disimpan sebagai 22 potongan base64 teks di folder `download/` (`part-00.txt` … `part-21.txt`). Tombol download di website mengambil semua potongan, menggabungkannya di browser, memverifikasi ukuran + SHA-256 (gagal tertutup bila WebCrypto tidak tersedia), lalu menyimpan file APK utuh. `announcement.json` harus selalu memuat versi, ukuran, dan SHA-256 yang sama persis.

## Update APK ke versi baru

1. Pecah APK baru menjadi potongan biner, encode base64, simpan sebagai `download/part-XX.txt` (hapus potongan lama bila jumlahnya berkurang).
2. Perbarui di `index.html`: label versi, `PARTS`, `EXPECTED_SIZE`, `EXPECTED_SHA256`, dan SHA-256 di footer. Perbarui juga `announcement.json` dan README ini agar tidak ada SHA basi yang ikut terpublikasi.
3. Push ulang, lalu verifikasi dengan mengunduh semua potongan dari URL live dan mencocokkan SHA-256 hasil rakitan dengan APK asli, serta cek header keamanan live.
