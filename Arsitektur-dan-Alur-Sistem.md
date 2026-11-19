# 🏗️ Arsitektur & Alur Sistem

EduVis AI Gallery dirancang dengan **dua jalur eksekusi** yang saling melengkapi: jalur **Client-Side Browser (WASM/WebGPU)** dan jalur **Desktop & LAN HTTPS (LiteRT-LM GPU)**.

```mermaid
flowchart TD
    User([Pengguna]) --> Mode{Pilih Jalur}

    Mode -->|Browser Client-Side| WASM[Web UI + MediaPipe Web LLM WASM]
    WASM --> OPFS[(OPFS Cache Lokal)]
    WASM --> WebGPU[WebGPU / WebGL]

    Mode -->|macOS App / LAN| Launcher[EduVis AI Gallery / EduVis Native AI]
    Launcher --> Loopback["WebView Loopback HTTP (127.0.0.1:1236)"]
    Launcher --> LAN["LAN HTTPS + QR (IP-MAC:1234)"]
    Loopback --> LiteRT["LiteRT-LM OpenAI API (127.0.0.1:1235 · GPU)"]
    LAN --> LiteRT
    Loopback --> TTS["On-Demand Local TTS Server (VITS / Piper / RVC)"]
    LAN --> TTS

    LiteRT --> Render["Pipeline Rendering: Markdown · KaTeX · Chart.js · Mermaid · PrismJS"]
```

---

## 1. Jalur Client-Side Murni (Browser)
- Menggunakan **MediaPipe Web LLM Inference API** dan WebAssembly (WASM) dengan akselerasi **WebGPU/WebGL**.
- File model `.task` / `.litertlm` diunduh sekali ke **Origin Private File System (OPFS)** browser sehingga pemuatan berikutnya instan.
- Cocok untuk dijalankan via `python3 server.py` (dengan header COOP/COEP) pada Chrome/Edge di macOS, Windows, maupun Linux.

## 2. Jalur Desktop macOS & Server LAN
- Launcher Python (`gemma_chat_gui.py`) menyalakan backend internal **LiteRT-LM** pada `127.0.0.1:1235` dengan delegasi GPU Metal.
- Aplikasi desktop **EduVis AI Gallery** (Swift/WebKit) mengakses UI lokal pada `http://127.0.0.1:1236`.
- Aplikasi **EduVis Native AI** (100% SwiftUI Liquid Glass) mendukung Dual Engine (Pure Swift LiteRT-LM + Python LiteRT-LM server) serta 13 ruang kerja hybrid (Native & Web Asli).
- Server **LAN HTTPS** berjalan di `https://IP-MAC:1234` dengan sertifikat CA lokal otomatis dan pemindai/generator QR lokal.
- **Local TTS Server** (`tts_server.py`) dijalankan *on-demand* hanya saat dipanggil oleh EduVis Live atau TTS Studio, dengan pembersihan memori otomatis saat idle.

## 3. Pipeline Rendering & Ekspor Visual
- **Markdown & Matematika:** Render real-time dengan KaTeX dan PrismJS syntax highlighting.
- **Flowchart & Mindmap:** Menggunakan Mermaid dengan normalisasi otomatis (menjaga label edge, mengutip tanda baca pada node mindmap, serta konversi blok `flowchart`/`markmap`).
- **Ekspor:** Grafik Chart.js dan tabel Markdown menyediakan tombol **PNG**; diagram Mermaid menyediakan **SVG** dan **PNG** (membuka dialog simpan native di macOS).
