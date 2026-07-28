# Input & Microphone

These arguments control microphone input, audio detection, calibration, and remote microphone streaming features.

## Arguments

### Microphone Input
| Flag                    | Description                                                      |
|-------------------------|------------------------------------------------------------------|
| `--microphone_enabled`  | Enable microphone input by device name and start real-time transcription. |
| `--list_microphones`    | List all available audio input devices with detailed information and exit. |
| `--set_microphone`      | Set the default microphone by exact device name or Device ID. |
| `--detect_sound`        | Monitor all available audio input devices for sound detection with dB levels. |

### Audio Detection & Calibration
| Flag                    | Description                                                      |
|-------------------------|------------------------------------------------------------------|
| `--energy_threshold`    | Set the energy threshold for audio detection (default: 100). Higher values = less sensitive to background noise. |
| `--mic_calibration_time`| Duration (seconds) for microphone calibration. Set to 0 to skip user prompt (defaults to 5 seconds). |
| `--record_timeout`      | Recording buffer timeout in seconds (default: 1). Lower = more real-time, higher = more complete phrases. |
| `--phrase_timeout`      | Silence duration in seconds before starting a new transcription (default: 1). |
| `--mic_chunk_size`      | Number of audio chunks to collect before processing (default: 1). |
| `--paddedaudio`         | Number of chunks to overlap from previous batch for better context (default: 0). |

### Remote Microphone Streaming
| Flag                    | Description                                                      |
|-------------------------|------------------------------------------------------------------|
| `--device`              | Audio device index to use for remote microphone (see --list-devices). |
| `--port`                | Server port for HLS stream (default: 8888). |
| `--serverip`            | IP address for the HLS server to bind to (default: 127.0.0.1). Use 0.0.0.0 for all interfaces. |
| `--chunk-size`          | Audio buffer size in samples for remote microphone (default: 4096). |
| `--sample-rate`         | Audio sample rate in Hz for remote microphone (default: 48000). |
| `--no-level-monitor`    | Disable real-time audio level monitoring in remote microphone console. |
| `--list-devices`        | List available audio input devices for remote microphone and exit. |

### Integration & Output
| Flag                    | Description                                                      |
|-------------------------|------------------------------------------------------------------|
| `--discord_webhook`     | Discord webhook URL for sending live transcription results to a Discord channel. |

## Details & Examples

### Microphone Input

#### `--microphone_enabled`
Enable microphone input for real-time transcription by device name. Similar to `--set_microphone` but automatically begins listening:
```python
python synthalingua.py --microphone_enabled "Microphone (Realtek USB2.0 Audi)"
```

#### `--list_microphones`
Lists all available microphones with detailed information including Device ID, name, channels, and sample rate. The Device ID is a numeric identifier used to select a microphone:
```python
python synthalingua.py --list_microphones
```
**Output includes:**
- Device ID (numeric index for selection)
- Device Name (full device name)
- Channels (Mono/Stereo)
- Sample Rate (audio quality)
- Usage instructions

**Tip:** Using the Device ID number is recommended for reliability, but you can also use the exact device name (case-sensitive).

#### `--set_microphone`
Set the microphone by Device ID (recommended) or exact device name. Examples:
```python
# Using Device ID (recommended)
python synthalingua.py --set_microphone 0

# Using exact device name (case-sensitive)
python synthalingua.py --set_microphone "Microphone (Realtek USB2.0 Audi)"
```

#### `--detect_sound`
Monitor all available audio input devices simultaneously for sound detection. Shows which devices are detecting sound with their dB levels in real-time:
```python
python synthalingua.py --detect_sound
```
**Features:**
- Displays all available devices first (like `--list_microphones`)
- Monitors all devices simultaneously
- Shows Device ID and dB level when sound is detected
- Tracks hit count for each active device
- Displays summary of active devices sorted by activity level
- Runs continuously until interrupted with Ctrl+C

**Use case:** Perfect for identifying which microphone is currently receiving audio when you have multiple devices.

### Audio Detection & Calibration

