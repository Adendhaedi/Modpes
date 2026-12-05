# Auto Modpes (Android, Kotlin)

Memantau internet (cek HTTP 204 tiap 15 detik). Kalau gagal 3x berturut-turut,
mode pesawat dinyalakan lalu dimatikan lewat Accessibility Service (tanpa root).

## Cara pakai di Android Studio
1. File > New Project > "Empty Views Activity" (Kotlin), package `com.example.automodpes`, minSdk 26.
2. Salin isi folder `app/src/main/` dari sini ke project (timpa AndroidManifest.xml, tambahkan Config.kt dkk.).
3. Di `app/build.gradle(.kts)` pastikan dependensi:
   implementation("androidx.core:core-ktx:1.13.1")
   implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1")
4. Build dan install ke HP.

## Setelah install
- Pengaturan > Aksesibilitas > Auto Modpes > aktifkan.
- Android 13+ (app di luar Play Store): Info App > menu titik tiga > "Izinkan setelan terbatas"
  dulu, baru izin Aksesibilitas bisa diaktifkan.
- Matikan optimasi baterai / izinkan autostart (MIUI, ColorOS, dll).
- Pastikan tile "Mode pesawat" ada di halaman PERTAMA panel Quick Settings.
- Atur nilai di Config.kt (interval, jumlah gagal, lama modpes).
