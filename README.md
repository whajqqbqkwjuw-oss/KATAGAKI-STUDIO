# KATAGAKI STUDIO v2.0.1

<div align="center">

### PROGRAMMING-CODE MUSIC LYRIC VIDEO STUDIO

**`KATAGAKI STUDIO`** · **`v2.0.1`** · **`9:16 1080x1920`** · **`MASTER AUDIO CLOCK`**

**Official Owner & Developer:** **Aldwin Padronia**  
**Official Facebook:** [https://www.facebook.com/katagaki.nnn](https://www.facebook.com/katagaki.nnn)

</div>

---

## The Aesthetic — Code Over Pure Black

**KATAGAKI STUDIO v2.0.1** turns music into compact, syntax-highlighted lines of code floating across a pure black canvas—no karaoke bars, no bouncing giant captions, no visual clutter, and no filler graphics.

* **Controlled Multi-Line Code Stack:** Previous, active, and upcoming lines stay grouped in a compact vertical band with restrained perspective and balanced black negative space.
* **Editor-Grade Syntax Palette:** Electric cyan/blue, purple, magenta/pink, turquoise/green, yellow, orange, and crisp white highlight distinct code tokens consistently.
* **Active Line Spotlight:** A subtle dark charcoal bar marks the current line while a slim white cursor blinks at the live typing point.
* **Depth Blur & Floor Reflection:** Nearby and distant lines step down cleanly in focus, while a softly blurred, fading vertical reflection sits directly underneath.

---

## Core Capabilities

| Subsystem | What It Delivers |
| :--- | :--- |
| **Master Audio Clock** | Drives lyric appearance, typing progress, cursor state, seeking (forward/backward), pause/resume, restart, playback speed, and timestamp checks directly from the audio playback clock. |
| **10 Code Styles + Custom `{{LYRIC}}`** | Instant switching across `await sing(...)`, `return(...)`, `console.log(...)`, `print(...)`, `const lyric = ...`, `let lyric = ...`, `echo ...`, `function sing() { return ...; }`, `await play(...)`, and `type(...)`, plus custom `{{LYRIC}}` templates saved with your project—without changing lyrics or timestamps. |
| **AI Lyrics & Editor** | Connects to a configured speech-to-text / singing transcription endpoint (`Auto Detect`, `English`, `Filipino / Tagalog`, `Spanish`, `Japanese`, `Korean`, etc.) and pairs with full line editing, `[mm:ss.xx]` timestamps, auto-distribution estimates, per-line audio replay, and conflict warnings. |
| **Projects & Export** | Stores projects, lyrics, timestamps, custom templates, and settings locally (`localStorage` / `IndexedDB`) and renders via Canvas API, Web Audio API, and `MediaRecorder` (`9:16`, `16:9`, `1:1`). |

---

## Project Files

* `index.html` — Complete standalone **KATAGAKI STUDIO v2.0.1** application (dashboard, editor, audio-clock sync engine, code style switcher, canvas renderer, local storage/IndexedDB persistence, and video exporter).
* `README.md` — Project overview, local launch steps, AI transcription setup, and export/attribution rules.

---

## Quick Start

1. Save `index.html` in a folder on desktop or mobile.
2. Open `index.html` directly in a modern browser, or run a local static server (`npx serve .` or `python3 -m http.server 8080`).
3. Upload `.mp3`, `.wav`, or another browser-supported audio track, add or transcribe `[mm:ss.xx]` lyrics, preview in sync, and export.

> **Format & Codec Note:** Video export uses browser `MediaRecorder` and available codecs (`video/webm`, `video/mp4`, etc.). If a target format or resolution is unsupported on your browser or device, an explicit error message is shown so you can switch formats.

---

## AI Transcription Setup

* Never embed private API keys in frontend JavaScript. Use a server-side endpoint or a configured Whisper-compatible transcription endpoint/key.
* If no transcription service or API key is configured, the studio reports that setup is required—never substituting fake or hardcoded sample lyrics.

Sample `.env.example` for a backend proxy:

```env
PORT=3000
TRANSCRIPTION_PROVIDER=whisper
OPENAI_API_KEY=your_server_side_api_key_here
MAX_AUDIO_UPLOAD_MB=50

Clean Export & Ownership Rules
 * Zero Video Branding: Exported videos contain only your uploaded music, your lyrics/timestamps, and your visual/animation settings—no watermarks, no owner name, no Facebook link, no developer credits, no project branding, and no version text.
 * Studio Attribution: Shown inside the app's Dashboard, Sidebar, About, and License pages:
   * KATAGAKI STUDIO v2.0.1
   * Official Owner & Developer: Aldwin Padronia
   * Official Facebook: [suspicious link removed]

