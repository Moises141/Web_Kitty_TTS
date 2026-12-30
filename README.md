# Web Kitty TTS

**Web Kitty TTS** (`v0.1.0`) is an on-device neural text-to-speech Chrome extension (Manifest V3) powered by **KittenTTS v0.8** and **ONNX Runtime Web**. All speech synthesis runs locally in your browser—no cloud APIs or external audio uploads required.

Built by **Moises**.

---

## Features

- **100% on-device inference:** Synthesizes 24 kHz mono speech locally inside a dedicated Web Worker (`workers/tts-worker.js`) hosted by an MV3 offscreen document (`offscreen/offscreen.html`).
- **Three bundled models:** Switch between compact int8, balanced micro, and full-precision WebGPU-capable models directly from the popup.
- **Eight voices:** `Bella`, `Jasper`, `Luna`, `Bruno`, `Rosie`, `Hugo`, `Kiki`, and `Leo`.
- **Multiple ways to read aloud:**
  - **Read selection** from the popup, the right-click context menu (*"Read aloud with Web Kitty TTS"*), or keyboard shortcut **`Alt+Shift+K`**.
  - **Read this page** using the built-in article extractor (prefers `<article>`, `<main>`, or `[role="main"]`, scoring nodes and stripping nav/header/footer/cookie boilerplate).
- **Floating in-page player:** Compact bottom-right overlay with **Pause / Resume**, **Stop**, and **Close** controls (toggleable via *"Show floating player on page"*), supporting automatic light/dark mode.
- **Playback controls & export:** Adjustable speed (`0.5×–2.0×` in `0.1` steps), silence trimming (50 ms lead / 250 ms tail), and one-click **Save WAV** export (`web-kitty-tts-<voice>.wav`, 16-bit PCM mono).
- **Built-in Diagnostics:** Collapsible event log inside the popup with a **Copy** button for troubleshooting model loading and generation.
- **Theme support:** `System`, `Light`, and `Dark` modes persisted in `chrome.storage.local`.

---

## Bundled Models & Runtimes

| Model ID | Label | Approx. Size | Params / Precision | Files | WebGPU |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `nano-int8` *(default)* | Nano (Compact) | ~25 MB | 15M (`int8`) | `models/kitten_tts_nano_v0_8.onnx`, `models/voices.npz` | No (`wasm` only) |
| `micro` | Micro (Balanced) | ~41 MB | 40M | `models/kitten_tts_micro_v0_8.onnx`, `models/Micro_voices.npz` | No (`wasm` only) |
| `nano-fp32` | Nano (GPU, full precision) | ~56 MB | 15M (`fp32`) | `models/kitten_tts_nano_fp32_v0_8.onnx`, `models/Nano_fp32_voices.npz` | Yes *(experimental)* |

> Selecting **GPU · WebGPU (experimental)** automatically switches the model to `nano-fp32`; selecting `nano-int8` or `micro` automatically switches the runtime back to **CPU (`wasm`)**.

---

## Installation (Load Unpacked)

**Requirements:** Google Chrome **116+** (uses `chrome.runtime.getContexts` and Offscreen Documents).

1. Clone or download this repository (note: this repo currently contains the ready-to-load extension build directly at the root):
   ```bash
   git clone https://github.com/Moises141/Web_Kitty_TTS.git
   ```
2. Open Chrome and navigate to `chrome://extensions`.
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the `Web_Kitty_TTS` folder.

---

## Usage

1. Highlight text on any standard web page and press **`Alt+Shift+K`**, right-click → **Read aloud with Web Kitty TTS**, or open the toolbar popup and click **Read selection**.
2. To read a full article, open the popup and click **Read this page**.
3. Use the popup or floating player to **Pause / Resume**, **Stop**, adjust **Speed** (`0.5×–2.0×`), or **Save WAV**.
4. Text is chunked into segments of up to 280 characters (preserving common abbreviations like `Mr.`, `Mrs.`, `Dr.`, `vs.`, `etc.`) and played back seamlessly via `AudioContext`.

> Chrome restricts content script injection on internal pages (`chrome://`, `chrome-extension://`, `edge://`, `about:`, `devtools://`, `view-source:`).

---

## Architecture & Permissions

```text
Web_Kitty_TTS/
├── manifest.json            # Manifest V3 config (COOP/COEP + wasm-unsafe-eval CSP)
├── background/
│   └── service-worker.js    # Offscreen lifecycle, context menu, command & message routing
├── offscreen/
│   ├── offscreen.html       # Offscreen audio playback host
│   └── offscreen.js         # Text chunking, silence trimming, AudioContext & WAV export
├── workers/
│   └── tts-worker.js        # ONNX Runtime + KittenTTS Web Worker (transferable PCM buffers)
├── content/
│   ├── content.js           # Selection reader, article extractor & floating player
│   └── player.css           # Overlay styles (light/dark)
├── popup/
│   ├── popup.html / .css / .js
├── chunks/                  # Vite-bundled shared modules (messages, models, tab helpers, ORT)
├── models/                  # Bundled .onnx models and .npz voice packs
├── assets/ & vendor/        # ONNX Runtime WebAssembly binaries
└── icons/                   # 16, 48, and 128 px extension icons
```

### Permissions Explained
| Permission | Why It's Used |
| :--- | :--- |
| `offscreen` | Hosts the offscreen document required for `AudioContext` playback and Web Worker inference in MV3 |
| `storage` | Persists selected model, runtime, voice, speed, theme, and player/diagnostics preferences |
| `activeTab` | Reads the current tab's selection or article content when invoked by the user |
| `scripting` | Injects `content/content.js` and `content/player.css` if not already present on a tab |
| `contextMenus` | Adds *"Read aloud with Web Kitty TTS"* to the text-selection right-click menu |

Security headers configured in `manifest.json`: `cross_origin_embedder_policy: require-corp`, `cross_origin_opener_policy: same-origin`, and `content_security_policy` allowing `'self' 'wasm-unsafe-eval'` for ONNX Runtime WebAssembly.

---

## Known Limitations & Suggested Next Fixes

- **Build output committed instead of source:** This repo currently holds the compiled Vite `dist/` bundle (no `src/`, `package.json`, `.gitignore`, or `LICENSE`). Adding the source tree or a release workflow for the built zip will make contributions and updates much easier.
- **MV3 service worker state:** The last active tab ID is held in a module-level variable; persisting it in `chrome.storage.session` prevents the floating player from losing updates after Chrome suspends the worker.
- **Content script isolation:** Adding an idempotency guard against duplicate `onMessage` listeners and moving the floating player into a Shadow DOM will avoid CSS/ID collisions on host pages.
- **Long WAV exports:** Passing the entire base64 WAV through a single `runtime.sendMessage` call can hit Chrome's extension message size limit on very long articles.
- **Unnecessary worker restarts & error reset:** Toggling runtime restarts the worker even when the selected model forces `wasm`, and popup error handling currently resets displayed status/buttons to `idle`.
