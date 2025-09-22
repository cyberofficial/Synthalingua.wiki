
# Web & Discord Integration

These arguments control integration with Discord and the built-in web server.

For full details on the browser-based web player (live stream viewer), see [Web Player (html_data)](./web_player).

## Arguments
| Flag                    | Description                                                      |
|-------------------------|------------------------------------------------------------------|
| `--portnumber`          | TCP port number for web interface server (8000-65535). When specified, starts a web-based control panel accessible via browser. |
| `--discord_webhook`     | Discord webhook URL for sending live transcription results to a Discord channel. Only works with real-time microphone mode. |
| `--remote_hls_password_id` | Password ID for the webserver.                                 |
| `--remote_hls_password` | Password for the HLS webserver.                                   |

## Details & Examples

### `--portnumber`
Launches a local Flask web server to view real-time subtitles in your browser. The port number must be between 1 and 65535. Example:
```python
python synthalingua.py --portnumber 8080
```
---
**Note:** All arguments and examples in this document are validated against the actual parser arguments in `modules/parser_args.py` and should match the code exactly.

### `--discord_webhook`
Sends results and notifications to a Discord channel. Example:
```python
python synthalingua.py --discord_webhook "https://discord.com/api/webhooks/1234567890/1234567890"
```

### `--remote_hls_password_id` & `--remote_hls_password`
Set password protection for the web server (for remote HLS streaming).

---
[Back to Index](./home)
