# Streaming & File Input

These arguments control streaming (HLS, YouTube, Twitch) and file input.

## Arguments
| Flag                    | Description                                                      |
|-------------------------|------------------------------------------------------------------|
| `--stream`              | Stream audio from an HLS source (e.g., Twitch, YouTube). Supports YouTube Live, Twitch, and direct media streams. |
| `--stream_language`     | Force specific source language for stream transcription (e.g., Japanese, English). Improves accuracy when stream language is known. |
| `--stream_translate`    | Enable automatic translation of stream transcriptions to English. Shows both original and translated text. |
| `--stream_transcribe [language]` | Enable transcription for the stream with optional target language (e.g., --stream_transcribe English). Use without value for default transcription. |
| `--stream_original_text`| Show detected original text from the stream with language detection confidence. Useful for multilingual streams. |
| `--stream_chunks`       | Number of audio segments to divide stream processing into (default: 5). Larger values (7-10) for stable internet, smaller (1-3) for unstable connections. |
| `--paddedaudio`         | Number of chunks to overlap from previous batch for better transcription context. Works with both streaming and microphone input to reduce word-boundary errors. |
| `--auto_hls`            | Automatically analyze HLS stream characteristics and optimize chunk processing settings. Samples segment duration from the stream and suggests an optimal `--stream_chunks` value based on detected segment lengths. |
| `--selectsource [format]`| Choose specific audio quality/format from available stream options. Use without value for interactive selection menu with preview, or specify format directly (e.g., bestaudio, 140, worst). |
| `--cookies`             | Path to cookies file for accessing private or age-restricted streams. Supports absolute paths, current directory files, or shorthand for cookies/ folder. |
| `--cookies-from-browser`| Automatically extract cookies from installed browser (chrome, firefox, edge, etc.) for stream/video access. Eliminates manual cookie file export. |
| `--remote_hls_password_id` | Authentication parameter name for password-protected HLS streams (e.g., 'id', 'key', 'auth', 'token'). Used with --remote_hls_password. |
| `--remote_hls_password` | Authentication password/token for accessing password-protected HLS streams or remote web servers. Keep secure and don't share in scripts. |
| `--makecaptions`        | Enable captions mode to generate subtitle files (SRT format) from audio/video files. Requires `--file_input`. Optionally use `--file_output` and `--file_output_name` to control where the SRT is saved. Use `--makecaptions compare` to test all available model sizes. |
| `--file_input`          | Path to input file for captioning or transcription. Supports MP3, WAV, MP4, AVI, MKV, FLAC, OGG, M4A, etc. |
| `--file_output`         | Folder to save generated captions (SRT) to. Used with `--makecaptions`. Creates directory if it doesn't exist. |
| `--file_output_name`    | Output file name for captions (without extension, e.g. `MyCaptionsFile`). The program will add `.srt` automatically. |

## Details & Examples

### Streaming Example (Basic)
```bash
python synthalingua.py --ram 11gb-v3 --stream_translate --stream_language Japanese --stream https://www.twitch.tv/somestreamerhere
```

### Streaming with Interactive Stream Selection
```bash
python synthalingua.py --ram 6gb --stream https://www.youtube.com/watch?v=abc123 --selectsource
```
This will display available audio streams and let you preview and select the correct one interactively.

### Streaming with Direct Format Selection
```bash
python synthalingua.py --ram 6gb --stream https://www.youtube.com/watch?v=abc123 --selectsource 94
```
YouTube live streams typically work best with format 94 (highest quality with audio).

### Streaming with Auto HLS Optimization
```bash
python synthalingua.py --ram 6gb --auto_hls --stream https://example.com/stream.m3u8
```
Automatically samples the stream to determine optimal chunk size before starting transcription.

### Streaming with Password-Protected Streams
```bash
python synthalingua.py --ram 6gb --stream https://secure.example.com/stream.m3u8 --remote_hls_password_id "token" --remote_hls_password "your_auth_token_here"
```
Use for streams that require authentication via URL parameters.

### Streaming with Browser Cookies
```bash
python synthalingua.py --ram 6gb --cookies-from-browser chrome --stream https://www.twitch.tv/private_stream
```
Automatically extracts cookies from Chrome browser for accessing private streams.

### Captions Example
```bash
python synthalingua.py --ram 11gb-v3 --makecaptions --file_input="C:/path/video.mp4" --file_output="C:/output" --file_output_name="MyCaptionsFile"
```

## Feature Details

