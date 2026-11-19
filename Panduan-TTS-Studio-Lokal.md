# 🔊 Panduan TTS Studio Lokal & Kredit Open-Source

**TTS Studio AI** (`tts_studio_lokal.html`) bersama backend `tts_server.py` memungkinkan sintesis suara Bahasa Indonesia, Jawa, dan Sunda **100% offline** tanpa API cloud.

![TTS Studio AI Lokal](https://raw.githubusercontent.com/subuhkurniawan/EduVis-AI-Galery/main/docs/screenshots/03-tts-studio-lokal.webp)

---

## ✨ Fitur Utama TTS Studio
- **Mode Autentik & Mode Cerdas (AI):** Membacakan naskah persis kata demi kata atau mengoptimasi/menerjemahkan naskah terlebih dahulu menggunakan Gemma 4 lokal.
- **Karakter Vokal Lokal:** Mendukung profil suara VITS Indonesia (**Wibowo**, **Ardi**, **Gadis**, **Juminten**, **Asep**), **Piper News TTS** (opsional), serta konversi suara **RVC** (opsional).
- **Kontrol Produksi Audio:** Pengaturan energi vokal, tempo bicara (`0.8x`–`1.25x`), pemutaran per segmen, dan penggabungan seluruh segmen ke satu berkas `.wav`.
- **On-Demand & Auto-Cleanup:** Server TTS otomatis menyala saat dibutuhkan dan membersihkan memori saat idle.

---

## 📦 Memasang Model TTS Secara Mandiri

```bash
# 1. Unduh model VITS Bahasa Indonesia (checkpoint_1260000-inference.pth)
python3 scripts/download_models.py --only tts

# 2. Opsional: pasang suara Piper News TTS Indonesia
.venv_tts/bin/python3 -m pip install -r requirements-piper.txt
.venv_tts/bin/python3 scripts/download_piper_news_voice.py
```

---

## 🙏 Kredit & Atribusi Open-Source

- **[drat/TTS-Indonesia-Gratis](https://github.com/drat/TTS-Indonesia-Gratis)** — Integrasi TTS lokal bahasa Indonesia, Jawa, dan Sunda (G2P & profil pembicara Wibowo, Ardi, Gadis, Juminten, Asep).
- **[Wikidepia/indonesian-tts](https://github.com/Wikidepia/indonesian-tts)** — Pelatihan dan rilis model VITS TTS Bahasa Indonesia (`checkpoint_1260000-inference.pth`). *Catatan lisensi pembuat model: **khusus non-komersial (DO NOT USE FOR COMMERCIAL PURPOSES)**.*
- **[coqui-ai/TTS](https://github.com/coqui-ai/TTS)** — Mesin sintesis suara neural VITS.
- **[rhasspy/piper](https://github.com/rhasspy/piper)** & **[okasi/piper-indonesian-news-tts-onnx-q8](https://huggingface.co/okasi/piper-indonesian-news-tts-onnx-q8)** — Runtime Piper ONNX (GPL-3.0-or-later) dan model suara opsional News TTS Bahasa Indonesia.
- **[RVC-Project/Retrieval-based-Voice-Conversion-WebUI](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI)** — Pipeline inferensi konversi suara opsional (RVC & RMVPE).
