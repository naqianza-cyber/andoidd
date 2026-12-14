MEJA PANGGUNG - BUILD APK DENGAN GITHUB ACTIONS

PENTING:
- ZIP ini adalah proyek sumber + konfigurasi build, bukan APK siap instal.
- Build dijalankan oleh GitHub Actions secara online.
- Hasil workflow ini adalah DEBUG APK untuk uji coba, belum signed release APK.

LANGKAH DARI HP ANDROID:
1. Buat/login akun di https://github.com
2. Buat repository baru, misalnya: meja-panggung-android
3. Upload seluruh isi ZIP ini ke repository (bukan upload file ZIP sebagai satu file).
   Pastikan folder .github/workflows ikut ter-upload.
4. Buka tab Actions pada repository.
5. Pilih workflow "Build Meja Panggung APK".
6. Tekan "Run workflow" lalu tombol hijau "Run workflow".
7. Tunggu sampai workflow selesai dengan tanda centang hijau.
8. Buka hasil run tersebut, cari bagian Artifacts, lalu unduh
   "meja-panggung-debug-apk".
9. Ekstrak ZIP artifact, lalu instal app-debug.apk di Android.

CATATAN:
- Jika tombol Actions tidak terlihat, buka tab More atau menu repository.
- Jika build gagal, buka run yang gagal dan kirim screenshot log error.
- APK debug dapat dipasang untuk pengujian, tetapi bukan distribusi final.
- APK ini memuat aplikasi web secara lokal melalui Capacitor, bukan alamat Netlify.
- Badge Netlify yang disisipkan dari sisi hosting tidak otomatis ada di file lokal;
  jika masih terlihat, perlu diperiksa lagi sumber HTML/skripnya.
