# Petualangan Ceria — Flutter 2D Platformer

Proyek Flutter game platformer 2D dengan orientasi landscape, 50 stage, lima tema dunia, boss, senjata, checkpoint, dan kontrol sentuh.

## Isi proyek
- `lib/main.dart` — kode utama aplikasi Flutter.
- `assets/audio/bgm_adventure.wav` — musik latar orisinal loop-friendly.
- `assets/sprites/` — pose karakter, lembar sprite referensi monster/boss, dan efek visual.
- `assets/backgrounds/` — referensi visual tema dunia.
- `assets/ui/` — panel, tombol, dan referensi HUD/kontrol.
- `assets/app_icon.png` — ikon aplikasi.
- `.github/workflows/build.yml` — build APK otomatis melalui GitHub Actions.

## Cara build APK di GitHub
1. Ekstrak ZIP ini.
2. Unggah seluruh isi folder ke repositori GitHub (branch `main`).
3. Buka tab **Actions**.
4. Pilih workflow **Build Android APK** lalu jalankan **Run workflow**.
5. Setelah selesai, unduh artifact `petualangan-ceria-apk`.

## Catatan aset
Musik latar WAV sudah dihubungkan ke pemutar audio game. Efek suara gameplay lama tetap dipertahankan melalui synthesizer internal. File showcase monster, latar, dan VFX merupakan lembar referensi visual; belum semuanya berupa sprite transparan terpisah yang sudah dianimasikan di dalam gameplay.
