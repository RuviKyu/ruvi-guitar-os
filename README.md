# RUVI KYU // GUITAR RESPEC OS v4.4

**An interactive guitar learning OS with MIDI import, band mixing, and real-time highway playback.**

![Version](https://img.shields.io/badge/version-v4.4-blue)
![Status](https://img.shields.io/badge/status-active-brightgreen)
![Tech](https://img.shields.io/badge/tech-vanilla%20JS%20%2B%20Web%20Audio-yellow)

---

## 🎸 What Is This?

**Ruvi Guitar OS** is a browser-based guitar learning platform that transforms MIDI files and Guitar Pro scores into interactive, playable highway experiences. Think "Guitar Hero meets a practice tool" — with full band mixing, tempo control, and real-time visual feedback.

### Key Features

- **🎵 MIDI & Guitar Pro Import** — Drop in `.mid`, `.gp`, `.gp3`, `.gp4`, `.gp5` files and get instant playable charts
- **🎛️ Band Mixer** — 4-track instrument mixing (lead, rhythm, bass, drums) with per-part faders and mute/solo
- **⚡ Real-Time Highway** — Note highway with pitch detection, practice mode, and wait-for-note gating
- **🎯 Tempo Control** — Tap tempo, BPM presets (60/90/120/140/160), and exact BPM entry
- **📊 Visual Feedback** — Real-time note tracking, combo counter, accuracy metrics, and miss detection
- **🎼 Tab View** — Full tablature display with synchronized playhead
- **💾 Export** — Save arrangements as Ruvi JSON or export to MIDI
- **🌐 Cloud Sync** — Optional cloud backup of your arrangements and progress

---

## 🚀 Quick Start

### Local Development

```bash
# Clone the repo
git clone https://github.com/RuviKyu/ruvi-guitar-os.git
cd ruvi-guitar-os

# Serve locally (any static server works)
# Option 1: Python
python -m http.server 8000

# Option 2: Node.js
npx serve .

# Option 3: Cloudflare Workers (production)
wrangler dev
```

Open `http://localhost:8000/public/index.html` in your browser.

### Production Deployment

This app is deployed as a **Cloudflare Worker** serving static assets from `/public`.

```bash
# Install Wrangler CLI
npm install -g wrangler

# Deploy
wrangler deploy
```

See `wrangler.jsonc` for configuration.

---

## 🎮 How to Use

### 1. Load a Song

- **MIDI**: Drag `.mid` files onto the highway
- **Guitar Pro**: Import `.gp`, `.gp3`, `.gp4`, `.gp5` files
- **Ruvi JSON**: Load pre-arranged songs from the library or cloud

### 2. Play Along

- **Highway Mode**: Notes scroll down; hit them with keyboard (keys 1-6) or mouse
- **Practice Mode**: Enable "Wait for Note" to pause on each note until you play the right pitch
- **Loop Section**: Select a section from the dropdown to loop it indefinitely

### 3. Adjust Tempo

- **Tap Tempo**: Click the BPM button repeatedly to detect tempo
- **Presets**: Quick buttons for common practice speeds (60, 90, 120, 140, 160)
- **Exact BPM**: Type a specific BPM (40-300 range)
- **Speed Slider**: Fine-tune from 25% to 125% of original speed

### 4. Mix Your Band

- Open the **Instrument Mixer** from the highway
- Adjust faders for each part (lead, rhythm, bass, drums)
- Mute/solo individual tracks
- Use **Balance Mix** to reset to 100%/85% preset

### 5. Export Your Work

- **Ruvi JSON**: Save full arrangement with all settings
- **MIDI**: Export notes for use in other DAWs
- **Cloud**: Sync to your Ruvi cloud account (optional)

---

## 🛠️ Tech Stack

- **Frontend**: Vanilla JavaScript, Tailwind CSS, Font Awesome
- **Audio**: Web Audio API for synthesis and playback
- **MIDI**: Custom MIDI parser + Guitar Pro reader (via `alphatab`)
- **Styling**: Tailwind CSS (CDN) + custom dark theme
- **Deployment**: Cloudflare Workers + static assets

### Dependencies

- [Tailwind CSS](https://tailwindcss.com) — Utility-first CSS framework
- [Font Awesome 6.5.1](https://fontawesome.com) — Icon library
- [Google Fonts](https://fonts.google.com) — Outfit, Plus Jakarta Sans, Inter, JetBrains Mono
- [alphatab](https://github.com/panmanj/alphatab) — Guitar Pro file reader

---

## 📁 Project Structure

```
ruvi-guitar-os/
├── public/
│   ├── index.html          # Main app (single-file, ~478KB)
│   ├── sounds/             # Audio samples & license
│   └── vendor/             # MIDI/GP readers, instrument balance
├── worker.js               # Cloudflare Worker entry point
├── wrangler.jsonc          # Worker configuration
├── package.json            # Dependencies
├── CHANGELOG-v4.4.md       # Version history
└── README.md               # This file
```

---

## 🎨 UI Features

- **Dark Theme** — Obsidian/panel color scheme with neon accents
- **Responsive** — Mobile-first design, works on phones/tablets/desktop
- **Keyboard Shortcuts** — Full keyboard control for hands-free playing
- **Accessibility** — Semantic HTML, ARIA labels, screen reader support
- **Safe Area** — Respects device notch/home indicator (iOS/Android)

---

## 🐛 Known Issues

- **iOS Safari**: `100dvh` viewport lock can cause layout shifts on some devices
- **Audio Latency**: Web Audio API timing varies by device; use headphones for best results
- **Large MIDI Files**: Files >10MB may take a moment to parse

---

## 🤝 Contributing

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the LICENSE file for details.

**Audio Samples**: FluidR3Mono sound bank is licensed under its own terms (see `public/sounds/FluidR3Mono-LICENSE.md`).

---

## 🙏 Acknowledgments

- **alphatab** — For the excellent Guitar Pro file reader
- **FluidR3Mono** — For the high-quality General MIDI sound bank
- **Tailwind CSS** — For the utility-first styling framework
- **Font Awesome** — For the comprehensive icon library

---

## 📊 Stats

![GitHub code size](https://img.shields.io/github/languages/code-size/RuviKyu/ruvi-guitar-os)
![GitHub last commit](https://img.shields.io/github/last-commit/RuviKyu/ruvi-guitar-os)
![GitHub repo size](https://img.shields.io/github/repo-size/RuviKyu/ruvi-guitar-os)

---

**Built with ❤️ for guitarists everywhere.**

*Ruvi Kyu // Guitar Respec OS v4.4 — Where practice meets performance.*