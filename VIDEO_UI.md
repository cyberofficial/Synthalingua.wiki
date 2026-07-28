# Video Translation UI

The Video Translation UI provides a web-based interface for real-time video translation and transcription with live caption overlays. This interactive tool extends Synthalingua's caption generation capabilities into a video player environment.

---

## Overview

Launch an interactive web player that processes videos with real-time transcription and translation, displaying synchronized captions as the video plays. Perfect for watching foreign language content with live subtitles or creating captioned videos with custom styling.

---

## Quick Start

### Basic Usage

```bash
python synthalingua.py --launchui --portnumber 8000
```

This will:
1. Start a web server on port 8000
2. Open http://localhost:8000/video_player.html in your browser
3. Show an upload area where you can drag & drop video files

### With Pre-loaded Video

```bash
python synthalingua.py --launchui --portnumber 8000 --video_input "path/to/video.mp4"
```

The video will be automatically loaded in the player when the UI opens.

---

## Command-Line Arguments

### Required Arguments

| Argument | Description | Example |
|----------|-------------|---------|
| `--launchui` | Enable video translation UI mode | `--launchui` |
| `--portnumber` | Web server port (required with --launchui) | `--portnumber 8000` |

### Optional Arguments

| Argument | Description | Default | Example |
|----------|-------------|---------|---------|
| `--video_input` | Path to video file to load automatically | None | `--video_input videos/movie.mp4` |
| `--model_dir` | Directory where AI models are stored | `models` | `--model_dir E:/AI_Models` |
| `--serverip` | IP address for web server | `127.0.0.1` | `--serverip 0.0.0.0` |
| `--https` | HTTPS port (optional) | None | `--https 8443` |
| `--debug` | Enable debug output | False | `--debug` |

> **Note**: `--portnumber` is required when using `--launchui`. There is no default port - you must explicitly specify a port (e.g., 8000).

---

## Supported Video & Audio Formats

The video UI supports common video formats:
- **MP4** (.mp4) - Recommended
- **MKV** (.mkv)
- **AVI** (.avi)
- **MOV** (.mov)
- **WebM** (.webm)
- **FLV** (.flv)
- **WMV** (.wmv)
- **M4V** (.m4v)

### Supported Audio Formats

Audio files are also supported (will display with black video background):
- **MP3** (.mp3)
- **WAV** (.wav)
- **FLAC** (.flac)
- **M4A** (.m4a)
- **AAC** (.aac)
- **OGG** (.ogg)
- **OPUS** (.opus)
- **WMA** (.wma)

---

## Features

### 1. Video Upload & Management

- **Drag & Drop**: Simply drag a video file onto the upload area
- **File Browser**: Click the upload area to browse for files
- **Change Video**: Click "📁 Change Video" button to load a different video anytime
- **Supported Formats**: MP4, MKV, AVI, MOV, WebM, FLV, WMV, M4V, and audio files (MP3, WAV, FLAC, M4A, AAC, OGG, OPUS, WMA)

### 2. Real-Time Translation & Transcription

**Model Selection:**
- **Whisper (BaseWhisper)**: Original OpenAI implementation, most compatible
- **FasterWhisper**: CTranslate2-optimized, faster inference (recommended)
- **OpenVINO**: Intel hardware acceleration (best for Intel CPUs/iGPUs/dGPUs/NPUs)

**Model Sizes:**
- `tiny` (~1GB) - Fastest, least accurate
- `base` (~1GB) - Good balance (default)
- `small` (~2GB)
- `medium` (~5GB)
- `large-v2` (~10GB)
- `large-v3` (~10GB) - Most accurate

**Device Selection:**
- Auto-detect (recommended)
- CPU
- CUDA (NVIDIA GPU)

**Language Options:**
- Source Language: Auto-detect or specify (Japanese, Korean, Chinese, Spanish, etc.)
- Target Language: English, Spanish, French, German, Japanese, etc.
- Enable/Disable Translation

### 3. Vocal Isolation (Demucs)

Remove background music and noise before transcription for improved accuracy:

**Enable Vocal Isolation:**
- Checkbox: "Enable Vocal Isolation (Demucs)"
- Removes background music/noise using AI-powered audio separation
- Requires full audio preprocessing before transcription starts

**Demucs Models:**
- `htdemucs` (Recommended) - Best quality
- `htdemucs_ft` - Fine-tuned version (slower, better)
- `htdemucs_6s` - 6-source separation
- `mdx` - MDX Challenge Winner (faster)
- `mdx_extra` - Extra training data
- `mdx_q` - Quantized (fastest)
- `mdx_extra_q` - Quantized + extra data
- `hdemucs_mmi` - Hybrid v3
- `hdemucs` - Original Hybrid v3
- `demucs` - Original time-domain

