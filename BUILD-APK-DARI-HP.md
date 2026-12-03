# Build APK langsung dari HP Android (tanpa Android Studio)

Project ini sudah memiliki workflow GitHub Actions di `.github/workflows/build-apk.yml`.
GitHub yang akan menjalankan Gradle dan Android SDK di cloud; HP hanya dipakai untuk mengunggah source dan mengunduh hasil APK.

## Langkah
1. Buat akun atau login ke GitHub melalui browser HP.
2. Buat repository baru bernama `OssiytSSH` (boleh Private).
3. Ekstrak ZIP project ini menggunakan aplikasi pengelola file di Android.
4. Upload seluruh ISI folder `OssiytSSH` ke root repository GitHub. Pastikan folder `.github/workflows` ikut ter-upload dan file `build-apk.yml` berada di dalamnya.
   - Jika situs mobile tidak menampilkan file/folder tersembunyi `.github`, aktifkan tampilan file tersembunyi di file manager, atau gunakan GitHub Desktop/Termux git bila sudah terbiasa.
5. Setelah file masuk ke branch `main`, buka tab **Actions** di repository.
6. Pilih workflow **Build OssiytSSH APK**. Jika belum berjalan otomatis, tekan **Run workflow**.
7. Tunggu sampai job **Build debug APK** berstatus hijau/success.
8. Buka hasil run, cari bagian **Artifacts**, lalu unduh `OssiytSSH-v0.2.1-debug-apk`.
9. Ekstrak artifact ZIP tersebut. Di dalamnya ada `app-debug.apk`. Ketuk file APK untuk memasang. Android mungkin meminta izin **Install unknown apps** untuk browser/file manager yang digunakan.

## Catatan
- Ini menghasilkan debug APK untuk pengujian, bukan release APK bertanda tangan untuk distribusi publik.
- APK hanya bisa dianggap berhasil dibuat setelah GitHub Actions selesai sukses dan artifact tersedia.
- Jangan bagikan APK dari sumber yang tidak dikenal. Build dari repository milik sendiri.
