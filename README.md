# Petualangan Ceria — Modernisasi Awal

Game platformer 2D side-scrolling berbasis Flutter. Orientasi permainan landscape.

## Isi pembaruan
- Memperbaiki entrypoint Flutter: `lib/main.dart` sekarang tersedia.
- Mempertahankan kode game, 50 stage, lima tema dunia, boss, senjata, checkpoint, dan kontrol sentuh.
- Memperbarui tampilan menu utama ke gaya dark-fantasy modern dengan panel transparan, aksen cyan, dan tombol kesulitan yang lebih rapi.
- Mempertahankan mesin BGM dan SFX yang sudah ada (musik dan efek sintetis di dalam kode).
- Menyiapkan folder `assets/sprites`, `assets/backgrounds`, `assets/ui`, dan `assets/audio` untuk aset tambahan.
- Memperbarui workflow GitHub Actions untuk membuat APK release.

## Cara memakai di GitHub
1. Ekstrak ZIP ini.
2. Unggah seluruh isi folder proyek ke repository GitHub (replace file lama).
3. Pastikan branch utama bernama `main` atau `master`.
4. Buka tab **Actions**, pilih **Build Android APK**, lalu jalankan workflow atau push perubahan.
5. Setelah selesai, unduh artifact bernama `petualangan-ceria-apk`.

## Catatan penting
- Folder aset telah disiapkan, tetapi paket ini belum berisi sprite-sheet karakter/monster transparan atau file musik eksternal baru. Karakter dan dunia permainan masih digambar melalui Canvas; audio yang tersedia masih dihasilkan secara sintetis dari kode.
- Flutter SDK tidak tersedia di lingkungan pembuatan ZIP ini, sehingga APK belum dapat diuji build secara lokal. Verifikasi hasil kompilasi melalui GitHub Actions.
- Jangan menghapus folder `lib/` atau memindahkan `lib/main.dart`; itu adalah titik masuk aplikasi Flutter.
