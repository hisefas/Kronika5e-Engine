# Kronika 5e — D&D AI RPG Engine

Engine RPG teks responsif (mobile & desktop) yang terinspirasi dari arsitektur **MNO RPG Engine**, dirancang dengan bahasa utama **Bahasa Indonesia / English** dan mekanik otomatis **D&D 5e SRD**.

## Fitur Utama
- **Splashscreen & Home Hub** — Loadscreen berprogress bar, kartu Save Game (multi-slot + ekspor/impor `.json`), dan kartu `[+]` Cerita Baru.
- **Pembuatan Karakter D&D 5e** — Pilih Dunia/DLC, Ras (bonus stat otomatis), Kelas, Latar Belakang, Alignment, *Standard Array* / *Roll 4d6*, dan 18 *Skill Proficiencies*.
- **Otomasi D&D 5e** — Modifier stat, *Proficiency Bonus*, AC otomatis, *Spellbook* + *Spell Slots* + *Save DC*, inventaris & beban, serta *Turn-Based Combat* dengan AI musuh & *Level-Up* otomatis.
- **Dual Game Master** — **GM Lokal** (bisa dimainkan langsung tanpa API key) dan konektor **Live AI API** (OpenAI / OpenRouter / Groq / Ollama).
- **Sistem DLC JSON** — Buat atau impor ekspansi *Story*, *Item*, dan *Monster* baru lewat **DLC Studio** atau template `./dlc/kronika5e_dlc_template.json`.

## Cara Deploy ke GitHub Pages
1. Ekstrak file zip ini dan unggah seluruh isinya (`index.html`, `manifest.json`, `.nojekyll`, `assets/`, `dlc/`, `README.md`) ke repositori GitHub baru.
2. Buka **Settings → Pages** di repositori GitHub kamu.
3. Pada bagian **Build and deployment**, pilih Source **Deploy from a branch**, Branch **main**, Folder **`/ (root)`**, lalu klik **Save**.
4. Dalam beberapa saat, game siap dimainkan di `https://<username>.github.io/<nama-repo>/` (bisa dipasang di layar utama smartphone lewat menu *Add to Home Screen*).

## Struktur Folder
- `index.html` — Aplikasi utama (HTML + Tailwind CDN + Vanilla JS).
- `manifest.json` — Konfigurasi PWA agar ikon & tampilan mobile terasa seperti aplikasi native.
- `.nojekyll` — Menjaga aset disajikan langsung oleh GitHub Pages tanpa proses Jekyll.
- `assets/icon.jpg` — Ikon aplikasi Kronika 5e (1024×1024).
- `assets/banner.jpg` — Banner ilustrasi utama.
- `dlc/kronika5e_dlc_template.json` — Template resmi untuk membuat paket ekspansi DLC.