**Parallel Jobs:**
- Single-threaded (default) - Slower but uses less CPU/RAM
- 2, 4, or 8 threads - Faster processing, higher CPU/RAM usage

**Use Cases:**
- Music videos with dialogue
- Podcasts with background music
- Videos with heavy background noise
- Interviews in noisy environments

### 4. Silence Detection

Automatically skip silent portions for efficient processing and accurate caption timing:

**Settings:**
- **Enable Silence Detection**: Toggle on/off
- **Silence Threshold**: -50 dB to -20 dB (default: -35 dB)
  - Lower = more aggressive (may cut speech)
  - Higher = more conservative (includes more audio)
- **Min Silence Duration**: 0.1s to 2.0s (default: 0.5s)
  - Minimum silence to skip
- **Min Speech Duration**: 0.05s to 0.5s (default: 0.1s)
  - Filter out short noise bursts

### 5. Video Player Controls

- **Play/Pause**: Space bar or click button
- **Seek Bar**: Click or drag to navigate
- **Volume Control**: Slider with mute toggle
- **Playback Speed**: 0.5x, 0.75x, 1x, 1.25x, 1.5x, 2x
- **Fullscreen**: Toggle fullscreen mode (F key)
- **Timeline**: Shows current position and duration

### 6. Advanced Transcription Settings

**Compression Ratio Control:**
- **Purpose**: Prevents the model from generating repetitive text (hallucinations)
- **Slider Range**: 1.5 to 4.0
- **Presets**:
  - **Strict** (1.9): Aggressive prevention of repetition, may reduce creativity
  - **Default** (2.4): Balanced approach for most content
  - **Lenient** (3.0): Allows more repetition, better for creative content
- **How It Works**: Compression ratio measures how much the model compresses the audio information. Lower values = more compressed output (less repetition). Higher values = less compressed (more natural but may repeat).

**Temperature Control:**
- **Purpose**: Controls the creativity vs. determinism of the transcription
- **Fixed Temperature**: Use a single temperature value instead of falling back
- **Impact**:
  - Lower values (0.0-0.3): More deterministic, consistent output
  - Higher values (0.7-1.0): More creative, varied output
- **Recommendation**: Use default (fallback) for most cases. Use fixed temperature only if you know the specific value that works best for your content type.

### 7. Batch Redo & Section Marking

Redo specific sections of your video without reprocessing everything:

**Section Markers:**
- **[A] Marker**: Mark the start point of a section to redo
- **[B] Marker**: Mark the end point of a section to redo
- **Workflow**:
  1. Play video to the start position, click [A]
  2. Play to end position, click [B]
  3. Click "Redo Section" to reprocess only that segment
  4. Original captions in that section are replaced

**Batch Operations:**
- Select multiple captions in the Editor tab
- Click "Redo" to queue all selected captions for reprocessing
- Useful for fixing multiple problematic sections at once
- Processing queue shows the order of redo operations

**Redo Queue:**
- View all pending redo operations
- Cancel individual items or clear entire queue
- Priority given to sections marked with [A][B] markers

### 8. Caption Styling

Customize how captions appear on the video:

**Text Style:**
- Font Size: 12px - 48px (default: 24px)
- Text Color: Full color picker (default: white)
- Background Color: Full color picker with transparency (default: semi-transparent black)
- Background Opacity: 0% - 100% (default: 70%)

**Position:**
- Top
- Middle
- Bottom (default)

**Display Options:**
- Show translation only (default)
- Show original text alongside translation
- Show both in separate caption areas

### 9. Editor & SRT Import

After processing completes you can edit captions directly in the Editor tab.

- **Per-caption actions:**
   - Play: jump to the caption start and play the video
   - Edit: modify timings, original text, or translation inline
   - Transcribe: run a one-off transcription for that caption to populate the original text field (useful when original text is missing)
   - Redo: queue the caption for batch reprocessing
   - Delete: remove the caption

- **Import SRT (Original / Translation):**
   - Two import buttons are available in the Editor toolbar: "Import Original SRT" and "Import Translation SRT".
   - Upload an SRT file to populate `text` (original) or `translation` fields respectively.
   - The importer validates timings and uses a configurable tolerance (default 100 ms) to decide whether to merge uploaded entries with existing captions or create new caption boxes.
   - If an imported original and translation have matching times (within tolerance) they are merged into a single caption (original + translation).
   - If times differ beyond the tolerance, separate caption boxes are created to preserve the uploader's timing.

**Notes:** The Editor changes are applied to the session in memory; to persist edits export them as SRT/VTT using the Export buttons or save them via provided APIs.

