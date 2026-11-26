# ReelsMaker

A powerful tool for batch-processing videos into Reels / TikTok / Shorts format, with filters, subtitles and audio overlay.

## Features

- **Batch processing** — process several videos at once
- **Reels / TikTok format** — automatic conversion to vertical 1080x1920
- **Blurred background** — black bars filled with a blurred copy of the video
- **30+ filters** — colour correction, VHS effect, vignette, noise and more
- **Subtitles** — generated with Whisper AI, or loaded from SRT
- **Image overlay** — watermarks and logos (PNG, JPG, GIF)
- **Audio overlay** — background music with volume control
- **Transforms** — zoom, speed, mirror, black-bar cropping
- **Hardware acceleration** — NVIDIA, Intel and AMD codecs
- **Dark and light theme**

## Installation

### Requirements
- Python 3.8+
- FFmpeg

### Steps

1. Clone the repository:
```bash
git clone https://github.com/fnjlabs-arch/ReelsMaker-Pro.git
cd ReelsMaker-Pro
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Download [FFmpeg](https://ffmpeg.org/download.html) and place it in `ffmpeg/bin/` or add it to the system PATH.

4. Run the app:
```bash
python main.py
```

## Usage

1. **Add videos** — drag files in or use the "Add video" button
2. **Adjust settings** — pick output format, filters, subtitles
3. **Process** — click "Process" and choose an output folder

### Settings tabs

| Tab | Description |
|---------|-------------|
| Menu | Output format, codec, preview |
| Transform | Cropping, filters, zoom, speed |
| Overlay | Images, subtitles |
| Audio | Volume, background music |

## Supported formats

**Input:** MP4, MOV, AVI, MKV, FLV, WMV, GIF

**Output:** Original format or Reels/TikTok (1080x1920)

## Dependencies

- PyQt5 — graphical interface
- qtawesome — icons
- faster-whisper — subtitle generation
- FFmpeg — video processing

## Project structure

```
reelsmaker-pro/
├── main.py              # Entry point
├── requirements.txt     # Dependencies
├── ui/                  # Interface
├── utils/               # Utilities
├── workers/             # Background processing
├── resources/           # Styles, icons, presets
└── ffmpeg/bin/          # FFmpeg
```

## Notes

- The interface is currently in Russian; an English UI localisation is planned.
- The bundled `resources/presets/` clips are sample "satisfying video" fillers used by the split-screen mode.

## License

MIT License — see the LICENSE file. Original work Copyright (c) 2026 Magerko.

---

Powered by SadSha
