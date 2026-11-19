# 🍎 Panduan Build Aplikasi macOS & Installer DMG

Proyek ini menyediakan dua aplikasi macOS yang dapat dibangun langsung dari kode sumber:
1. **EduVis AI Gallery.app** — Launcher Space Lens + WebView + Pusat Model + LAN HTTPS/QR.
2. **EduVis Native AI.app** — Aplikasi **100% Native SwiftUI Liquid Glass** dengan 13 ruang kerja hybrid, Spotlight Quick Ask (`⌘K`), dan dikte suara native.

![EduVis Native AI Studio](https://raw.githubusercontent.com/subuhkurniawan/EduVis-AI-Galery/main/docs/screenshots/06-eduvis-native-studio.webp)

---

## 📋 Prasyarat
- **macOS 14.0+** (Sonoma atau lebih baru, disarankan Apple Silicon)
- **Xcode Command Line Tools:** jalankan `xcode-select --install` (menyediakan `swiftc`, `xcrun`, `hdiutil`)
- **Python 3.10+**
- Model pendukung sudah diunduh:
  ```bash
  python3 scripts/download_models.py
  ```

---

## 1. Build & Jalankan **EduVis AI Gallery**
- **Build bundle mandiri `.app` saja:**
  ```bash
  python3 scripts/build_dmg.py --app-only
  ```
- **Build/perbarui dan langsung jalankan** (sekaligus memasang ke `~/Applications/`):
  ```bash
  python3 gemma_chat_gui.py
  ```
  Atau klik dua kali `Jalankan Gemma AI Gallery.command`.

---

## 2. Build & Jalankan **EduVis Native AI** (SwiftUI)
```bash
cd EduVisNativeApp
chmod +x build_native_app.sh
./build_native_app.sh

open "EduVisNativeApp/EduVis Native AI.app"
```

![Peluncur 13 Ruang Kerja Hybrid](https://raw.githubusercontent.com/subuhkurniawan/EduVis-AI-Galery/main/docs/screenshots/08-eduvis-native-workspace-launcher.webp)

---

## 3. Build Installer **DMG** Lengkap (Gallery + Native)
Mengompilasi dan mempaketkan kedua aplikasi sekaligus ke dalam `dist/EduVis-AI-Gallery-macOS.dmg`:

```bash
python3 scripts/build_dmg.py
```

Jika kedua bundle `.app` sudah ada dan hanya ingin mengemas ulang `.dmg`:

```bash
python3 scripts/build_dmg.py --dmg-only
```

> **Catatan Gatekeeper macOS:** Karena aplikasi ditandatangani secara lokal (*ad-hoc signing*), saat pertama kali dibuka di Mac lain, klik kanan ikon aplikasi → pilih **Open / Buka**.
