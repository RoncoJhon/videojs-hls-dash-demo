# Video.js HLS & DASH Demo

A complete, working example of [Video.js](https://videojs.com) playing **HLS** and **DASH** adaptive streams — with automatic device detection, quality selection, and subtitle support.

**[Live Demo](https://aurimarl.github.io/videojs-hls-dash-demo/)** — paste any `.m3u8` or `.mpd` URL and play it instantly.

## Features

- **Auto device detection** — Apple devices get HLS (native), others get DASH (better AV1 support)
- **Manual quality selector** — switch between available resolutions
- **Subtitle support** — auto-discovered from the manifest (with HLS fallback parsing)
- **Thumbnail preview** — seek-bar thumbnail sprites via VTT (hover the progress bar)
- **Hover preview video** — video plays on hover before you click play
- **Poster image** — display a poster frame before playback starts
- **DASH → HLS fallback** — if DASH fails, retries with HLS automatically
- **URL parameters** — link directly to a stream: `?url=https://...&format=hls`
- **Keyboard shortcuts** — Space/K (play), F (fullscreen), M (mute), arrows (seek/volume), C (subtitles)
- **Status log** — see exactly what the player is doing in real-time

## Quick Start

### Option 1: Use the live demo

Open the [GitHub Pages demo](https://aurimarl.github.io/videojs-hls-dash-demo/) and paste any HLS or DASH URL.

### Option 2: Use with your own videos

1. Clone this repo
2. Copy `index.html` into your converted video folder:

```
your-video-folder/
├── index.html            ← this file
├── master.m3u8           ← HLS manifest
├── manifest.mpd          ← DASH manifest
├── 240p/
│   ├── init.mp4
│   ├── chunk_0.m4s
│   └── video.m3u8
├── 720p/ ...
├── 1080p/ ...
├── subtitles/
│   ├── english.vtt
│   └── spanish.vtt
├── thumbnails/           ← optional: seek-bar previews
│   ├── thumb_0001.jpg
│   └── thumbnails.vtt
├── poster/               ← optional: poster image
│   └── hd_image.jpg
└── preview/              ← optional: hover preview
    └── preview.mp4
```

3. Start a local HTTP server:

```bash
# Python
python -m http.server 8000

# Node.js
npx serve .

# PHP
php -S localhost:8000
```

4. Open `http://localhost:8000/index.html`

### Option 3: Link directly to a stream

```
https://aurimarl.github.io/videojs-hls-dash-demo/?url=YOUR_STREAM_URL
https://aurimarl.github.io/videojs-hls-dash-demo/?url=YOUR_STREAM_URL&format=hls
```

## How It Works

### Device Detection

| Device / Browser | Format | Why |
|---|---|---|
| iPhone, iPad | HLS | Native HLS support, no MSE |
| Safari on macOS | HLS | Native HLS, better battery life |
| Chrome, Firefox, Edge | DASH | MSE-based, better AV1 codec support |

### Libraries Used

| Library | Version | Purpose |
|---|---|---|
| [Video.js](https://videojs.com) | 8.10.0 | Core player + built-in HLS (VHS) |
| [dash.js](https://github.com/Dash-Industry-Forum/dash.js) | Latest | DASH playback engine |
| [videojs-contrib-dash](https://github.com/videojs/videojs-contrib-dash) | 5.1.1 | Bridges dash.js into Video.js |
| [videojs-vtt-thumbnails](https://github.com/bensmithett/videojs-vtt-thumbnails) | 0.0.13 | Seek-bar thumbnail previews from VTT |

### Quality Selection

- **DASH mode:** Uses `dash.js` API (`getBitrateInfoListFor`, `setQualityFor`) to list and switch resolutions
- **HLS mode:** Uses Video.js VHS `qualityLevels()` to enable/disable resolution levels
- **Auto (ABR):** Lets the player pick the best quality based on bandwidth

## Expected Folder Structure

This demo is designed to work with the standard output from video packaging tools that produce CMAF-compliant HLS + DASH:

```
video-output/
├── master.m3u8           # HLS master playlist (entry point)
├── manifest.mpd          # DASH manifest (entry point)
├── 240p/                 # Resolution folders with fMP4 segments
│   ├── init.mp4          # Initialization segment
│   ├── chunk_0.m4s       # Media segments
│   ├── chunk_1.m4s
│   └── video.m3u8        # HLS media playlist for this resolution
├── 360p/ ...
├── 720p/ ...
├── 1080p/ ...
├── subtitles/            # WebVTT subtitle files
│   ├── english.vtt
│   └── spanish.vtt
├── thumbnails/           # Seek-bar thumbnail sprites
│   ├── thumb_0001.jpg, thumb_0002.jpg, ...
│   └── thumbnails.vtt    # VTT file mapping timestamps to sprites
├── poster/               # Poster images
│   ├── hd_image.jpg
│   └── low_res_image.jpg
└── preview/              # Hover preview
    └── preview.mp4       # Short preview clip (5 seconds)
```

## Browser Compatibility

| Browser | HLS | DASH | AV1 | H.264 | H.265 |
|---|---|---|---|---|---|
| Chrome 70+ | Via VHS | Via dash.js | Yes | Yes | Partial |
| Firefox 67+ | Via VHS | Via dash.js | Yes | Yes | No |
| Edge 79+ | Via VHS | Via dash.js | Yes | Yes | Yes |
| Safari 14+ | Native | Via dash.js | 16.4+ | Yes | Yes |
| iOS Safari | Native | No | 17+ | Yes | Yes |

## License

MIT

---

Made by [RoncoDev](https://roncodev.com)

This is one step in a video streaming pipeline. **[DASH/HLS Packager](https://roncodev.com)** does all of it in one pass — multi-resolution encoding, thumbnails, subtitles, dual manifests, and a full-featured player.

[Live Demo](https://roncodev.com/demo) | [Download](https://roncodev.com/download)