### 10. Caption Export

Export processed captions for use in other applications:

**Export Formats:**
- **SRT** (.srt) - SubRip format (most compatible)
- **VTT** (.vtt) - WebVTT format (HTML5 video)

**Export Button:**
- Click "📥 EXPORT CAPTIONS" after processing completes
- Choose format (SRT or VTT)
- File downloads automatically

---

## Processing Workflow

### Step 1: Upload Video
1. Click upload area or drag & drop video file
2. Video info displays (filename, duration, resolution, FPS)
3. Video thumbnail shown in video player area

### Step 2: Configure Settings
1. **Select Model**: Choose model source and size
2. **Choose Device**: Auto, CPU, or CUDA
3. **Set Languages**: Source and target languages
4. **Enable Features**:
   - Vocal Isolation (optional)
   - Silence Detection (recommended)
5. **Customize Captions**: Font, size, colors, position

### Step 3: Start Processing
1. Click "🎬 START PROCESSING" button
2. Processing begins in background
3. Status bar shows:
   - Current segment being processed
   - Total segments/total segments format (e.g., "20/20 segments")
   - Processing progress percentage
   - Buffer status

### Step 4: Watch with Captions
1. Play button enables when initial buffer is ready
2. Click Play to start video
3. Captions display synchronized with video
4. Processing continues in background ahead of playback
5. Seek anywhere - buffered regions play immediately

### Step 5: Export (Optional)
1. After processing completes, click "📥 EXPORT CAPTIONS"
2. Choose format (SRT or VTT)
3. Save file for use in video editors or other players

---

## Status Bar Information

The status bar at the bottom shows real-time information:

| Indicator | Shows | Example |
|-----------|-------|---------|
| ⏱️ | Current time / Total duration | 1:23 / 5:45 |
| 🔄 | Processing status | "Processing chunk 1/1" |
| 🌐 | Language pair | ja → en |
| 📄 | Segments processed | 20/20 segments |
| 💾 | Progress percentage | 100% |

---

## Keyboard Shortcuts (may not work on all systems)

### Playback Controls
- **Space**: Play/Pause
- **S**: Stop
- **←**: Seek backward 5 seconds
- **→**: Seek forward 5 seconds
- **Shift+←**: Seek backward 30 seconds
- **Shift+→**: Seek forward 30 seconds
- **Home**: Jump to start
- **End**: Jump to end
- **[**: Decrease playback speed
- **]**: Increase playback speed
- **\\**: Reset speed to 1x

### Audio Controls
- **M**: Mute/Unmute
- **↑**: Volume up
- **↓**: Volume down

### Window Controls
- **F**: Fullscreen toggle
- **Esc**: Exit fullscreen

---

## Performance Tips

### For Best Performance:

1. **Use FasterWhisper**: Fastest model source with GPU
2. **Choose Appropriate Model Size**:
   - `base` or `small` for real-time processing
   - `medium` for better accuracy on powerful GPUs
   - `large-v2/v3` for maximum accuracy (requires 10GB+ VRAM)

3. **Enable CUDA**: If you have an NVIDIA GPU
   - Significantly faster than CPU
   - Allows larger models

4. **Adjust Buffer Size**: Based on your system
   - More RAM = can buffer more video ahead
   - Good internet = can stream while processing

5. **Use Silence Detection**: 
   - Reduces processing time
   - Improves caption timing accuracy

6. **Vocal Isolation**: Only when needed
   - Adds significant processing time
   - Best for music videos or noisy audio

### Recommended Settings by Use Case:

**Quick Preview (Fast):**
```
Model: FasterWhisper + base
Device: CUDA (or best available)
Silence Detection: Enabled
Vocal Isolation: Disabled
```

**High Quality (Slow):**
```
Model: FasterWhisper + large-v3
Device: CUDA
Silence Detection: Enabled
Vocal Isolation: Enabled (if needed)
Demucs Model: htdemucs_ft
```

**Music Videos:**
```
Model: FasterWhisper + medium
Device: CUDA
Silence Detection: Enabled
Vocal Isolation: Enabled
Demucs Model: htdemucs or mdx_extra
```

---

## Reprocessing Videos

After processing completes, you can:

1. **Change Settings & Reprocess Same Video**:
   - Adjust model, language, or other settings
   - Click "🎬 PROCESS ANOTHER VIDEO" (button re-enables at 100%)
   - Processing restarts with new settings
   - No need to re-upload video

2. **Load Different Video**:
   - Click "📁 Change Video" button
   - Select new video file
   - Configure settings
   - Click "🎬 START PROCESSING"

---

## Troubleshooting

