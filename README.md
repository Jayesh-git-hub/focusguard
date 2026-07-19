# 👁️ FocusGuard — Eye Tracking Productivity App

> **AI-powered focus enforcer** — look away from your screen and it blasts *"Du bist gut genug"* by KITSCHKRIEG at full volume! 😈

![FocusGuard](https://img.shields.io/badge/MediaPipe-Eye%20Tracking-8b5cf6?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML-Single%20File-06b6d4?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)

## 🚀 What It Does

FocusGuard uses your **webcam + MediaPipe AI** to track your eyes in real-time. The moment you look away (at your phone, sideways, or down), it:

1. Waits for the **grace period** (default 3 seconds)
2. Triggers a **fullscreen alert overlay**
3. Plays **"Gut Genug" by KITSCHKRIEG** (seconds 14–30, looped) at **100% volume**
4. Disappears the instant you look back at the screen ✅

## ✨ Features

- 👁️ **Real-time eye & iris tracking** via MediaPipe FaceMesh
- 🎯 **Gaze zone map** — 3×3 grid showing where you're looking
- 🍅 **Pomodoro Timer** — 25 min work / 5 min break cycles (tracking pauses on breaks!)
- 📊 **Session analytics** — focus %, distraction count, streak timer
- 📋 **Distraction log** — timestamped history of every look-away
- ⚙️ **Configurable** — sensitivity, grace period, volume, custom YouTube video ID
- 🔒 **100% local** — no data ever leaves your browser
- 🎨 **Cyberpunk dark UI** — animated particle background, neon orbs, glassmorphism

## 🛠️ How to Run

> **Important:** Must be served over HTTP (not opened as a file) for YouTube to work.

### Option 1 — Python (Recommended)
`ash
# Clone the repo
git clone https://github.com/Jayesh-git-hub/focusguard.git
cd focusguard

# Start local server
python -m http.server 8080

# Open in Chrome
# http://localhost:8080
`

### Option 2 — VS Code Live Server
Install the **Live Server** extension, right-click index.html → **Open with Live Server**.

## 🎬 Alert Video

The alert plays **seconds 0:14 to 0:30** of *"Gut Genug"* by **KITSCHKRIEG feat. BLUMENGARTEN & SHIRIN DAVID** — looped until you look back.

You can replace it with any YouTube video via the ⚙️ Settings panel (paste the video ID from the URL).

## 🧠 How the Detection Works

| Signal | Method |
|---|---|
| Face presence | MediaPipe FaceMesh |
| Gaze direction | Iris landmark tracking (indices 468, 473) |
| Head pose | Nose deviation from face center |
| Look-down detection | Iris vertical ratio |

## 📁 File Structure

`
focusguard/
└── index.html    # Entire app — single self-contained file
`

## ⚠️ Requirements

- Modern browser (Chrome recommended)
- Webcam
- Internet connection (for MediaPipe CDN + YouTube)

## 📄 License

MIT — do whatever you want with it!

---

Built with ❤️ using [MediaPipe](https://mediapipe.dev/) + vanilla HTML/CSS/JS
