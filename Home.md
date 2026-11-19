# 🤖 Selamat Datang di Wiki EduVis AI Gallery

![EduVis AI Gallery Launcher](https://raw.githubusercontent.com/subuh-kurniawan/EduVis-AI-Galery/main/docs/screenshots/01-eduvis-gallery-launcher.webp)

**EduVis AI Gallery** adalah rangkaian aplikasi AI lokal (*on-device*) berbasis **Gemma 4** dan **LiteRT-LM** yang berjalan sepenuhnya di perangkat Anda — tanpa kunci API berbayar dan tanpa mengirim data ke cloud.

- 🌐 **Halaman Showcase:** https://subuh-kurniawan.github.io/EduVis-AI-Galery/
- 📦 **Repositori:** https://github.com/subuh-kurniawan/EduVis-AI-Galery

---

## 🗺️ Peta Dokumentasi Wiki

| Halaman | Ringkasan Isi |
| :--- | :--- |
| **[🏗️ Arsitektur & Alur Sistem](Arsitektur-dan-Alur-Sistem)** | Dua jalur eksekusi (Browser WASM/OPFS & Desktop/LAN LiteRT-LM GPU), pembagian port `1234`/`1235`/`1236`, dan pipeline rendering. |
| **[🎙️ EduVis Live & Futuristik](Panduan-EduVis-Live-dan-Futuristik)** | Alur lengkap percakapan suara dua arah, VAD, persona Arsi/Narendra & Auto-Kustom, Siri Live Sphere, barge-in, serta perbandingan mode standar vs futuristik. |
| **[🔊 TTS Studio Lokal & Kredit](Panduan-TTS-Studio-Lokal)** | Produksi narasi 100% offline dengan VITS Indonesia, Piper News TTS, RVC opsional, dan atribusi open-source. |
| **[🍎 Build macOS & Installer DMG](Panduan-Build-macOS-dan-DMG)** | Instalasi, skrip unduh model mandiri (`download_models.py`), build EduVis AI Gallery, EduVis Native AI (SwiftUI), dan paket `.dmg`. |
| **[🌐 Akses LAN HTTPS & QR](Akses-LAN-HTTPS-dan-Multi-Perangkat)** | Menggunakan AI lokal dari iPhone, iPad, atau laptop lain lewat Wi-Fi, pemindaian QR, dan kepercayaan sertifikat CA lokal. |
| **[🛠️ Troubleshooting & FAQ](Troubleshooting-dan-FAQ)** | Solusi WebGPU, Out of Memory, izin mikrofon LAN, fallback TTS, serta perintah uji regresi rendering & Swift. |

---

## ⚡ Mulai Cepat (3 Langkah)

```bash
git clone https://github.com/subuh-kurniawan/EduVis-AI-Galery.git
cd EduVis-AI-Galery

# 1. Unduh model pendukung (embedding & TTS Indonesia) ke path lokal
python3 scripts/download_models.py

# 2. Jalankan EduVis AI Gallery di macOS
python3 gemma_chat_gui.py
```
