# AskMeAI — Website Resmi

Website resmi AskMeAI (statis, satu file `index.html`) dengan tombol download APK Android.

## APK yang dihosting

- Versi: **1.6.1**
- File: `AskMeAI-v1.6.1.apk`, 21.780.740 byte
- SHA-256: `1dd4d681306d99d33edacd252cd87358f1d789b2f04a4e30b0b3d4dbf90d0b15`

APK disimpan sebagai 22 potongan base64 teks di folder `download/` (`part-00.txt` … `part-21.txt`, masing-masing 1.000.000 byte biner sebelum base64). Tombol download di website mengambil semua potongan, menggabungkannya di browser, memverifikasi SHA-256, lalu menyimpan file APK utuh.

## Update APK ke versi baru

1. Pecah APK baru menjadi potongan 1.000.000 byte, encode base64, simpan sebagai `download/part-XX.txt` (hapus potongan lama bila jumlahnya berkurang).
2. Perbarui di `index.html`: label versi, `PARTS`, `EXPECTED_SIZE`, `EXPECTED_SHA256`, dan SHA-256 di footer.
3. Push ulang, lalu verifikasi dengan mengunduh semua potongan dari URL live dan mencocokkan SHA-256 hasil rakitan dengan APK asli.
