# Status Saver

Simpan status WhatsApp & WA Business dan unduh video, audio, serta foto dari YouTube, TikTok, Instagram, Facebook, dan lainnya.

**Download versi terbaru:** [Releases](https://github.com/dit1304/statussaver/releases/latest)

Dibuat oleh [@kakatiri](https://t.me/kakatiri)

---

## Cara merilis update

1. Naikkan `versionCode` dan `versionName` di `app/build.gradle.kts`, lalu build APK release dengan `release.jks` yang sama.
2. Buat release baru di tab **Releases** (tag mis. `v1.5`) dan upload `StatusSaver-v1.5.apk`.
3. Edit `update.json` di repo ini:
   - `versionCode` / `versionName` sesuai versi baru
   - `changelog` (pakai `\n` untuk baris baru)
   - `apkUrl`: `https://github.com/dit1304/statussaver/releases/download/v1.5/StatusSaver-v1.5.apk`
   - `force`: `true` jika update wajib
4. Commit. Aplikasi akan menampilkan popup update saat dibuka berikutnya.
