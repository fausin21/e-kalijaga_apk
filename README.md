# 📱 E-Kalijaga APK (Android Native)

Aplikasi Android **native (Kotlin)** untuk sistem manajemen pesantren **E-Kalijaga**, memuat `http://157.15.44.82:3000/login`.

Versi native ini menggantikan versi Flutter sebelumnya — APK jauh lebih kecil, start-up lebih cepat, dan hemat RAM.

## 📥 Download APK

| Versi | File | Ukuran |
|-------|------|--------|
| 1.0.0 | [`release/E-Kalijaga-v1.0.0.apk`](release/E-Kalijaga-v1.0.0.apk) | ~4 MB |

## ✨ Fitur Utama

| Fitur | Keterangan |
|-------|-----------|
| 🌐 WebView Penuh | Semua halaman web berjalan di dalam app |
| 🎬 Putar Video | Video inline & fullscreen (landscape) |
| 🔒 HTTP/HTTPS | Support mixed content (server lokal) |
| ⬅️ Back Navigation | Tombol back Android untuk navigasi web |
| 📶 Cek Koneksi | Layar khusus jika tidak ada internet + tombol coba lagi |
| 🔄 Pull to Refresh | Tarik ke bawah untuk reload halaman |
| 📷 Kamera & Mikrofon | Izin otomatis untuk scan QR / media |
| 🌙 Splash Screen | Image splash custom |
| 📁 Upload File | Support upload foto/dokumen dari website |

## 🚀 Cara Build APK

### Prasyarat
- JDK 17 (atau JBR dari Android Studio)
- Android SDK (compileSdk 35)

### Langkah-langkah

```bash
# 1. Set JAVA_HOME (Windows)
set JAVA_HOME=C:\Program Files\Android\Android Studio\jbr

# 2. Build APK release
gradlew.bat assembleRelease

# APK tersedia di:
# app/build/outputs/apk/release/app-release.apk
```

## 📁 Struktur Project

```
e-kalijaga_apk/
├── app/
│   └── src/main/
│       ├── java/com/ekalijaga/app/
│       │   ├── MainActivity.kt     # WebView utama + video fullscreen + upload
│       │   └── SplashActivity.kt   # Splash screen (2 detik)
│       └── res/
│           ├── layout/             # activity_main, activity_splash
│           └── drawable-nodpi/     # splash_image.png
├── release/                        # Hasil build APK
└── splash.png                      # Source gambar splash (opsional)
```

## ⚙️ Konfigurasi

### Ganti URL Server
Edit `app/src/main/java/com/ekalijaga/app/MainActivity.kt`:
```kotlin
companion object {
    const val BASE_URL = "http://157.15.44.82:3000/login"
}
```

### Ganti Nama Aplikasi
Edit `app/src/main/res/values/strings.xml`:
```xml
<string name="app_name">E-Kalijaga</string>
```

### Ganti Image Splash
- Ganti `app/src/main/res/drawable-nodpi/splash_image.png`
- Atau langsung ganti `splash.png` di root lalu copy ulang ke res

## 🛠️ Troubleshooting

**Halaman tidak bisa dibuka?**
- Pastikan HP terhubung ke jaringan yang sama dengan server `157.15.44.82`
- Server harus aktif

**Build error?**
- Pastikan JDK 17 dan Android SDK 35 terpasang
- `usesCleartextTraffic="true"` sudah aktif untuk HTTP biasa

## 🔒 Signing

Release APK ditandatangani dengan `debug.keystore` (untuk distribusi internal/simple).
Untuk Play Store, ganti di `app/build.gradle.kts` bagian `signingConfigs` dengan keystore produksi.
