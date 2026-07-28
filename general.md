# General Usage

These arguments control the overall operation and behavior of Synthalingua.

## Arguments

| Flag                | Description                                                                                 |
|---------------------|---------------------------------------------------------------------------------------------|
| `--version`         | Show the current Synthalingua version and exit.                                             |
| `--about`           | Display information about the app, current configuration, and contributors, then exit.      |
| `--checkupdate`     | Compare the local version with the latest GitHub release and exit.                          |
| `--bugreport`       | Generate a comprehensive bug report file with system information, Python environment, installed packages, and configuration. Creates 'bugreport_info_[timestamp].txt'. |
| `--updatebranch`    | Choose which branch to check for updates (default: `master`).                               |
| `--no_log`          | Show only the final transcription result, hiding intermediate processing messages.          |
| `--debug`           | Enable detailed debugging output for troubleshooting.                                       |

## Default Output Behavior

When you run Synthalingua without any output-specific flags, transcription goes to **stdout (the console)** by default:

| Mode | Default Output |
|------|---------------|
| **Stream (HLS/Mic)** | Transcriptions print to the terminal as a running log. Use `--no_log` to show only the last line. |
| **File (`--makecaptions`)** | Writes SRT file to `--file_output` folder. Console is silent unless `--print_srt_to_console` is set. |
| **Web UI (`--launchui`)** | Console output is suppressed; serves results over HTTP. Requires `--portnumber`. |

To route output elsewhere:
| Destination | Flag(s) |
|-------------|--------|
| **Web browser** | `--portnumber` (HTTP) or `--https` (HTTPS) |
| **Discord channel** | `--discord_webhook <url>` |
| **Text file** | `--save_transcript --save_folder <path>` |
| **SRT to console** | `--print_srt_to_console` (captions mode only) |

Because output defaults to stdout, you can **pipe** Synthalingua's transcription into other programs. Use `--no_log` for cleaner pipe output.

## Details & Examples

### `--about`
Shows information about Synthalingua, including version, capabilities, model information, device compatibility, credits, and current configuration, then exits. Example:
```python
python synthalingua.py --about
```

### `--checkupdate`
Checks for available updates by comparing the local version with the latest GitHub release. Shows current version, remote version, and whether an update is available, then exits. Example:
```python
python synthalingua.py --checkupdate
```

### `--bugreport`
Generates a comprehensive bug report file containing system information, Python environment details, installed packages, and Synthalingua configuration. This is useful for troubleshooting issues and providing detailed information when reporting bugs on GitHub.

The report includes:
- System information (OS, CPU, RAM, GPU)
- Python version and environment
- Installed packages and their versions
- Synthalingua version and configuration
- CUDA/device availability

Creates a file named `bugreport_info_[timestamp].txt` in the current directory.

Example:
```python
python synthalingua.py --bugreport
```

### `--version`
Displays the current Synthalingua version and exits immediately. Example:
```python
python synthalingua.py --version
```

### `--updatebranch`
Controls which branch is checked for updates (default: `master`). Choices:
- `master` — Stable releases
- `dev-testing` — Newest features (may be unstable)
- `bleeding-under-work` — Unstable development
- `disable` — Disable update checking

Example:
```python
python synthalingua.py --updatebranch dev-testing
```

### `--no_log`
Minimizes console output to show only the final transcription result, hiding intermediate processing messages, status updates, and verbose logging. Useful for clean output when piping results to other programs or when you only need the final text. Does not affect file output or error messages.

### `--debug`
Enable detailed debugging output for troubleshooting. Shows internal processing steps, model loading details, audio chunk information, timing data, and error traces. Use when experiencing issues with transcription accuracy, performance problems, or unexpected behavior. Significantly increases console output volume.

---

### Flags Documented Elsewhere

The following flags are listed in other wiki pages under their functional category:

| Flag | See Page |
|------|----------|
| `--keep_temp` | [Output, Captions, and Filtering](./output_filtering) |
| `--retry` | [Output, Captions, and Filtering](./output_filtering) |
| `--timeout` | [Output, Captions, and Filtering](./output_filtering) |
| `--condition_on_previous_text` | [Model & Device Options](./model_device) |
| `--serverip` | [Web & Discord Integration](./web_discord) |

---
[Back to Index](./home)
