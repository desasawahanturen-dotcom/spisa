# SPISA Browser — SMP Islam Sawahan

Aplikasi Android browser ujian berbasis proyek CBT Exam Browser. Identitas aplikasi telah disesuaikan untuk SMP Islam Sawahan.

## Konfigurasi awal

- Nama aplikasi: **SPISA Browser**
- Sekolah: **SMP Islam Sawahan**
- URL awal Garuda CBT: `http://192.168.0.2/ujianspisa`
- Android minimum: API 24 (Android 7.0)
- Build: GitHub Actions, JDK 17, Android SDK 34

## Build APK

Setelah isi ZIP diunggah ke repository GitHub, buka tab **Actions** dan jalankan workflow **Build SPISA Browser APK**. Hasil APK tersedia pada bagian **Artifacts** dengan nama `SPISA-Browser-debug`.

## Catatan penting sebelum digunakan

1. URL menggunakan HTTP dan alamat IP privat. HP harus berada di jaringan sekolah yang dapat menjangkau server `192.168.0.2`.
2. Build ini adalah versi awal untuk pengujian, bukan rilis produksi.
3. Fitur screen pinning bukan kiosk penuh pada semua HP pribadi.
4. Logo pada layar awal masih ikon sementara. Ganti dengan logo resmi SMP Islam Sawahan sebelum rilis.
5. Package ID aplikasi: `id.sch.smpisawahan.spisabrowser`.
6. Release signing belum dikonfigurasi. Buat keystore baru yang dimiliki sekolah dan simpan password sebagai GitHub Actions Secrets sebelum membuat APK release.
7. Jangan menggunakan atau mengunggah ulang `release-keystore.jks` dari proyek sumber. File tersebut sengaja dihilangkan dari salinan ini.

## Struktur

- `android/`: aplikasi Android Kotlin.
- `.github/workflows/build-android.yml`: workflow untuk membangun APK debug.
- `ios/`: source iOS dari proyek sumber; belum disesuaikan atau diuji untuk SPISA.
