KATAGAKI STUDIO

Version 2.0.1

AI-Powered Music Lyric Video Generator

KATAGAKI STUDIO is a modern music lyric video creation platform designed to transform uploaded music and lyrics into cinematic, code-inspired lyric videos. It combines AI-assisted lyric transcription, synchronized audio playback, customizable programming-style text, and advanced visual effects in one workspace.

---

Overview

KATAGAKI STUDIO provides tools for creating minimalist lyric videos inspired by programming code aesthetics.

Its signature visual style features:

- Pure black cinematic background.
- Programming-style lyric presentation.
- Multiple syntax highlighting colors.
- Active lyric line with a horizontal highlight bar.
- Blinking cursor animation.
- Depth-of-field blur and glow effects.
- Mirrored text reflection.
- Progressive typing animation.
- Audio-synchronized lyric transitions.

The application is designed to provide a customizable editing experience while maintaining accurate synchronization between music and lyrics.

Features

1. Music Upload

Upload audio files and use them as the soundtrack for your lyric video.

Supported formats depend on browser and application support:

- MP3
- WAV
- Other supported audio formats

Audio controls include:

- Play and pause.
- Volume adjustment.
- Audio seeking.
- Restart playback.
- Current playback time.
- Total audio duration.

2. AI Lyrics Generator

Automatically generate lyrics from uploaded audio using an integrated speech-to-text or singing transcription service.

Features:

- Automatic language detection.
- Filipino / Tagalog transcription.
- English transcription.
- Spanish transcription.
- Japanese transcription.
- Korean transcription.
- Other supported languages.
- Editable transcription results.
- Lyrics correction and regeneration.
- Timestamp support when provided by the transcription engine.

Note: AI transcription requires a configured transcription provider or backend. Transcription results must come from an actual service and must never be fabricated.

3. Lyrics Editor

Manage and customize lyrics before generating the video.

Features:

- Add and delete lyric lines.
- Edit individual lines.
- Reorder lyrics.
- Adjust timestamps.
- Set start and end times.
- Preview individual lyric segments.
- Import and export lyrics.
- Support timestamp formats such as "[00:05.00]".

4. Code Style Selector

Choose how lyrics are displayed using different programming-style syntax templates.

Available presets:

await sing("{{LYRIC}}");

return("{{LYRIC}}");

console.log("{{LYRIC}}");

print("{{LYRIC}}")

const lyric = "{{LYRIC}}";

let lyric = "{{LYRIC}}";

echo "{{LYRIC}}"

function sing() {
    return "{{LYRIC}}";
}

await play("{{LYRIC}}");

type("{{LYRIC}}");

Additional customization:

- Create custom syntax templates.
- Change function names.
- Customize quotation marks.
- Customize punctuation.
- Customize keywords.
- Use the "{{LYRIC}}" placeholder.
- Save and reuse custom styles.
- Preview selected styles instantly.

Changing the code style must not affect lyric timestamps, audio synchronization, or animation timing.

5. Reference Video Preset

The default visual preset follows the project's reference-video aesthetic.

Visual characteristics:

- Vertical 9:16 composition.
- 1080 × 1920 output target.
- Minimalist black background.
- Compact programming-style text composition.
- Multiple visible lyric lines.
- Subtle perspective and diagonal tilt.
- Active-line highlight.
- Blinking cursor.
- Progressive typing.
- Background blur.
- Text reflection.
- Large negative space.

The reference preset can be restored whenever needed.

6. Animation Settings

Customize the visual behavior of lyric text.

Available settings may include:

- Typing speed.
- Text transition.
- Cursor blinking.
- Text glow.
- Blur intensity.
- Reflection opacity.
- Perspective angle.
- Camera movement.
- Highlight opacity.
- Animation duration.

7. Audio and Lyrics Synchronization

KATAGAKI STUDIO uses the audio playback timeline as its master synchronization clock.

Synchronization requirements:

- Lyrics must follow actual audio timestamps.
- Instrumental introductions must remain lyric-free.
- Pausing audio must pause lyric animation.
- Resuming must continue from the same position.
- Seeking must immediately update the active lyric.
- Restarting must reset audio and lyrics together.
- Playback speed changes must preserve synchronization.

The preview and exported video must use the same timing logic.

8. Live Preview

Preview the generated lyric video before exporting.

Preview capabilities:

- Play and pause.
- Restart.
- Audio synchronization.
- Timeline seeking.
- Active lyric preview.
- Animation preview.
- Aspect ratio selection.
- Visual settings preview.

9. Video Export

