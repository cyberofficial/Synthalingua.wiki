# Live Transcription & Real-Time Translation

The `--livemode` flag has been deprecated and replaced with more flexible real-time transcription options. Live transcription functionality is now integrated into the streaming and microphone input modes, providing better control and more features than the original `--livemode` implementation.

## Current Live Transcription Options

### 1. Stream Translation (HLS, YouTube, Twitch)
Transcribe and translate live streams in real-time. Supports multiple platforms and stream formats.

**Basic Usage:**
```bash
# Translate a Japanese Twitch stream to English
python synthalingua.py --stream https://www.twitch.tv/somestreamerhere \
  --stream_language Japanese --stream_translate --device cuda

# Translate a YouTube live stream
python synthalingua.py --stream https://www.youtube.com/watch?v=LIVESTREAM_ID \
  --stream_language Spanish --stream_translate
```

**Advanced Features:**
```bash
# With web server for browser-based captions
python synthalingua.py --stream https://www.twitch.tv/somestreamerhere \
  --stream_language Japanese --stream_translate --portnumber 8080 --serverip 0.0.0.0

# With Discord webhook notifications
python synthalingua.py --stream https://www.twitch.tv/somestreamerhere \
  --stream_language Japanese --stream_translate \
  --discord_webhook "https://discord.com/api/webhooks/ID/TOKEN"

# With custom chunk processing for better latency
python synthalingua.py --stream https://www.twitch.tv/somestreamerhere \
  --stream_chunks 4 --paddedaudio 1 --stream_language Japanese --stream_translate

# With cookies for private/age-restricted streams
python synthalingua.py --stream https://www.twitch.tv/somestreamerhere \
  --cookies-from-browser chrome --stream_translate
```

### 2. Microphone Input (Live Speech)
Real-time transcription from microphone input with translation capabilities.

**Basic Usage:**
```bash
# List available microphones first
python synthalingua.py --list_microphones

# Enable microphone by name
python synthalingua.py --microphone_enabled "Microphone (Realtek USB2.0 Device)" \
  --stream_language English --translate

# Enable microphone by device ID
python synthalingua.py --microphone_enabled 4 --translate
```

**Advanced Features:**
```bash
# With audio calibration and custom sensitivity
python synthalingua.py --microphone_enabled "Microphone (USB Audio Device)" \
  --energy_threshold 200 --mic_calibration_time 5 --translate

# With audio chunking for better context
python synthalingua.py --microphone_enabled "Microphone (USB Audio Device)" \
  --mic_chunk_size 3 --paddedaudio 1 --translate

# With Discord webhook integration
python synthalingua.py --microphone_enabled "Microphone (USB Audio Device)" \
  --discord_webhook "https://discord.com/api/webhooks/ID/TOKEN" --translate
```

## Migration from --livemode

If you were previously using `--livemode`, here's how to achieve the same functionality:

### Old --livemode for Streams
**Deprecated:**
```bash
python synthalingua.py --livemode --stream https://twitch.tv/channel
```

**Current Equivalent:**
```bash
python synthalingua.py --stream https://twitch.tv/channel --stream_translate
```

### Old --livemode for Microphone
**Deprecated:**
```bash
python synthalingua.py --livemode --set_microphone "Microphone Name"
```

**Current Equivalent:**
```bash
python synthalingua.py --microphone_enabled "Microphone Name" --translate
```

## Key Improvements Over Original --livemode

1. **Better Stream Support**: Native HLS, YouTube, and Twitch support with automatic reconnection
2. **Flexible Input Methods**: Separate streaming and microphone modes with specialized features
3. **Web Server Integration**: Built-in web UI for viewing live captions in browser
4. **Discord Integration**: Send live transcriptions to Discord channels via webhooks
5. **Advanced Audio Processing**: Configurable chunking, padding, and silence detection
6. **Authentication Support**: Browser cookie extraction for private streams
7. **Better Language Control**: Separate language settings for stream detection and translation

## Related Documentation

- [Streaming & File Input](streaming_file.md) - Complete streaming documentation
- [Input & Microphone](input_microphone.md) - Microphone configuration details
- [Examples](examples.md) - More usage examples
- [Web & Discord Integration](web_discord.md) - Web server and Discord setup

## Command Reference

### Streaming Arguments
| Flag | Description |
|------|-------------|
| `--stream <URL>` | Live stream URL for real-time transcription |
| `--stream_language <lang>` | Force specific source language |
| `--stream_translate` | Enable automatic translation to English |
| `--stream_transcribe [lang]` | Transcribe to specific language |
| `--stream_chunks <n>` | Number of audio segments (default: 5) |
| `--paddedaudio <n>` | Overlap chunks for better context |
| `--auto_hls` | Auto-optimize HLS chunk settings |
| `--selectsource [format]` | Choose audio quality interactively |
| `--cookies <path>` | Use cookies for private streams |
| `--cookies-from-browser` | Extract cookies from browser |

### Microphone Arguments
| Flag | Description |
|------|-------------|
| `--microphone_enabled <name>` | Enable mic by name and start transcription |
| `--list_microphones` | List all available microphones |
| `--set_microphone <name>` | Set default microphone |
| `--energy_threshold <n>` | Audio detection sensitivity (default: 100) |
| `--mic_calibration_time <n>` | Calibration duration in seconds |
| `--record_timeout <n>` | Recording buffer timeout (default: 1) |
| `--phrase_timeout <n>` | Silence before new transcription (default: 1) |
| `--mic_chunk_size <n>` | Chunks to collect before processing |
| `--discord_webhook <URL>` | Send transcriptions to Discord |
