u can deadass load from a site on lively wallpaper use the netlify link or make ur own link


# Monochrome Katana: Widgets

A monochrome katana live wallpaper and browser widget bundle built for **Lively Wallpaper** (and optionally hosted on **Netlify** for HTTPS embed support). It pairs a looping MP4 background with a top HUD pill (clock, Open-Meteo weather, optional Lively system telemetry), a fading cursor trail, and a collapsible music widget.
https://monochrome-katana-live-wallpaper.netlify.app
## What We Built

- **Top HUD Pill (`#notch-hud`)**: Displays the live clock, Open-Meteo weather (`°F` / `°C` with configurable latitude/longitude), optional Lively system usage (`CPU` / `RAM`), and a **Music** panel toggle.
- **Fading Cursor Trail (`#trail-canvas`)**: Smooth pointer trail that decays over time and can be toggled off via Lively properties.
- **Music Widget (`#music-panel`)**:
  - **Local files**: Pick audio files from your computer (such as `Downloads`) or drag-and-drop them onto the panel.
  - **Direct audio links**: Paste direct `.mp3`, `.ogg`, `.wav`, `.m4a`, `.flac`, or `.aac` URLs.
  - **Platform links & embeds**: Detects YouTube, SoundCloud, and Spotify links, loads an embedded player when supported, and provides an **Open External** fallback.
  - **Playlist management**: Per-row remove buttons (`×`) with `localStorage` persistence for remote/embed links and blob URL cleanup for local files.
- **Lively Wallpaper Hooks**: Implements `livelyPropertyListener`, `livelyWallpaperPlaybackChanged` (pausing video, audio, and embeds when paused), and `livelySystemInformation`.

## Folder Structure

```text
.
├── assets/
│   └── aaxcpc6n7y.mp4        # Looping background video (add manually if not committed)
├── fonts.css                 # Poppins @font-face declarations
├── index.html                # Main wallpaper & widget page
├── LivelyInfo.json           # Lively metadata (Type: 1, FileName: index.html)
├── LivelyProperties.json     # Lively customization controls
├── netlify.toml              # Static publish & Referrer-Policy config for Netlify
└── README.md
```

## How to Use in Lively Wallpaper

1. Place all files above at the **root** of your wallpaper folder (avoid double extensions like `index.html.html`).
2. Make sure `assets/aaxcpc6n7y.mp4` is present so `#bg-video` does not fall back to black.
3. Open **Lively Wallpaper** → **Add Wallpaper** → select the folder (or a flat ZIP whose contents sit at the archive root, not inside a nested subfolder).
4. Customize temperature unit, latitude/longitude, and cursor trail in Lively's wallpaper properties.
5. In Lively **Settings → Wallpaper**, ensure the web engine (WebView2 / CEF) is enabled so HTML/JS wallpapers run instead of video-only mode.

## Hosting on Netlify (Optional)

Opening `index.html` via `file://` can restrict third-party embeds (especially YouTube). Deploying the folder to **Netlify** serves the page over `https://` with `netlify.toml` setting `Referrer-Policy: strict-origin-when-cross-origin`.

1. Confirm `index.html`, `fonts.css`, `netlify.toml`, and `assets/aaxcpc6n7y.mp4` are in your publish folder.
2. Deploy via **Netlify Drop**, Git, or Netlify CLI.

## Known Limitations & Notes

- **Downloads folder access**: Browsers and WebView2 cannot silently scan `Downloads`; use the **Files** button or drag-and-drop.
- **Spotify embeds**: Full song playback inside an embed depends on account/session/preview restrictions; use **Open External** if needed.
- **Lively vs. WebView**: If Lively fails to import a custom web bundle, verify JSON syntax in `LivelyInfo.json` and `LivelyProperties.json` and check Lively's diagnostics.