Export the finished lyric video using the supported encoding pipeline.

Target export settings:

Setting| Target
Resolution| 1080 × 1920
Aspect Ratio| 9:16
Frame Rate| 30 or 60 FPS
Video Format| MP4 or supported WebM
Audio| Included
Synchronization| Audio-based timeline

Export progress, errors, and completion status must reflect actual processing results.

Important: Export functionality requires a working video encoding implementation. The application must never display fake export success.

---

Installation

Requirements

- Modern web browser.
- HTML5 support.
- JavaScript enabled.
- Audio playback support.
- Canvas API support.
- Web Audio API support.
- MediaRecorder support where applicable.
- FFmpeg.wasm or another supported encoding solution for video export.
- Backend and API credentials when AI transcription is enabled.

Getting Started

1. Download or clone the project repository.
2. Open the project folder.
3. Configure the required application settings.
4. Configure the AI transcription backend if needed.
5. Run the project using a local development server.
6. Open the application in your browser.

Example:

git clone YOUR_REPOSITORY_URL
cd katagaki-studio

For a simple static frontend, a local development server can be used.

Do not expose private API keys in frontend JavaScript or public configuration files.

---

Project Structure

Suggested project organization:

KATAGAKI-STUDIO/
│
├── index.html
├── style.css
├── script.js
│
├── assets/
│   ├── icons/
│   ├── fonts/
│   └── images/
│
├── js/
│   ├── audio-engine.js
│   ├── lyrics-engine.js
│   ├── ai-transcription.js
│   ├── code-styles.js
│   ├── animation-engine.js
│   ├── preview-engine.js
│   └── export-engine.js
│
├── backend/
│   ├── server.js
│   └── .env.example
│
├── README.md
└── LICENSE

This is a suggested structure. Actual filenames and folders should match the implemented project.

---

Technology Stack

Technology| Purpose
HTML5| Application structure
CSS3| Interface and visual styling
JavaScript| Application logic
Canvas API| Lyric video rendering
Web Audio API| Audio playback and synchronization
MediaRecorder API| Supported video recording
FFmpeg.wasm| Video encoding where configured
Web Workers| Background processing
IndexedDB| Project and data storage
LocalStorage| Application preferences

---

Project Management

The application is designed to support:

- Create new projects.
- Rename projects.
- Save projects.
- Reopen existing projects.
- Delete projects.
- Save lyrics and timestamps.
- Save selected code styles.
- Save animation settings.
- Restore previous editing sessions.

Local project storage should use appropriate browser storage technologies.

---

Privacy and Security

- Keep private API credentials on the backend.
- Validate uploaded audio files.
- Handle unsupported formats properly.
- Avoid unnecessary external file transfers.
- Explain when audio is sent to an external transcription service.
- Release temporary audio and video resources when no longer needed.
- Protect backend endpoints and sensitive configuration.

---

Responsive Design

KATAGAKI STUDIO is intended to support:

- Android devices.
- iOS devices.
- Tablets.
- Desktop computers.
- Different browser window sizes.

The interface should provide responsive controls, mobile-friendly editing, and no unnecessary horizontal overflow.

---

Branding and Ownership

Project Name: KATAGAKI STUDIO
Version: v2.0.1
Owner / Developer: Aldwin Padronia

Official Facebook Page:
https://www.facebook.com/katagaki.nnn

Branding information belongs to the application interface and documentation. It must not appear as an unwanted watermark, logo, footer, or credit inside exported lyric videos.

---

Development Principles

KATAGAKI STUDIO follows these principles:

1. Functionality over appearance.
2. Accurate audio and lyrics synchronization.
3. Real AI transcription instead of simulated results.
4. Real video rendering instead of fake export buttons.
5. Clean and maintainable code architecture.
6. Responsive interface design.
7. Efficient memory and resource management.
8. Consistent preview and export output.
9. User-controlled visual customization.
10. No unnecessary branding in exported videos.

---

Version History

v2.0.1

- Expanded AI lyrics generation specifications.
- Added automatic lyrics generation after music upload.
- Added lyrics editing and timestamp controls.
- Added strict music-to-lyrics synchronization requirements.
- Added multiple programming-style lyric templates.
- Added custom code style creation.
- Expanded reference-video visual customization.
- Improved preview and export specifications.
- Added project management and persistence requirements.
- Expanded responsive design and performance requirements.

---

License

License terms should be defined in the project's actual license file.

Do not assume that the project is open-source or assign an open-source license without the owner's authorization.

---

KATAGAKI STUDIO v2.0.1
Create. Synchronize. Visualize.
