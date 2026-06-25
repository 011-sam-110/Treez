<p align="center">
  <img src="docs/logo.png" width="160" alt="Treez logo">
</p>

<h1 align="center">Treez</h1>
<p align="center">A Windows desktop tool that builds formal tree-survey sentences from button taps and pastes them straight into your report.</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows-0078D6?logo=windows&logoColor=white">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/built%20with-PySide6-41CD52?logo=qt&logoColor=white">
  <img src="https://img.shields.io/badge/version-2.0.0-success">
</p>

Treez (the *Survey Sentence Generator*) speeds up arboricultural surveys. Instead of typing the
same BS 5837 observations over and over, you tap phrase buttons to assemble a sentence, then hit
**GO** and it pastes itself into whatever field your cursor is in (a survey app, a spreadsheet, a
form). It also has an optional phone companion so you can type one-handed in the field, and a
Groq-backed "Clean" button that rewrites a rough note into formal report language.

## ✨ Features

- **Tap to build a sentence** — phrase buttons grouped into tabs (Numbers, Observations, Crown, Condition, Groups, Species) compose the sentence in the box at the top.
- **GO pastes it anywhere** — GO minimises the window, copies the sentence, and sends Ctrl+V into the field your cursor is in.
- **Phone companion** — a built-in web server shows the sentence box on your phone; connect over Wi-Fi by scanning a QR code, or start a free Cloudflare tunnel to use it from anywhere. Typing and GO sync live both ways.
- **AI Clean (Groq)** — rewrites your draft into polished BS 5837 report language with a Groq LLM; the button greys out automatically when you are offline.
- **Usage sorting** — the phrases you tap most float to the top of each tab automatically.
- **Smart suggestions** — a suggestions strip recommends phrases from other tabs based on what you have used before.
- **Field Mode** — a high-contrast dark theme for outdoor screens.
- **Edit phrases in-app** — add, rename, recolour or delete phrases, tabs and whole categories, no code required.
- **Auto-update** — on launch it checks GitHub Releases; when a newer build exists it shows an Update button that downloads and restarts the app.

## 🛠 Stack

Python 3.10+ · PySide6 (Qt) for the desktop GUI · pyautogui + pyperclip for the paste · the
`openai` client pointed at the Groq API for AI Clean · `qrcode` + a built-in `http.server` for
the phone companion · PyInstaller for the one-file Windows build.

## 🚀 Install

**Just run it:** download `SurveySentenceGenerator.exe` from
[**Releases**](https://github.com/011-sam-110/Treez/releases/latest) and open it. No installation,
no Python needed.

**Build from source** (Windows, Python 3.10+):

```bash
git clone https://github.com/011-sam-110/Treez.git
cd Treez
# AI Clean needs a Groq key (free at console.groq.com) compiled into the build:
echo 'GROQ_API_KEY = "gsk_..."' > api_keys.py
python build.py            # -> dist/SurveySentenceGenerator.exe
```

To cut a release: bump `APP_VERSION` in `main.py`, run `python build.py`, then upload the new
`.exe` to a tagged GitHub release. Existing installs pick it up via the in-app Update button.

## 🧠 How it works

A single-file PySide6 app (`main.py`, ~2,100 lines). Your phrase library, settings and usage
counts persist as JSON in `%APPDATA%\SurveySentenceGenerator\`:

| File | Contents |
|---|---|
| `phrases.json` | your phrase library |
| `settings.json` | typing delay, clear-after-GO, button text size, theme |
| `usage.json` | phrase usage counts (drives sorting + suggestions) |
| `survey_tool.log` | debug log |

The phone companion runs a small threaded `http.server` that serves one mobile web page; the page
long-polls the desktop so the sentence box stays in sync, and the Cloudflare tunnel is downloaded
on demand only if you choose "works anywhere".

## 🗺 Roadmap

Working Windows app (v2.0.0).

- Known limitation: **AI Clean** needs a Groq API key and an internet connection.
- Known limitation: the **one-click in-app update** only applies to the packaged `.exe`; run from source, the Update button just links you to Releases.
- Known limitation: **Windows only** — the paste uses Windows key automation and the tunnel uses the Windows `cloudflared` build.
</content>