### `--auto_hls`
Automatically analyzes HLS stream characteristics to optimize performance:
- Samples segment duration from the stream
- Displays current chunk size and estimated audio coverage
- Offers interactive option to adjust chunk size before starting
- Accounts for padded audio when calculating total duration
- Helps prevent buffering issues and improves processing efficiency

**Example output:**
```
╔════════════════════════════════════════════════════════════════════════════════╗
║                    Auto HLS Adjustment                                         ║
╚════════════════════════════════════════════════════════════════════════════════╝
[INFO] Sampling the stream to determine segment duration...
[SUCCESS] Detected segment duration: 2.00 seconds
[INFO] Current chunk size (segments per batch): 5
[INFO] Each batch will cover ~10.00 seconds of audio
```

### `--selectsource`
Interactive stream selection with preview capabilities:
- **Without value**: Shows interactive menu with all available audio streams
  - Displays format IDs, quality information, and stream details
  - Allows preview playback before selecting
  - Prevents selecting DVR sources instead of live streams
- **With format**: Directly specifies the format (e.g., `bestaudio`, `140`, `94`, `worst`)

**Format suggestions:**
- `bestaudio` - Best available audio quality
- `worst` - Lowest bandwidth option
- `94` - YouTube live stream format with best quality audio
- `140` - YouTube medium quality audio (m4a)
- `139` - YouTube low quality audio (m4a)
- `251` - YouTube high quality audio (webm)

**Platform-specific notes:**
- **YouTube**: Format 94 typically works best for live streams
- **Twitch**: `bestaudio` or formats 5-10 for stable connections
- **Direct HLS**: Format 3-5 recommended

### `--stream_chunks`
Controls segment batching for streaming:
- **Small values (1-3)**: Better for unstable internet, lower memory usage
- **Medium values (5-7)**: Balanced performance for most connections
- **Large values (7-10)**: Best for stable internet, higher memory usage
- Works with `--auto_hls` for automatic optimization
- Combines with `--paddedaudio` for context overlap between batches

### `--paddedaudio`
Overlaps chunks from previous batch for better transcription context:
- Helps maintain conversation flow
- Reduces word-boundary errors at chunk transitions
- For streaming: works with `--stream_chunks`
- For microphone: works with `--mic_chunk_size`
- Set to 0 to disable (default)
- Recommended: 1-2 chunks for better accuracy

### Password Authentication (`--remote_hls_password` / `--remote_hls_password_id`)
Access password-protected HLS streams with custom authentication:
- `--remote_hls_password_id`: Parameter name used by the server (e.g., `id`, `key`, `auth`, `token`)
- `--remote_hls_password`: The actual password or authentication token
- Authentication is sent as URL parameters during segment downloads
- Invalid credentials will pause execution and require Ctrl+C to exit
- Keep credentials secure - don't include in shared scripts

**Example usage scenarios:**
```bash
# Token-based authentication
--remote_hls_password_id "token" --remote_hls_password "abc123xyz"

# User/key authentication
--remote_hls_password_id "user" --remote_hls_password "myusername"

# Custom parameter names
--remote_hls_password_id "auth_key" --remote_hls_password "secret_key_123"
```

### `--cookies-from-browser`
Automatic cookie extraction without manual file export:
- **Supported browsers**: brave, chrome, chromium, edge, firefox, opera, safari, vivaldi, whale
- **Requirements**: Browser must be closed during extraction
- **Use case**: Access age-restricted, private, or subscription-based streams
- **Cannot be used with** `--cookies` flag (mutually exclusive)

**Benefits:**
- No manual cookie file export needed
- Automatically handles authentication
- Works with browser sessions and logins
- More convenient than `--cookies` for regular use

### `--cookies`
Manual cookie file specification for private streams:
- **Formats supported**:
  - Absolute path: `C:\path\to\cookies.txt`
  - Current directory: `cookies.txt`
  - Shorthand: `youtube` → `cookies/youtube.txt`
- **File format**: NetScape cookie format
- **Creation**: Use browser extensions to export cookies
- **Cannot be used with** `--cookies-from-browser` flag

### `--stream_original_text`
Display detected source language alongside transcriptions:
- Shows language detection confidence level
- Useful for multilingual streams
- Helps verify transcription language selection
- Displays original text before translation

### Rate Limiting & Error Handling
The streaming module includes automatic rate limiting:
- Detects HTTP 429 (Too Many Requests) errors
- Automatically increases delay between requests
- Resets delay on successful requests
- Provides clear error messages for retry attempts
- Handles network errors gracefully with exponential backoff

---
[Back to Index](./home)
