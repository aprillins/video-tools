# video-tools

CLI tools for video processing: slow-motion and upscaling.

## Requirements

- **ffmpeg** — `brew install ffmpeg`
- **opencv-contrib-python** — `pip install opencv-contrib-python` (only needed for `upvid`)
- **Python 3.9+**

Add `~/video-tools` to your PATH to call from anywhere (`~/.zshrc`):

```zsh
export PATH="$HOME/video-tools:$PATH"
```

---

## slowvid — Slow down video

### Usage

```
slowvid <input> [options]
```

### Options

| Flag | Default | Description |
|------|---------|-------------|
| `-o, --output` | auto | Output file path |
| `-s, --speed` | `0.5` | Speed multiplier (e.g. 0.5 = half speed) |
| `--mute` | off | Remove audio |
| `--smooth` | off | Motion-compensated frame interpolation |
| `--smooth-preset` | `medium` | `fast` / `medium` / `slow` |

### Examples

```
slowvid video.mp4                       # half speed
slowvid video.mp4 -s 0.25              # quarter speed
slowvid video.mp4 -s 1.5               # 1.5x speed up
slowvid video.mp4 --smooth             # smooth slow-mo
slowvid video.mp4 --smooth --smooth-preset slow
slowvid video.mp4 --mute               # no audio
slowvid video.mp4 -o output.mp4        # custom output
```

### How it works

- **Basic mode:** ffmpeg `setpts` filter stretches the timeline. Audio uses `atempo` (chained for extreme speeds beyond 0.5–2.0 range).
- **Smooth mode:** Also applies ffmpeg's `minterpolate` filter after `setpts` to generate interpolated frames via motion estimation, creating smooth slow-motion instead of duplicate frames.

---

## upvid — Upscale video

### Usage

```
upvid <input> [options]
```

### Options

| Flag | Default | Description |
|------|---------|-------------|
| `-o, --output` | auto | Output file path |
| `-s, --scale` | `2` | Scale factor: 2x, 3x, 4x, or 8x |
| `-m, --model` | auto | AI model: `fsrcnn`, `espcn`, `lapsrn`, `edsr` |
| `--method` | `ai` | `ai` (OpenCV DNN) or `lanczos` (ffmpeg) |
| `--sharpen` | `0` | Sharpening strength 0–10 (default: 0) |
| `--denoise` | `0` | Denoise strength 0–10 (default: 0) |

### Models

| Model | Scales | Speed | Quality |
|-------|--------|-------|---------|
| `fsrcnn` | 2, 3, 4 | Fastest | Decent |
| `espcn` | 2, 3, 4 | Fast | Good |
| `lapsrn` | 2, 4, 8 | Moderate | Good |
| `edsr` | 2, 3, 4 | Slowest | Best |

### Examples

```
upvid video.mp4                         # 2x AI upscale (FSRCNN)
upvid video.mp4 -m espcn               # use ESPCN model
upvid video.mp4 -s 4                   # 4x upscale
upvid video.mp4 --sharpen 5            # with sharpening
upvid video.mp4 --denoise 5            # with denoising
upvid video.mp4 --method lanczos       # fast ffmpeg scaling
upvid video.mp4 -o output.mp4          # custom output
```

### How it works (AI mode)

1. **ffprobe** detects source FPS and resolution.
2. **ffmpeg** extracts all frames as PNGs to a temp directory.
3. **OpenCV dnn_superres** upscales each frame with the chosen model.
4. **Unsharp mask** applied per-frame if `--sharpen` is set.
5. **ffmpeg** reassembles the upscaled frames with original audio.

Models are auto-downloaded from GitHub on first use and cached at `~/.cache/upvid/models/`.
