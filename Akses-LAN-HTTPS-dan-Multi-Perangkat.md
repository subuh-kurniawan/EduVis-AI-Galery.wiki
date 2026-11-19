# 🌐 Akses LAN HTTPS & Multi-Perangkat

Saat **EduVis AI Gallery** berjalan di Mac Anda, perangkat lain di jaringan Wi-Fi yang sama (iPhone, iPad, Android, atau laptop lain) dapat langsung mengakses seluruh workspace AI dan mode suara lokal.

![Multi-Device LAN Chat](https://raw.githubusercontent.com/subuhkurniawan/EduVis-AI-Galery/main/docs/screenshots/10-multi-device-lan-chat.webp)

---

## 🔗 Alamat & Endpoint LAN
- **Portal Web:** `https://IP-MAC:1234/`
- **Halaman Langsung:** `/utama.html`, `/VS.html`, `/claude.html`, `/eduVis.html`, `/gemini_live.html`, `/gemini_live_futuristik.html`
- **API OpenAI-Compatible:** `https://IP-MAC:1234/v1` (gunakan spesifikasi model seperti `gemma-3n-E4B,gpu` untuk memilih backend GPU)
- **QR Code Lokal:** Klik tombol **Perangkat lain** pada UI Utama, VS, Claude, atau EduVis Live Futuristik untuk memindai QR langsung dari ponsel/tablet.

---

## 🔒 Mempercayai Sertifikat CA Lokal (Wajib untuk Mikrofon)

Browser modern mewajibkan koneksi HTTPS tepercaya untuk mengaktifkan akses mikrofon (Web Speech / EduVis Live). Unduh sertifikat DER dari:
```
https://IP-MAC:1234/api/lan-ca
```
*(Sertifikat CA tersimpan di server pada `~/Library/Application Support/Gemma AI Gallery/lan-tls/lan-ca.pem`)*

### Pada macOS Klien
1. Unduh sertifikat, buka **Keychain Access**, pilih keychain **login**.
2. Pilih **File → Import Items** dan impor sertifikat tersebut.
3. Buka sertifikat → perluas **Trust** → ubah **When using this certificate** menjadi **Always Trust**.

### Pada iPhone / iPad
1. Unduh profil sertifikat melalui Safari.
2. Buka **Settings → Profile Downloaded** lalu pasang profil.
3. Aktifkan kepercayaan penuh di **Settings → General → About → Certificate Trust Settings**.
4. Muat ulang halaman dan izinkan akses mikrofon.

![Multi-Device LAN Live](https://raw.githubusercontent.com/subuhkurniawan/EduVis-AI-Galery/main/docs/screenshots/11-multi-device-lan-live.webp)

> **Peringatan Keamanan:** Server LAN tidak menggunakan autentikasi. Gunakan hanya di jaringan Wi-Fi tepercaya dan jangan meneruskan port `1234` ke internet publik. Jika IP Mac berubah saat aplikasi berjalan, mulai ulang aplikasi agar SAN sertifikat dan CORS diperbarui.
