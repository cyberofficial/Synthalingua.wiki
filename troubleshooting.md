# Synthalingua Troubleshooting Guide

This guide provides solutions for common issues you might encounter while using Synthalingua.

## Installation Issues

### Python Version Mismatch
**Issue**: "Python not recognized" or version errors
**Solution**:
- Ensure Python 3.12.x is installed and added to PATH
- Restart your terminal/command prompt after Python installation
- Check version: `python --version` or `python3 --version`

### CUDA/GPU Issues
**Issue**: CUDA not available or GPU features not working
**Solution**:
- **Windows**: Install [CUDA 12.9](https://developer.nvidia.com/cuda-downloads) for Windows
- **Linux**: Use `setup.sh` to select GPU/HIP support
- Verify installation: Run `nvidia-smi` to check GPU detection
- **CPU fallback**: Use `--device cpu` if GPU issues persist

### FFMPEG Installation
**Issue**: "ffmpeg not found" errors
**Solution**:
- **Windows**: Download from [FFmpeg official site](https://ffmpeg.org/download.html)
- **Linux**: Install via package manager: `sudo apt install ffmpeg` or `sudo yum install ffmpeg`
- **macOS**: Use Homebrew: `brew install ffmpeg`
- Add FFmpeg to system PATH

## Audio Input Issues

### No Available Microphones
**Issue**: Microphone not detected or no audio input
**Solution**:
- Run `--list_microphones` to see available devices
- Check system audio settings
- Ensure microphone permissions are granted
- Try different microphone device index

### Audio Quality Problems
**Issue**: Poor transcription accuracy
**Solution**:
- Increase energy threshold: `--energy_threshold 300`
- Extend calibration time: `--mic_calibration_time 15`
- Use higher quality model: `--ram 11gb-v3`
- Check for background noise interference

## Performance Issues

### Out of Memory Errors
**Issue**: System runs out of RAM/VRAM
**Solution**:
- Reduce model size: Use `--ram 3gb`, `--ram 6gb`, etc.
- Use CPU mode: `--device cpu`
- Close other applications
- Check with `--ramforce` (advanced users only)

### Slow Processing
**Issue**: Transcription taking too long
**Solution**:
- Use GPU acceleration with CUDA
- Enable FP16 mode: `--fp16`
- Use adaptive batch processing: `--adaptive_batch`
- Optimize for silent periods: `--silent_detect`

## Common Errors

### "No module named" errors
**Issue**: Missing Python packages
**Solution**:
- Ensure virtual environment is activated
- Re-run setup script: `setup.bat` or `setup.bash`
- Install missing packages manually: `pip install [package]`

### Network Issues
**Issue**: Stream failures or offline problems
**Solution**:
- Check internet connection
- Use `--cookies` for authentication if needed
- Try different stream quality: `--selectsource bestaudio`
- Restart with stable connection

### Permission Errors
**Issue**: Access denied when creating files
**Solution**:
- Run terminal as administrator (Windows)
- Check write permissions in output directory
- Specify custom output folder: `--save_folder ./my_output`

## Stream-Specific Issues

### YouTube Live Not Working
**Issue**: Cannot access YouTube live streams
**Solution**:
- Use `--cookies-from-browser chrome` or similar
- Update yt-dlp: `pip install -U yt-dlp`
- Try specific format: `--selectsource 91`

### Twitch Stream Issues
**Issue**: Twitch audio not processing correctly
**Solution**:
- Increase chunk size: `--stream_chunks 10`
- Use specific quality: `--selectsource audio_only`
- Check for stream quality restrictions

## Web & Discord Issues

### Web Server Not Starting
**Issue**: Web server fails to start
**Solution**:
- Check if port is available: `--portnumber 8080`
- Ensure port is not blocked by firewall
- Try a different port number
- Check if another instance is running (delete `server.pid` if needed)

### Web Player Unreachable
**Issue**: Cannot access web player from another device
**Solution**:
- Set `--serverip 0.0.0.0` to listen on all interfaces
- Ensure port is allowed through firewall
- Check router port forwarding if accessing externally
- Verify both devices are on the same network

### Discord Messages Not Sending
**Issue**: Discord webhooks not working
**Solution**:
- Verify webhook URL is correct
- Check Discord webhook permissions
- Ensure webhook hasn't been deleted or expired
- Test with a simple message first
- Check rate limiting (Discord allows limited webhook calls)

## Blocklist & Filtering Issues

### Blocklist Not Working
**Issue**: Phrases not being filtered
**Solution**:
- Ensure file name is `blacklist.txt` (not ignorelist)
- Format: one phrase per line
- Check file is in the correct directory
- Use exact phrases (case-insensitive)
- Try with `--debug` to see filtering in action

### Auto Blocklist Not Adding
**Issue**: Automatic blocking not working
**Solution**:
- Requires `--auto_blocklist` flag (disabled by default)
- System adds phrases after 3 occurrences in 10 messages
- Check that blacklist.txt file exists
- Verify file is writable

## General Solutions

### Debug Mode
Run with `--debug` flag for detailed logging information
```bash
python synthalingua.py --debug --ram 6gb --makecaptions --file_input example.mp4
```

### Bug Report
Generate comprehensive system report:
```bash
python synthalingua.py --bugreport
```

This creates `bugreport_info_[timestamp].txt` with:
- System information (OS, CPU, RAM, GPU)
- Python environment details
- Installed packages
- Synthalingua configuration
- CUDA/device availability

### Version Check
Check for updates:
```bash
python synthalingua.py --checkupdate
```

### List Microphones
Check available audio devices:
```bash
python synthalingua.py --list_microphones
```

## Getting Help

If problems persist:
1. **Create a bug report**: Run `--bugreport` and share the output
2. **Check GitHub Issues**: [GitHub Issues](https://github.com/cyberofficial/Synthalingua/issues)
3. **Search existing issues**: Your problem may already be solved
4. **Share system information**: Include bug report output when asking for help

## Environment Examples

### Minimal Setup (CPU)
```bash
python synthalingua.py --ram 1gb --device cpu --makecaptions --file_input test.mp4
```

### Optimal Setup (GPU)
```bash
python synthalingua.py --ram 11gb-v3 --device cuda --adaptive_batch --isolate_vocals --silent_detect --makecaptions --file_input test.mp4
```

### Stream with Translation
```bash
python synthalingua.py --stream "https://youtube.com/watch?v=xxx" --language ja --translate --ram 6gb
```

### Web Interface with Microphone
```bash
python synthalingua.py --ram 3gb --microphone_enabled --portnumber 8080 --serverip 0.0.0.0
```

---
[Back to Index](./home)
