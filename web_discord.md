
# Web & Discord Integration

These arguments control integration with Discord and the built-in web server.

For full details on the browser-based web player (live stream viewer), see [Web Player (html_data)](./web_player).

For video translation UI documentation, see [Video Translation UI](./VIDEO_UI).

## Arguments
| Flag                    | Description                                                      |
|-------------------------|------------------------------------------------------------------|
| `--portnumber`          | TCP port for the HTTP web interface server (1-65535). Starts the web UI when provided. |
| `--https`               | TCP port for the HTTPS web interface server (1-65535). Launches a self-signed TLS endpoint alongside HTTP when set. |
| `--serverip`            | IP address to bind the web server to. Defaults to `127.0.0.1` (local only). |
| `--launchui`            | Launch the video translation UI with a web-based interface for real-time video translation and transcription. Automatically starts a web server and opens the interface in your default browser. |
| `--video_input`         | Path to video file to automatically load in the video translation UI. Works with `--launchui`. |
| `--discord_webhook`     | Discord webhook URL for sending live transcription results to a Discord channel. Only works with real-time microphone mode. |
| `--remote_hls_password_id` | Password ID for the webserver.                                 |
| `--remote_hls_password` | Password for the HLS webserver.                                   |

## Details & Examples

### `--portnumber`
Launches a local Flask web server to view real-time subtitles in your browser. The port must be between 1 and 65535 and should be open in your firewall. Example:
```python
python synthalingua.py --portnumber 8080
```

### `--https`
Starts an additional HTTPS server with a temporary self-signed certificate. Specify a distinct port from `--portnumber` to avoid conflicts. Example:
```python
python synthalingua.py --portnumber 8080 --https 8443
```

### `--serverip`
Sets the network interface or IP address that both HTTP and HTTPS servers bind to. Use the default `127.0.0.1` to restrict access to the local machine only, or `0.0.0.0` to accept connections from other devices on your network. Example:
```python
python synthalingua.py --portnumber 8080 --serverip 0.0.0.0
```
If both `--portnumber` and `--https` are provided, they share the same `--serverip` binding.
---
**Note:** All arguments and examples in this document are validated against the actual parser arguments in `modules/parser_args.py` and should match the code exactly.

### `--discord_webhook`
Sends results and notifications to a Discord channel. Example:
```python
python synthalingua.py --discord_webhook "https://discord.com/api/webhooks/1234567890/1234567890"
```

### `--remote_hls_password_id` & `--remote_hls_password`
Authentication parameters for accessing password-protected HLS streams or remote web servers. Use these together to authenticate against private or premium streaming content.

**`--remote_hls_password_id`**: The authentication parameter name. Common values include `id`, `key`, `auth`, or `token` depending on the stream provider's configuration. Check your stream provider's documentation for the correct parameter name.

**`--remote_hls_password`**: The actual authentication password or token value. Keep this secure and don't include it in scripts that may be shared publicly.

**Example:**
```python
# Access private HLS stream with authentication
python synthalingua.py --stream https://example.com/stream.m3u8 --remote_hls_password_id "auth" --remote_hls_password "your_secret_token_here"

# Access premium streaming service
python synthalingua.py --stream https://premium-stream.com/live --remote_hls_password_id "key" --remote_hls_password "premium_access_key"
```

**Security Note:** Never commit passwords or tokens to version control. Consider using environment variables or secure credential storage for production use.

---

## Discord Integration Features

### Discord Message Types

The Discord integration supports **8 message types** with specialized formatting:

| Message Type | Description | Use Case |
|--------------|-------------|----------|
| `info` | General informational messages | System updates, status changes |
| `success` | Success confirmations | Completed operations, successful startups |
| `warning` | Warning notifications | Rate limiting, issues detected |
| `error` | Error messages | Failures, exceptions |
| `transcription` | Transcription results | Live speech-to-text output |
| `translation` | Translation results | Translated text output |
| `startup` | Startup notifications | Service initialization with model info |
| `shutdown` | Shutdown notifications | Service stopped confirmation |

### Discord Message Formatting

**Emojis and Markdown:**
- **Success messages**: ✨ emoji + bold text
- **Warning messages**: Yellow console output + formatted text
- **Error messages**: Red console output + code blocks
- **Transcription**: Code blocks with language indicators
- **Translation**: Bold headers with language tags
- **Startup**: Structured sections (Model, Translation status, Stream source)