#### `--energy_threshold`
Energy level for microphone to detect audio (default: 100). Adjusts how sensitive the microphone is to sound:
- **Higher values** (200-500): Less sensitive to background noise, only detects louder sounds
- **Lower values** (50-100): More sensitive, detects quieter sounds but may pick up background noise
```python
python synthalingua.py --microphone_enabled --energy_threshold 200
```

#### `--mic_calibration_time`
How long to calibrate the mic for background noise. The system measures ambient noise and adjusts the energy threshold automatically:
```python
# 5 second calibration with user prompt
python synthalingua.py --mic_calibration_time 5

# Skip user prompt, use default 5 seconds
python synthalingua.py --mic_calibration_time 0
```
**Features:**
- Prompts user to prepare for calibration (ensure silence)
- Measures ambient noise levels
- Automatically adjusts energy threshold
- Allows recalibration until satisfied with settings
- Option to recalibrate by typing 'r' or accept by pressing Enter

#### `--record_timeout` & `--phrase_timeout`
Control recording behavior and phrase detection:

**`--record_timeout`** (default: 1): Recording buffer timeout in seconds
- Lower values (1-2): More real-time processing, may cut off words
- Higher values (3-5): More complete phrases but introduces processing delay
- Recommended: 2-3 seconds for balanced performance

**`--phrase_timeout`** (default: 1): Silence duration before starting new transcription
- Lower values (1-2s): Process shorter phrases quickly
- Higher values (5-10s): Wait for longer complete sentences
- Recommended: 2-5 seconds depending on speech patterns

**Special note:** If `--discord_webhook` is enabled and `--phrase_timeout` > 1, it will be automatically set to 1 second to avoid multiple webhook messages.

```python
python synthalingua.py --microphone_enabled --record_timeout 2 --phrase_timeout 3
```

#### `--mic_chunk_size` & `--paddedaudio`
Advanced batch processing for better transcription context:

**`--mic_chunk_size`** (default: 1): Number of audio chunks to collect before processing
- Set to 1 for immediate processing
- Set to 2-4 for batch processing with more context
- Higher values provide more context but increase processing delay

**`--paddedaudio`** (default: 0): Number of chunks from previous batch to include as context
- Helps maintain conversation flow
- Reduces word-boundary errors
- Works with both microphone and streaming modes

**Example 1 - Microphone batch processing:**
```python
python synthalingua.py --microphone_enabled --mic_chunk_size 3 --paddedaudio 1
```
This processes 3 chunks at a time, with 1 chunk overlapping from the previous batch (3 total: 1 old + 2 new).

**Example 2 - Streaming with padding:**
```python
python synthalingua.py --stream https://twitch.tv/channel --stream_chunks 5 --paddedaudio 2
```
Works with `--stream_chunks` for streaming mode.

### Remote Microphone Streaming

The remote microphone feature allows you to stream audio from one device to Synthalingua running on another device via HLS streaming. This is useful for:
- Streaming from a mobile device to a PC with better GPU
- Remote transcription scenarios
- Multi-device setups

#### Basic Remote Microphone Usage

**1. Start the remote microphone server:**
```python
# List available devices first
python remote_microphone.py --list-devices

# Start streaming with device 0
python remote_microphone.py --device 0

# Use custom port and IP
python remote_microphone.py --device 0 --port 9000 --serverip 0.0.0.0
```

**2. Use the HLS stream URL in Synthalingua:**
```python
python synthalingua.py --stream "http://192.168.1.100:9000/index.m3u8?key=YOUR_STREAM_KEY"
```

#### Remote Microphone Arguments

**`--device`**: Audio device index to use
- Use `--list-devices` first to see available devices
- Example: `--device 2`

**`--port`**: Server port for HLS stream (default: 8888)
- Example: `--port 9000`

**`--serverip`**: IP address binding (default: 127.0.0.1)
- `127.0.0.1`: Localhost only (default, most secure)
- `0.0.0.0`: Listen on all interfaces (for network access)
- Specific IP: Bind to a specific network interface
- Example: `--serverip 0.0.0.0` (allows network access)

**`--chunk-size`**: Audio buffer size in samples (default: 4096)
- Larger values = better quality but more latency
- Example: `--chunk-size 2048`

**`--sample-rate`**: Audio sample rate in Hz (default: 48000)
- Professional audio standard: 48000 Hz (default)
- CD quality: 44100 Hz
- Example: `--sample-rate 44100`

