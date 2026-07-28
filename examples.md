# Synthalingua Command-Line Examples

A practical, easy-to-read guide for common Synthalingua workflows. Copy, adapt, and experiment!

---

## Table of Contents
- [1. Video Translation UI (Interactive Browser Player)](#1-video-translation-ui-interactive-browser-player)
- [2. Streaming (Twitch/YouTube/Other)](#2-streaming-twitchyoutubeother)
- [3. Microphone Input (Live Speech)](#3-microphone-input-live-speech)
- [4. File Captioning (Subtitles)](#4-file-captioning-subtitles)
- [4.5. Adaptive Batch Processing (GPU/CPU Optimization)](#45-adaptive-batch-processing-gpucpu-optimization)
- [5. Video Subtitle Processing (Burn/Embed)](#5-video-subtitle-processing-burnembed)
- [6. Saving Transcripts (Text Output)](#6-saving-transcripts-text-output)
- [7. Advanced & Troubleshooting](#7-advanced--troubleshooting)

---

## 1. Video Translation UI (Interactive Browser Player)

The **Video Translation UI** provides a modern web-based interface for watching videos with live caption overlay and translation. Upload videos directly in your browser, configure settings, and watch with synchronized real-time captions.

**Basic: Launch the video translation UI:**
```python
python synthalingua.py --launchui --portnumber 8000
```
Then open your browser to `http://localhost:8000` and upload a video file.


**Launch with specific port:**
```python
python synthalingua.py --launchui --portnumber 8080
```
Access at `http://localhost:8080`


**Launch with HTTPS (self-signed certificate):**
```python
python synthalingua.py --launchui --https 8443
```
Access at `https://localhost:8443`


**Launch with custom model directory:**
```python
python synthalingua.py --launchui --model_dir "D:/AI_Models"
```


**Launch with pre-loaded video:**
```python
python synthalingua.py --launchui --video_input "C:/Videos/myvideo.mp4"
```


**Launch with all settings (network accessible):**
```python
python synthalingua.py --launchui --portnumber 8080 --serverip 0.0.0.0 --model_dir "D:/AI_Models"
```


**Quick start with Japanese video:**
```python
python synthalingua.py --launchui --video_input "C:/Videos/japanese_video.mp4"
```

**Web Interface Features:**
- Drag-and-drop video upload
- Model source selection (Whisper/FasterWhisper/OpenVINO)
- Device selection (Auto/CPU/CUDA/Intel iGPU/dGPU/NPU)
- RAM model size selection (1gb to 11gb-v3)
- Language detection and translation
- Vocal isolation (Demucs) with 10 model options
- Silence detection for faster processing
- Caption styling (font, size, colors, position)
- Real-time buffer status
- Video player controls with keyboard shortcuts
- Export captions as SRT/VTT

**For more details, see:** [Video Translation UI Documentation](./VIDEO_UI)

---

## 2. Streaming (Twitch/YouTube/Other)


**Basic: Translate a Japanese Twitch stream to English (GPU):**
```python
python synthalingua.py --stream https://www.twitch.tv/somestreamerhere --stream_language Japanese --stream_translate --device cuda
```


**With Discord notifications:**
```python
python synthalingua.py --stream https://www.twitch.tv/somestreamerhere --stream_language Japanese --stream_translate --discord_webhook "https://discord.com/api/webhooks/1234567890/1234567890"
```


**With blocklist and auto-blocklist:**
```python
python synthalingua.py --stream https://www.youtube.com/watch?v=abc123 --stream_language Japanese --stream_translate --ignorelist "C:/path/blacklist.txt" --auto_blocklist
```


**Web server restricted to local machine (default):**
```python
python synthalingua.py --stream https://www.twitch.tv/somestreamerhere --stream_language Japanese --stream_translate --serverip 127.0.0.1 --portnumber 8080
```

**With web server output (accessible on your network):**
```python
python synthalingua.py --stream https://www.twitch.tv/somestreamerhere --stream_language Japanese --stream_translate --serverip 0.0.0.0 --portnumber 8080
```


**With cookies (for private/region-locked streams):**
```python
python synthalingua.py --stream https://www.twitch.tv/somestreamerhere --cookies twitch
```


**Stream with cookies from browser (Recommended):**
```python
# Extract cookies from Chrome
python synthalingua.py --stream https://www.twitch.tv/somestreamerhere --cookies-from-browser chrome

# Extract cookies from Firefox
python synthalingua.py --stream https://www.youtube.com/watch?v=abc123 --cookies-from-browser firefox

# Extract cookies from Edge
python synthalingua.py --stream https://www.twitch.tv/somestreamerhere --cookies-from-browser edge
```


**Custom chunk size and padded audio (for better context):**
```python
python synthalingua.py --stream https://www.twitch.tv/somestreamerhere --stream_chunks 4 --paddedaudio 1
```


**Select audio stream quality (YouTube):**
```python
python synthalingua.py --stream https://www.youtube.com/watch?v=abc123 --selectsource bestaudio
```

---

## 3. Microphone Input (Live Speech)


**Transcribe and translate live microphone input to English:**
```python
python synthalingua.py --microphone_enabled --language ja --translate --device cuda
```


**Set a specific microphone by index or name:**
```python
python synthalingua.py --microphone_enabled --set_microphone 2
python synthalingua.py --microphone_enabled --set_microphone "Microphone (Realtek USB2.0 Audi)"
```


**With blocklist and auto-blocklist:**
```python
python synthalingua.py --microphone_enabled --ignorelist "C:/path/blacklist.txt" --auto_blocklist
```


**With padded audio for better context:**
```python
python synthalingua.py --microphone_enabled --mic_chunk_size 3 --paddedaudio 1
```


**Transcribe to a non-English target language:**
```python
python synthalingua.py --microphone_enabled --language en --transcribe --target_language es
```


**List microphones and set by index:**
```python
python synthalingua.py --list_microphones
python synthalingua.py --microphone_enabled --set_microphone 3
```

---

## 4. File Captioning (Subtitles)


**Basic: Generate English captions for a Japanese video file:**
```python
python synthalingua.py --makecaptions --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/captions" --file_output_name "MyCaptionsFile" --language Japanese --device cuda
```


**Compare all models for quality:**
```python
python synthalingua.py --makecaptions compare --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/captions" --file_output_name "MyCaptionsFile" --language Japanese
```


**With vocal isolation (removes music/noise, requires demucs):**
```python
python synthalingua.py --makecaptions --isolate_vocals --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/captions" --file_output_name "MyCaptionsFile"
```


**With silence detection (faster for files with silent periods):**
```python
python synthalingua.py --makecaptions --silent_detect --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/captions" --file_output_name "MyCaptionsFile"
```


**With custom silence threshold (for quiet speech):**
```python
python synthalingua.py --makecaptions --silent_detect --silent_threshold -45.0 --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/captions" --file_output_name "MyCaptionsFile"
```


**With custom silence duration (ignore pauses under 2s):**
```python
python synthalingua.py --makecaptions --silent_detect --silent_duration 2.0 --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/captions" --file_output_name "MyCaptionsFile"
```


**RECOMMENDED: Vocal isolation + silence detection:**
```python
python synthalingua.py --makecaptions --isolate_vocals --silent_detect --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/captions" --file_output_name "MyCaptionsFile"
```


**RECOMMENDED: With custom settings for natural speech with pauses:**
```python
python synthalingua.py --makecaptions --isolate_vocals --silent_detect --silent_threshold -40.0 --silent_duration 1.5 --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/captions" --file_output_name "MyCaptionsFile"
```


**With blocklist filtering:**
```python
python synthalingua.py --makecaptions --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/captions" --file_output_name "MyCaptionsFile" --ignorelist "C:/path/blacklist.txt"
```

---

## 4.5. Adaptive Batch Processing (GPU/CPU Optimization)

Adaptive batch processing intelligently distributes transcription jobs between your GPU and CPU for maximum throughput. It automatically detects your hardware capabilities and optimizes job allocation for the fastest possible processing. This feature works by:

- **Auto-detecting** available GPU VRAM capacity
- **Learning** processing performance from initial batches  
- **Sorting** jobs by predicted time (long jobs → GPU, short jobs → CPU)
- **Allocating** slots dynamically as jobs complete

**When to use:** Large files, batch processing, or when you want maximum hardware utilization. Requires FasterWhisper model source.

**Key arguments:**
- `--adaptive_batch`: Enable intelligent GPU/CPU allocation
- `--batchjobsize`: VRAM per job (0.1-12.0 GB, default 4.0)
- `--batchmode`: Fixed parallel regions (1-4, legacy option)


**Basic adaptive batch processing (auto-detect hardware):**
```python
python synthalingua.py --makecaptions --adaptive_batch --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/captions" --file_output_name "MyCaptionsFile"
```


**Adaptive batch with custom model size (for large models like 11gb):**
```python
python synthalingua.py --makecaptions --adaptive_batch --batchjobsize 11.0 --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/captions" --file_output_name "MyCaptionsFile"
```


**Adaptive batch with small model size (for tiny/base models):**
```python
python synthalingua.py --makecaptions --adaptive_batch --batchjobsize 0.5 --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/captions" --file_output_name "MyCaptionsFile"
```


**Adaptive batch with vocal isolation (ultimate performance):**
```python
python synthalingua.py --makecaptions --adaptive_batch --isolate_vocals --silent_detect --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/captions" --file_output_name "MyCaptionsFile"
```


**Compare all models with adaptive batch processing:**
```python
python synthalingua.py --makecaptions compare --adaptive_batch --batchjobsize 4.0 --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/captions" --file_output_name "MyCaptionsFile"
```


**Adaptive batch for long videos (optimized for 6GB models):**
```python
python synthalingua.py --makecaptions --adaptive_batch --batchjobsize 6.0 --isolate_vocals --silent_detect --file_input "C:/Videos/long_video.mp4" --file_output "C:/Videos/captions" --file_output_name "LongVideoCaptions"
```


**Adaptive batch for short clips (minimal VRAM usage):**
```python
python synthalingua.py --makecaptions --adaptive_batch --batchjobsize 0.8 --file_input "C:/Videos/short_clip.mp4" --file_output "C:/Videos/captions" --file_output_name "ShortClipCaptions"
```


**Legacy parallel processing (fixed batch size):**
```python
python synthalingua.py --makecaptions --batchmode 2 --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/captions" --file_output_name "MyCaptionsFile"
```


**Adaptive batch with custom silence settings (for podcasts):**
```python
python synthalingua.py --makecaptions --adaptive_batch --batchjobsize 4.0 --isolate_vocals --silent_detect --silent_threshold -40.0 --silent_duration 1.5 --file_input "C:/Videos/podcast.mp4" --file_output "C:/Videos/captions" --file_output_name "PodcastCaptions"
```


**Adaptive batch with custom timeout for long jobs:**
```python
python synthalingua.py --makecaptions --adaptive_batch --batchjobsize 8.0 --timeout 1800 --file_input "C:/Videos/long_video.mp4" --file_output "C:/Videos/captions" --file_output_name "LongVideoCaptions"
```


**Bulk processing multiple videos with timeout protection:**
```python
# Process video 1 with 15-minute timeout
python synthalingua.py --makecaptions --adaptive_batch --batchjobsize 4.0 --timeout 900 --file_input "C:/Videos/video1.mp4" --file_output "C:/Videos/captions" --file_output_name "Video1"

# Process video 2 with 10-minute timeout
python synthalingua.py --makecaptions --adaptive_batch --batchjobsize 4.0 --timeout 600 --file_input "C:/Videos/video2.mp4" --file_output "C:/Videos/captions" --file_output_name "Video2"
```

---

## 5. Video Subtitle Processing (Burn/Embed)


**Basic burned subtitles (permanent overlay):**
```python
python synthalingua.py --makecaptions --subtype burn --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/output" --file_output_name "MyVideo"
```


**Embedded subtitles (toggleable track):**
```python
python synthalingua.py --makecaptions --subtype embed --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/output" --file_output_name "MyVideo"
```


**Custom styled burned subtitles:**
```python
# Large yellow text with custom font
python synthalingua.py --makecaptions --subtype burn --substyle "FiraSans-Bold.otf,28,yellow" --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/output" --file_output_name "MyVideo"

# System font with custom size and color  
python synthalingua.py --makecaptions --subtype burn --substyle "22,cyan" --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/output" --file_output_name "MyVideo"

# Custom font and size (default white color)
python synthalingua.py --makecaptions --subtype burn --substyle "FiraSans-UltraLightItalic.otf,20" --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/output" --file_output_name "MyVideo"

# Color only (default font and size)
python synthalingua.py --makecaptions --subtype burn --substyle "red" --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/output" --file_output_name "MyVideo"

# Flexible parameter order
python synthalingua.py --makecaptions --subtype burn --substyle "26,FiraSans-Bold.otf,magenta" --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/output" --file_output_name "MyVideo"
```


**Complete workflow with vocal isolation and custom styling:**
```python
python synthalingua.py --makecaptions --isolate_vocals --silent_detect --subtype burn --substyle "FiraSans-Bold.otf,24,orange" --file_input "C:/Videos/myvideo.mp4" --file_output "C:/Videos/output" --file_output_name "ProfessionalVideo"
```


**Get styling help and see available fonts:**
```python
python synthalingua.py --substyle help
```

**Setting up custom fonts:**
1. Create a `fonts/` folder in your Synthalingua directory
2. Download font files (`.ttf`, `.otf`, `.woff`, `.woff2`)
3. Place font files in the `fonts/` folder
4. Reference the exact filename in `--substyle`

**Popular free fonts to try:**
- Google Fonts: fonts.google.com
- Open Font Library: fontlibrary.org
- Font Squirrel: fontsquirrel.com

---

## 6. Saving Transcripts (Text Output)


**Save transcript to a folder (always use both flags):**
```python
python synthalingua.py --save_transcript --save_folder "C:/transcripts"
```

---

## 7. Advanced & Troubleshooting


**Check for updates:**
```python
python synthalingua.py --checkupdate
```


**Stream with cookies using full path:**
```python
python synthalingua.py --stream https://www.twitch.tv/somestreamerhere --cookies "C:/path/to/my/twitch_cookies.txt"
```


**Stream with cookies from current directory:**
```python
python synthalingua.py --stream https://www.youtube.com/watch?v=abc123 --cookies youtube.txt
```


**Show detected language of the stream:**
```python
python synthalingua.py --stream https://www.twitch.tv/somestreamerhere --stream_original_text
```


---

For more details on each argument, see the other docs in this folder or the [README](../README.md).
