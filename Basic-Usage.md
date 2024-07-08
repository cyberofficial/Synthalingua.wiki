## Basic Usage

Once you have Synthalingua installed and set up, you can start transcribing and translating audio using various command-line arguments. This guide covers the fundamental usage scenarios.

### Microphone Transcription and Translation

To transcribe and translate audio from your microphone, use the following command structure:

```bash
python transcribe_audio.py --microphone_enabled true [options]
```

**Options:**

* `--ram [RAM_SIZE]`: Specify the amount of RAM to allocate for the Whisper model (e.g., `--ram 4gb`). Choices are "1gb", "2gb", "4gb", "6gb", "12gb".
* `--language [LANGUAGE_CODE]`: Set the language of the audio you'll be speaking (e.g., `--language ja` for Japanese).
* `--translate`: Enable translation to English.
* `--transcribe`: Enable transcription to a target language (requires `--target_language`).
* `--target_language [LANGUAGE_CODE]`: Specify the target language for transcription (e.g., `--target_language es` for Spanish).
* `--energy_threshold [VALUE]`: Adjust the microphone's sensitivity to audio (default is 100). Higher values make it harder to trigger audio detection.
* `--discord_webhook "[WEBHOOK_URL]"`: Send transcriptions and translations to a Discord webhook.

**Example:**

```bash
python transcribe_audio.py --microphone_enabled true --ram 4gb --language ja --translate --energy_threshold 300
```
This command will transcribe Japanese audio from your microphone, translate it to English, and use the 4GB RAM model. The microphone's energy threshold is set to 300.

### Stream Transcription and Translation

To transcribe and translate audio from a live stream (e.g., Twitch, YouTube), use the following command structure:

```bash
python transcribe_audio.py --stream [STREAM_URL] [options]
```

**Options:**

* `--ram [RAM_SIZE]`: Specify the amount of RAM to allocate for the Whisper model.
* `--stream_language [LANGUAGE_CODE]`: Set the language of the stream (e.g., `--stream_language ja` for Japanese).
* `--stream_translate`: Enable translation to English.
* `--stream_transcribe`: Enable transcription to a target language (requires `--stream_target_language`).
* `--stream_target_language [LANGUAGE_CODE]`: Specify the target language for transcription.
* `--stream_chunks [NUMBER]`: Control how many chunks the stream is split into (default is 5). Higher numbers increase accuracy but also delay.
* `--cookies [COOKIES_FILE]`: Specify the name of a cookies file (without the `.txt` extension) located in the `cookies` folder if the stream requires authentication.

**Example:**

```bash
python transcribe_audio.py --stream https://www.twitch.tv/example_stream --ram 6gb --stream_language en --stream_translate --stream_chunks 8
```
This command will transcribe and translate an English Twitch stream, using the 6GB RAM model and splitting the stream into 8 chunks.

### File Transcription and Translation

To transcribe and translate audio from a file, use the following command structure:

```bash
python transcribe_audio.py --file_input "[FILE_PATH]" [options]
```

**Options:**

* `--ram [RAM_SIZE]`: Specify the amount of RAM to allocate for the Whisper model.
* `--language [LANGUAGE_CODE]`: Set the language of the audio file.
* `--translate`: Enable translation to English.
* `--transcribe`: Enable transcription to a target language (requires `--target_language`).
* `--target_language [LANGUAGE_CODE]`: Specify the target language for transcription.

**Example:**

```bash
python transcribe_audio.py --file_input "C:\MyAudio\audio.mp3" --ram 4gb --language de --translate 
```
This command will transcribe and translate a German audio file using the 4GB RAM model.

### Additional Notes

* **Choosing a RAM Size:** Select a RAM size that is appropriate for your system's resources. Using a larger model will generally provide better accuracy but may require more time for processing.
* **Language Codes:** Use ISO 639-1 language codes (e.g., `en` for English, `ja` for Japanese, `es` for Spanish).
* **Experiment with Settings:** Adjust the energy threshold, stream chunks, and other settings to optimize performance for your specific use case.
* **Refer to the README:** For a complete list of command-line arguments and more detailed explanations, refer to the [README.md](https://github.com/cyberofficial/Synthalingua/blob/master/README.md) file. 
