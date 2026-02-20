# Screen Recording Settings

Settings for OBS Studio and DaVinci Resolve on MacBook Pro.

## Files

| File | Description |
|------|-------------|
| `My-Profile/` | OBS profile (resolution, codec, bitrate) |
| `My-Scenes.json` | OBS scene collection (screen, screen + camera) |
| `Mask.png` | Rounded corners mask for webcam overlay |
| `DaVinci Resolve My Keys.txt` | Custom keyboard shortcuts for DaVinci Resolve |

## OBS Studio

### Profile: My-Profile
- Base (canvas) resolution: 1920x1080
- Output resolution: 1920x1080
- 30 FPS
- Codec: H.264 via Apple VideoToolbox (hardware encoder, minimal CPU load)
- Bitrate: 8 Mbps (~60 MB/min, good quality for screen recording)
- Format: MKV with automatic remux to MP4 after stopping recording
- Audio: 48 kHz, stereo, 160 kbps
- Save location: ~/Desktop

### Approximate File Sizes
- ~60 MB per minute
- ~3.5 GB per hour

### Scene Collection: Screen Recording
1. **Screen** — screen capture only
2. **Screen + Camera** — screen + webcam in the bottom-right corner (draggable)

## Installation

### Profile

1. Open `Profile` → `Import...` → select `My-Profile` folder

2. Select `My-Profile` in the `Profile` menu

The profile will be saved to the folder:

```
~/Library/Application Support/obs-studio/basic/profiles/
```

### Scene

1. Open `Scene COllection` → `Import...` → `Browse...` → select `My-Scenes.json` file

2. Select `My-Scenes` in the `Scene Collection` menu

The profile will be saved to the folder:

```
~/Library/Application Support/obs-studio/basic/scenes/
```

### Adding Rounded Corners to the Camera

If the camera mask is not applied:

1. Select WebCamm source
2. Click the **Filters** button
3. Click the **+** button in the **Effect Filters** section
4. Select **Image Mask/Blend**
5. Set mask via **Path** to `camera-mask.png` (included in this repo)

## DaVinci Resolve Compatibility
- MP4 (H.264) imports perfectly into DaVinci Resolve
- 1080p/30fps is a standard editing format
- MKV → MP4 auto-remux happens automatically after you stop recording

## DaVinci Resolve Keyboard Shortcuts

### Import

1. Open DaVinci Resolve
2. Go to `DaVinci Resolve` → `Keyboard Customization...`
3. Click the `⋯` → `Import Preset...`
4. Select `DaVinci Resolve My Keys.txt`

### Custom key bindings

| Key | Action |
|-----|--------|
| `Q` | Ripple Start to Playhead |
| `W` | Split Clip |
| `E` | Ripple End to Playhead |
