<p align="center">
  <img src="assets/banner.svg" alt="Welcome" width="100%">
</p>

<h1 align="center">🌇 Build APK Unified</h1>

<p align="center">Bikin APK langsung dari GitHub Actions, tanpa Android Studio.</p>

---

## ✨ Fitur

| Jenis | Kegunaan | Yang perlu di-upload |
|---|---|---|
| 🌐 **web2apk** | Ubah website jadi APK | Cukup workflow (ikon opsional) |
| 💙 **flutter** | Build proyek Flutter | `flutter-project.zip` |
| 🤖 **native** | Build proyek Android | folder `android/` |

## 🚀 Cara Pakai

1. Buka tab **Actions**.
2. Pilih **Build APK - Unified**, lalu **Run workflow**.
3. Isi jenis proyek, nama app, package name, versi, dan URL (khusus web2apk).
4. Setelah selesai, unduh APK di bagian **Artifacts** (disimpan 30 hari).

## 📁 Struktur

```
.
├── .github/workflows/build.yml
├── assets/banner.svg
├── build-assets/icon.png      # opsional, ikon web2apk
├── flutter-project.zip        # khusus flutter
└── android/                   # khusus native
```

## 🔐 Signing (opsional)

Isi di **Settings → Secrets and variables → Actions** supaya update APK bisa menimpa versi lama:

| Secret | Isi |
|---|---|
| `KEYSTORE_BASE64` | File keystore dalam bentuk base64 |
| `KEYSTORE_PASSWORD` | Password keystore |
| `KEY_ALIAS` | Alias kunci |

## 🩺 Kalau Gagal

Buka run yang merah, lihat nama step-nya, lalu baca baris terakhir log.

> ⚠️ Jangan upload keystore atau token bot ke repo.

---

<p align="center">🐦‍⬛ 🐦‍⬛<br><sub>Dibuat saat senja</sub></p>