**`--no-level-monitor`**: Disable real-time audio level monitoring
- Removes visual level meter from console
- Example: `--no-level-monitor`

**`--list-devices`**: List available audio input devices and exit
- Shows device ID, name, channels, sample rate, and host API
- Example: `--list-devices`

#### Remote Microphone Features

**Audio Level Monitoring:**
- Real-time visual level meter with bars (████████░░░░░░░░░░)
- Shows current audio level numerically
- Displays silence duration and segment count
- Status indicators: "🔇 SILENT" or "ACTIVE"
- Updates every 0.5 seconds

**Stream Management:**
- Automatic HLS segment creation (3-second segments)
- Keeps last 5 segments (15 seconds of audio)
- Automatic cleanup of old segments
- FFmpeg integration for audio encoding

**Configuration Persistence:**
- Saves device selection and port to `remote_mic_config.json`
- Prompts to reuse saved settings on next run
- Easy device testing before streaming

**Security:**
- Stream key authentication (16-character URL-safe token)
- Required for accessing HLS stream
- Prevents unauthorized access

**Example Workflow:**
```python
# Terminal 1: Start remote microphone
python remote_microphone.py --device 0 --port 9000 --serverip 0.0.0.0

# Output shows:
# - Stream Key: abc123xyz456...
# - HLS Stream URL: http://localhost:9000/index.m3u8?key=abc123xyz456...

# Terminal 2: Use the stream in Synthalingua
python synthalingua.py --stream "http://192.168.1.100:9000/index.m3u8?key=abc123xyz456..."
```

### Integration & Output

#### `--discord_webhook`
Send live transcription results to a Discord channel via webhook. Useful for live streaming integration, remote monitoring, or collaborative transcription:
```python
python synthalingua.py --microphone_enabled --discord_webhook "https://discord.com/api/webhooks/123456789/abcdefg"
```

**Features:**
- Real-time transcription updates to Discord
- Works only with microphone mode
- Automatically limits phrase timeout to 1 second to avoid spam
- Test webhook URL in Discord before using

**Setup:**
1. Create a Discord webhook in your server settings
2. Copy the webhook URL
3. Use with `--microphone_enabled` for live transcription

### Server IP Binding (Main Application)

#### `--serverip`
Control which network interface the web server binds to when using `--portnumber`:
```python
python synthalingua.py --portnumber 8000 --serverip 0.0.0.0
```

**Options:**
- `127.0.0.1` (default): Localhost only - accessible only from this machine
- `0.0.0.0`: All interfaces - accessible from any device on the network
- Specific IP (e.g., `192.168.1.100`): Bind to a specific network interface

**Use cases:**
- Local development: `--serverip 127.0.0.1` (default)
- Network access: `--serverip 0.0.0.0` (access from other devices)
- Multi-homed systems: `--serverip 192.168.1.100` (specific interface)

## Best Practices

### Microphone Selection
1. Use `--list_microphones` to see available devices
2. Note the Device ID number (not the name)
3. Use `--set_microphone <ID>` with the Device ID
4. Lower Device IDs typically have faster response times

### Calibration
1. Run in a quiet environment initially
2. Use `--mic_calibration_time 5` for proper setup
3. Test with `--detect_sound` to verify microphone is working
4. Recalibrate if environment changes

### Audio Quality
1. Default settings use 48000 Hz sample rate (professional quality)
2. Use `--energy_threshold` to adjust sensitivity
3. Enable `--paddedaudio` for better conversation flow
4. Use appropriate `--phrase_timeout` for your speech patterns

### Remote Streaming
1. Use `--list-devices` first to identify the correct device
2. Test device before streaming
3. Use `--serverip 0.0.0.0` only if network access is needed
4. Keep the stream key secure
5. Ensure FFmpeg is installed and accessible

### Performance Tuning
1. For real-time: `--mic_chunk_size 1`, `--record_timeout 1`
2. For accuracy: `--mic_chunk_size 3`, `--paddedaudio 1`, `--record_timeout 2`
3. For streaming: `--stream_chunks 5` (Twitch), `--stream_chunks 1-2` (YouTube)

---
[Back to Index](./home)
