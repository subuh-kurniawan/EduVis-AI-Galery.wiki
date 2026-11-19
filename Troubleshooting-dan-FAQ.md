# 🛠️ Troubleshooting & FAQ

## 1. "WebGPU is not supported / detected"
- Gunakan **Google Chrome** atau **Microsoft Edge** versi terbaru.
- Di Linux atau sistem tertentu, aktifkan flag `chrome://flags/#enable-unsafe-webgpu`, lalu relaunch browser.

## 2. Tab/Browser Crash (Out of Memory)
- Model yang dipilih melebihi kapasitas RAM/VRAM perangkat.
- Segarkan halaman dan pilih varian yang lebih ringan seperti **Gemma 4 E2B-it** atau **E4B-it**.

## 3. Mikrofon Ditolak di Perangkat LAN Lain
- Pastikan sertifikat CA lokal dari `https://IP-MAC:1234/api/lan-ca` sudah dipasang dan dipercaya penuh (**Always Trust** / **Certificate Trust Settings**), lalu muat ulang halaman.

## 4. Suara TTS Lokal Tidak Keluar di EduVis Live
- Sesi akan otomatis beralih ke **Realtime Native** agar percakapan tetap berjalan.
- Untuk mengaktifkan suara lokal VITS (Wibowo), pastikan model TTS sudah diunduh dengan:
  ```bash
  python3 scripts/download_models.py --only tts
  ```

## 5. Aset Lama Masih Muncul di WebView macOS
- Klik tombol **Muat Ulang** (ikon panah melingkar di pojok kanan atas jendela native). Tombol ini membersihkan cache disk & memori WebKit tanpa menghapus riwayat chat di IndexedDB/localStorage.

---

## 🧪 Uji Regresi & Verifikasi Kode

Sebelum melakukan perubahan pada renderer atau antarmuka Swift WebView, jalankan pemeriksaan berikut:

```bash
# Uji regresi rendering (Node.js built-in test runner, tanpa npm install)
npm run test:regressions

# Pemeriksaan tipe Swift WebView (macOS)
xcrun swiftc -sdk "$(xcrun --show-sdk-path --sdk macosx)" -target arm64-apple-macosx13.0 -typecheck gemma_webview.swift
```
