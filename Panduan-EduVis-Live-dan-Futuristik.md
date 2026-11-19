# 🎙️ Panduan EduVis Live & EduVis Live Futuristik

Mode **EduVis Live** (`gemini_live.html`) dan **EduVis Live Futuristik** (`gemini_live_futuristik.html`) menghadirkan percakapan suara dua arah real-time dengan model Gemma 4 lokal, ditenagai oleh `live-conversation.js` dan visualizer **Siri Live Sphere** (`siri_live_sphere.js`).

![EduVis Live](https://raw.githubusercontent.com/subuh-kurniawan/EduVis-AI-Galery/main/docs/screenshots/04-eduvis-live.webp)

---

## 🔄 Alur Kerja End-to-End

```mermaid
flowchart LR
    Mic["1. Input Suara / Teks<br/>(Web Speech / SFSpeechRecognizer)"] --> VAD["2. Mode Auto (Silence VAD)<br/>atau Push-to-Talk"]
    VAD --> Persona["3. Persona & Auto-Kustom<br/>(Arsi / Narendra)"]
    Persona --> LLM["4. Streaming LiteRT-LM<br/>(/v1/chat/completions, GPU)"]
    LLM --> Split{5. Pisahkan Output}
    Split -->|Visual| Visual["6a. Render di Layar<br/>(KaTeX, Chart.js, Mermaid, Kode)"]
    Split -->|Prosa Saja| TTS{"6b. Local TTS Server<br/>(On-Demand VITS / Piper / RVC)"}
    TTS -->|Aktif| LocalVoice["7a. Suara Lokal<br/>(Default: Wibowo)"]
    TTS -->|Gagal / Offline| NativeVoice["7b. Fallback Otomatis<br/>(Realtime Native TTS)"]
    LocalVoice --> Out["8. Shared AudioContext + Siri Live Sphere<br/>(Barge-in / Interrupt)"]
    NativeVoice --> Out
```

### Detail Setiap Tahap
1. **Input & Silence VAD:** Pengguna cukup berbicara pada mode **Auto (VAD)** — jeda diam otomatis mengirim transkrip — atau menahan tombol bicara pada mode **Manual / Push-to-Talk** maupun mengetik teks.
2. **Penamaan Asisten & Pergantian Peran Otomatis:**
   - Peran bawaan adalah **Konsultan Profesional EduVis**.
   - Nama asisten mengikuti gender suara TTS: **Narendra** (pria) atau **Arsi** (perempuan, default).
   - Perintah seperti *"ganti peran menjadi tutor matematika"* atau *"berperan sebagai konsultan hukum"* otomatis mengubah persona ke **Kustom**.
3. **Pemisahan Prosa vs Visual:** Rumus KaTeX, grafik Chart.js, diagram Mermaid, dan blok kode dirender di layar, sedangkan mesin TTS **hanya membacakan prosa** agar suara tetap alami.
4. **On-Demand TTS & Fallback Otomatis:** Suara bawaan adalah **Wibowo** (VITS lokal). Bila server TTS lokal gagal atau belum terpasang, sesi otomatis beralih ke **Realtime Native** (suara Indonesia bawaan browser/sistem).
5. **Siri Live Sphere & Barge-in:** Audio diputar melalui *shared* `AudioContext` yang dihangatkan sejak awal untuk latensi minimal dan mendukung potong bicara (*interrupt*) kapan saja.

---

## ⚖️ Perbandingan Mode Standar vs Futuristik

![EduVis Live Futuristik](https://raw.githubusercontent.com/subuh-kurniawan/EduVis-AI-Galery/main/docs/screenshots/05-eduvis-live-futuristik.webp)

| Aspek | EduVis Live (`gemini_live.html`) | EduVis Live Futuristik (`gemini_live_futuristik.html`) |
| :--- | :--- | :--- |
| **Desain UI** | Panel pengaturan lengkap + manajemen riwayat percakapan | Layar lebar sinematik (*HUD stage*) fokus pada sphere & transkrip live |
| **Avatar Sphere** | `execFemale`, `execMale`, ilustrasi `Arsi` & `Narendra` | Siri Live Sphere utama dengan riak audio real-time |
| **Penyimpanan Preferensi** | Persona, persona kustom, model, suara, & fallback TTS disimpan permanen di `localStorage` | Preferensi sesi cepat; fallback TTS berlaku selama sesi berjalan |
| **Fitur Tambahan** | Pintasan langsung ke **TTS Studio Lokal**, Auto/Manual VAD, layar penuh | `Screen Wake Lock`, tombol **Perangkat lain (QR)**, dan **Buka di Browser** |