### Video won't load
- Check file format is supported
- Ensure file path doesn't contain special characters
- Try a different video file
- Check browser console for errors (F12)

### Processing stuck or slow
- Check model download progress (first time only)
- Large models (10GB+) take time to download
- Try smaller model size (base or small)
- Check VRAM availability for GPU processing
- Disable vocal isolation to speed up

### Captions not displaying
- Check "Enable Translation" is checked
- Verify target language is set
- Check caption styling (font size, colors)
- Try adjusting caption position
- Enable debug mode to see detailed logs

### Button stays disabled
- Wait for processing to complete (check status bar)
- Check browser console for errors (F12)
- Refresh page and try again
- Check server logs in terminal

### Out of memory errors
- Use smaller model size (base or small)
- Disable vocal isolation
- Close other applications
- Try CPU instead of GPU
- Process shorter videos

---

## Advanced Usage

### Custom Model Directory

Store models in a custom location:

```bash
python synthalingua.py --launchui --portnumber 8000 --model_dir "E:/AI_Models"
```

Models will download to `E:/AI_Models/FasterWhisper/` instead of default `models/` folder.

### HTTPS Server

Run with both HTTP and HTTPS:

```bash
python synthalingua.py --launchui --portnumber 8000 --https 8443
```

Access via:
- HTTP: http://localhost:8000
- HTTPS: https://localhost:8443

### Remote Access

Allow access from other devices on your network:

```bash
python synthalingua.py --launchui --portnumber 8000 --serverip 0.0.0.0
```

Access from other devices: `http://YOUR_IP:8000/video_player.html`

### Debug Mode

Enable detailed logging:

```bash
python synthalingua.py --launchui --portnumber 8000 --debug
```

Shows:
- Model loading details
- Audio processing steps
- Silence detection regions
- WebSocket events
- Detailed error traces

---

## Architecture Notes

### Processing Strategy

The video UI uses a "single chunk" architecture:
- Entire video processed as one chunk
- Silence detection splits audio into speech regions
- Each region transcribed and translated separately
- Results stored with accurate timestamps
- Captions display based on current playback position

### Real-Time Caption Updates

- WebSocket connection provides live updates during processing
- Segments appear as they're processed (incremental updates)
- Playback can start before full video is processed
- Seeking triggers priority processing if needed

### Session Management

- Each uploaded video creates a unique session ID
- Session persists until user stops or uploads new video
- Can reprocess same video with different settings
- Temporary files cleaned up on completion

---

## Limitations

### Current Limitations:

1. **No Multi-Audio Track Support**: Videos with multiple audio tracks use first track only
2. **No Speaker Diarization**: Cannot distinguish between different speakers
3. **Single Video at a Time**: Process one video per session
4. **Browser Required**: Must access through web browser
5. **Local Processing Only**: No cloud/remote processing support

### Planned Features:

- Multi-audio track selection
- Speaker diarization with color-coded captions
- Batch video processing queue
- Custom caption style presets
- Subtitle import and translation
- Mobile/tablet support

---

## See Also

- [General Usage](./general) - Basic Synthalingua usage
- [Model & Device Options](./model_device) - Model selection and device configuration
- [Output, Captions, and Filtering](./output_filtering) - Caption styling for `--makecaptions` mode
- [Adaptive Batch Processing](./ADAPTIVE_BATCH) - Parallel processing for faster results
- [Troubleshooting](./troubleshooting) - Common issues and solutions
- [Web & Discord Integration](./web_discord) - Web API and webhook features

---

## Examples

### Example 1: Quick Japanese to English Translation

```bash
python synthalingua.py --launchui --portnumber 8000 --model_dir models
```

1. Open http://localhost:8000/video_player.html
2. Upload Japanese video
3. Set Source: Japanese, Target: English
4. Enable Translation
5. Click START PROCESSING
6. Watch with live English captions

### Example 2: High Quality with Vocal Isolation

```bash
python synthalingua.py --launchui --portnumber 8000 --debug
```

1. Upload music video
2. Model: FasterWhisper + large-v2
3. Device: CUDA
4. Enable Vocal Isolation
5. Demucs Model: htdemucs_ft
6. Parallel Jobs: 4
7. Start processing (will take longer due to vocal isolation)

### Example 3: Export Captions for Video Editing

```bash
python synthalingua.py --launchui --portnumber 8000
```

1. Upload and process video
2. After 100% complete, click "📥 EXPORT CAPTIONS"
3. Choose SRT format
4. Use exported file in video editor (Adobe Premiere, DaVinci Resolve, etc.)

---

For command-line caption generation without the UI, see [Output, Captions, and Filtering](./output_filtering).
