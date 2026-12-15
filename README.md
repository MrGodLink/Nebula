# Nebula Player

[![License: MIT](https://img.shields.io/badge/License-MIT-00ffff.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-1.2-ff00ff)
![Single file](https://img.shields.io/badge/build-single%20HTML%20file-181818)

🇬🇧 English · [🇮🇹 Italiano](README.it.md)

A pure-black **OLED** media player that lives in a single HTML file. 10-band equalizer, 7 audio visualizers,
synced LRC lyrics, streaming from YouTube / Vimeo / Dailymotion / Streamable, and real-time video effects.
No installation, no backend, no tracking: open it in a browser and play.

## Features

- **Local playback** of audio and video files, by file picker, folder picker or drag & drop.
- **10-band equalizer** (31 Hz – 16 kHz, ±12 dB) with 14 presets: Flat, Bass, Vocal, Treble, Rock, Pop, Jazz,
  Classical, Dance, Hip-Hop, Metal, Acoustic, Loudness, Speech.
- **7 visualizer modes**: Auto, Bars, Wave, Radial, Particles, Mountains, Tunnel.
- **Synced lyrics** from `.lrc` files. A `.lrc` with the same name as a track is paired automatically.
- **Streams**: paste a YouTube, Vimeo, Dailymotion or Streamable URL, or a direct `.mp4` / `.webm` / `.mp3` link.
- **Video effects** (local video and streams): brightness, contrast, saturation, hue, blur, sepia, grayscale,
  negative, horizontal/vertical mirror, plus 9 presets (Vivid, Cinema, Vintage, Noir, Cool, Warm, Dream…).
- **Playlist** with drag-to-reorder, per-track removal and saving of stream entries.
- **Italian / English** interface, switchable on the fly.
- **Keyboard shortcuts** for everything (press `?` in the app).

## Usage

1. Open the live page (GitHub Pages) or download `docs/index.html` and open it in a modern browser
   (Chrome, Edge, Firefox, Safari).
2. Click **Upload** / **Folder**, drop files on the window, or paste a URL and click **Add**.

> **YouTube tip:** serve the page over `http(s)://`. GitHub Pages works out of the box. If you open the file
> from `file://`, the browser sends no Referer and YouTube answers with error 153. For a quick local test run
> `python -m http.server` in the folder and open `http://localhost:8000`.

### Keyboard shortcuts

| Key | Action | Key | Action |
|---|---|---|---|
| `Space` | Play / Pause | `L` | Toggle lyrics |
| `←` / `→` | Seek −5 s / +5 s | `E` | Toggle equalizer |
| `↑` / `↓` | Volume ±10% | `F` | Fullscreen |
| `M` | Mute | `X` | Video effects panel |
| `N` / `P` | Next / Previous track | `V` | Next visualizer |
| `?` | Show shortcuts | `Esc` | Close dialog |

## Limitations

- Equalizer and visualizer work on **local files** only. They are unavailable for YouTube / Vimeo /
  Dailymotion / Streamable, and for direct remote links (browser CORS restrictions).
- Dailymotion and Streamable play inside their iframe: duration and seeking are not available from the app.
- Local files are **not persisted**: "Save playlist" stores only stream entries (in your browser's
  `localStorage`); local tracks must be added again after a reload.

## Privacy

Everything runs in your browser. Local files are never uploaded and the app has no analytics or telemetry.
Network requests happen only when you play a stream, and go to the respective provider (YouTube, Vimeo,
Dailymotion, Streamable), whose own terms and privacy policies apply. Nebula Player is not affiliated with
any of them.

## Source code

This repository contains **only the built distribution**: the HTML, CSS and JavaScript in `index.html`
are minified and obfuscated, and the readable source is intentionally **not published**.

Please note that obfuscation makes the code hard to read, not impossible to recover: it is not a security
measure. Never rely on it to protect secrets.

## License

Released under the [MIT License](LICENSE). The license applies to the files distributed in this repository,
that is the obfuscated build; publishing it under MIT does not oblige the author to release the original source.

© 2026 Raffaele Catapano