**Example Outputs:**

*Success Message:*
```
✨ **Success** | Your message here
```

*Startup Notification:*
```
**Synthalingua Started**
Model: FasterWhisper (large-v3)
Translation: Enabled
Using the stream source: <https://youtube.com/watch?v=xxx>
```

*Transcription Message:*
```
**Original Transcription**
```
Your transcribed text here
```
```

### Message Chunking

**Character Limit**: 1800 characters per message

Long messages are automatically split into chunks:
- Messages over 1800 characters are divided into multiple parts
- Each chunk is sent as a separate Discord message
- No content is lost during chunking
- Automatic splitting maintains readability

### Rate Limiting

The Discord integration includes **rate limit detection**:
- Detects HTTP 429 (Too Many Requests) responses
- Logs warning: `[WARNING] Discord webhook is being rate limited`
- Note: Does NOT auto-retry (to avoid spam)
- Note: Does NOT prevent further requests

### Console Output Colors

Discord messages use colored console output:
- **Green**: `[SUCCESS]` - Successful operations
- **Yellow**: `[WARNING]` - Warnings and rate limits
- **Red**: `[ERROR]` - Errors and failures

### Discord Functions Available

The codebase includes 6 Discord functions:

1. **`send_to_discord_webhook()`** - Main function for sending messages with chunking
2. **`format_discord_message()`** - Formats messages with markdown and emojis
3. **`send_transcription_to_discord()`** - Specialized transcription/translation formatting
4. **`send_startup_notification()`** - Startup with model info and status
5. **`send_shutdown_notification()`** - Shutdown confirmation
6. **`send_error_notification()`** - Error details in code blocks

---

## Web API Endpoints

### REST API Endpoints

**Basic Endpoints:**

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Main index page with dynamic subtitle text |
| `/player.html` | GET | Live stream player page |
| `/video_player.html` | GET | Video translation player |
| `/static/<path>` | GET | Static files (CSS, JS, images) with security |
| `/update-header` | GET | Current subtitle text |
| `/update-translated-header` | GET | Current translated text |
| `/update-transcribed-header` | GET | Current transcribed text |

**Video Translation API** (Base: `/api/video`):

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/video/upload` | POST | Upload video for processing |
| `/api/video/session/<id>/start` | POST | Start processing |
| `/api/video/session/<id>/pause` | POST | Pause processing |
| `/api/video/session/<id>/resume` | POST | Resume processing |
| `/api/video/session/<id>/stop` | POST | Stop processing |
| `/api/video/session/<id>/status` | GET | Get session status |
| `/api/video/session/<id>/captions` | GET | Get captions at position |
| `/api/video/session/<id>/export` | GET | Export SRT/VTT |
| `/api/video/languages` | GET | Get supported languages |

### WebSocket/SocketIO Events

**Client → Server:**
- `join_video_session` - Join a video session
- `leave_video_session` - Leave a video session
- `update_playback` - Update playback position

**Server → Client:**
- `joined` - Join confirmation
- `error` - Error messages
- `caption_update` - Real-time caption updates
- `buffer_update` - Buffer status updates
- `processing_complete` - Processing finished
- `section_updated` - Section redo complete
- `segments_imported` - SRT import complete

---

## Security Features

### IP Blocking System

- **Threshold**: 3 failed requests within 5 minutes
- **Block Duration**: 1 hour
- **Auto-unblock**: Blocks expire after 1 hour
- **Proxy Support**: Extracts real IP from `X-Forwarded-For` and `X-Real-IP` headers

Failed requests include:
- Invalid static file access attempts
- Path traversal attempts
- Suspicious file access patterns

### Path Traversal Protection

- Null byte detection
- Windows drive letter rejection
- Path normalization and validation
- Directory escape prevention
- Cross-drive path protection

### Security Headers

```
Cache-Control: no-cache, no-store, must-revalidate
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

---

## Force Shutdown

The web server includes a PID file-based force shutdown mechanism:

**PID File**: `server.pid`

**How to Force Shutdown:**
1. Delete `server.pid` file manually
2. Use `python kill_server.py`
3. Watchdog thread detects deletion and stops server

For detailed force shutdown documentation, see [`misc/FORCE_SHUTDOWN.md`](../misc/FORCE_SHUTDOWN.md)

---
[Back to Index](./home)
