# Mizan — Panduan Membuat APK lewat GitHub

Proyek ini adalah aplikasi Android sederhana yang membuka aplikasi web Mizan (Apps Script).
GitHub Actions akan membangun file APK secara otomatis setiap kali ada perubahan, tanpa iklan.

## 1. Buat repository
1. Login ke https://github.com → klik **+** (kanan atas) → **New repository**.
2. Repository name: `mizan-android`.
3. Pilih **Public** (supaya murid bisa mengunduh APK dari halaman Releases tanpa login).
4. Jangan centang apa pun lainnya → **Create repository**.

## 2. Unggah file proyek
1. Ekstrak `mizan-android.zip` di laptop.
2. Di halaman repository baru, klik **uploading an existing file**.
3. Buka folder hasil ekstrak, **pilih semua isinya** (folder `.github`, `app`, dan file lainnya), lalu seret ke halaman GitHub.
4. Tunggu semua file selesai terunggah → klik **Commit changes**.
5. Periksa: di halaman repository harus terlihat folder `.github`, `app`, dan file `build.gradle`.
   Jika folder `.github` tidak ikut, lihat bagian **Jika folder .github tidak terunggah** di bawah.

## 3. (Sudah otomatis) Build pertama akan gagal
Setelah unggah, tab **Actions** akan menjalankan build pertama dan **gagal** dengan pesan
"Secret KEYSTORE_BASE64 belum diisi". Ini normal — lanjutkan ke langkah 4.

## 4. Isi kunci penanda tangan (Secrets)
1. Di repository: **Settings → Secrets and variables → Actions → New repository secret**.
2. Secret pertama:
   - Name: `KEYSTORE_BASE64`
   - Secret: tempel **seluruh isi** file `KEYSTORE_BASE64.txt` (satu baris panjang).
3. Secret kedua:
   - Name: `KEYSTORE_PASSWORD`
   - Secret: tempel isi file `KEYSTORE_PASSWORD.txt`.
4. Simpan kedua file itu beserta `mizan-release.jks` di Google Drive pribadi.
   **Jangan unggah ke repository.** Tanpa kunci ini, versi baru tidak bisa memperbarui aplikasi yang sudah terpasang.

## 5. Jalankan build
1. Buka tab **Actions** → pilih **Buat APK Mizan** (kiri) → **Run workflow** → **Run workflow**.
2. Tunggu ±3–5 menit sampai muncul centang hijau.

## 6. Unduh APK
- Buka halaman repository → bagian **Releases** (kanan) → versi terbaru → klik file `Mizan-v1.0.X.apk`.
- Link halaman Releases ini bisa dibagikan ke murid:
  `https://github.com/NAMA-AKUN-ANDA/mizan-android/releases/latest`

## 7. Instal di HP
1. **Hapus dulu aplikasi Mizan versi WebIntoApp** (kuncinya berbeda, jadi tidak bisa ditimpa).
2. Buka file APK → izinkan "Instal dari sumber tidak dikenal" → **Instal**.
3. Jika muncul peringatan Play Protect → **Detail lainnya → Tetap instal**.

## Mengubah sesuatu
- **Materi/tampilan aplikasi**: cukup ubah Apps Script atau Google Sheet seperti biasa. APK tidak perlu dibuat ulang.
- **Link /exec berubah**: edit `app/src/main/res/values/strings.xml` (baris `app_url`) langsung di GitHub
  (ikon pensil) → **Commit changes**. APK baru akan dibuat otomatis.
- **Ikon**: ganti file di folder `app/src/main/res/mipmap-*`.

## Jika folder .github tidak terunggah
1. Tab **Actions** → **set up a workflow yourself**.
2. Beri nama file `build-apk.yml`, hapus isinya, lalu tempel isi file `.github/workflows/build-apk.yml` dari proyek ini.
3. **Commit changes**.
