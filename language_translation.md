# Language & Translation

These arguments control language selection, translation features, and content filtering.

## Arguments

| Flag                    | Description                                                      |
|-------------------------|------------------------------------------------------------------|
| `--language`            | Source language of the audio content for improved transcription accuracy. Use language codes like 'en', 'es', 'fr', 'de', 'ja', etc. When specified, Whisper skips language detection and uses this language directly, improving speed and accuracy for known content. |
| `--target_language`     | Target language for translation or transcription output. Specify the language code you want the transcribed text converted into. Works with both --translate and --transcribe modes. Quality varies by language pair. |
| `--translate`           | Automatically translate transcribed text to English using built-in translation capabilities. Works with both live microphone input and file processing. Translation occurs after transcription, so you'll see both original and translated text. Quality depends on source language - works best with major world languages. |
| `--transcribe`          | Force transcription mode instead of real-time processing. Useful for ensuring complete processing of audio files rather than streaming analysis. Automatically enabled for file inputs, but can be explicitly set for microphone input to use batch processing instead of continuous streaming. |
| `--condition_on_previous_text` | Use previous transcription output as context for next audio window to improve consistency and flow. Enabled: better coherence but may get stuck repeating errors. Disabled: each segment processed independently, more resilient to errors but may have inconsistent terminology. Recommended for longer conversations or presentations. |
| `--ignorelist`          | Path to blacklist/filter file containing words or phrases to exclude from transcription output. Must be a .txt file with one term per line. Useful for filtering profanity, repetitive phrases, or background noise words. Works with both real-time and file processing modes. Use with --auto_blocklist for automatic blacklist management. |
| `--auto_blocklist`      | Automatically add frequently filtered phrases to the blacklist file for permanent filtering. When a phrase is blocked 3 or more times during transcription, it's automatically added to --ignorelist file. Requires --ignorelist to be specified. Useful for learning and removing recurring background noise or unwanted content. |

## Stream-Specific Language Arguments

| Flag                    | Description                                                      |
|-------------------------|------------------------------------------------------------------|
| `--stream_language`     | Force specific source language for stream transcription instead of automatic detection. Use language codes like 'en', 'ja', 'es', 'fr', etc. Improves accuracy and processing speed when stream language is known and consistent. Leave empty for automatic language detection. |
| `--stream_translate`    | Enable automatic translation of stream transcriptions to English (or target language if specified). Translation occurs after transcription, showing both original and translated text. Useful for understanding foreign language streams. Requires additional processing time and internet connection for best quality. |
| `--stream_transcribe`   | Enable stream transcription with optional target language specification. Use '--stream_transcribe English' to transcribe to specific language, or just '--stream_transcribe' for default transcription. Processes live audio into text with timing information suitable for real-time applications. |
| `--stream_original_text` | Display the automatically detected source language of stream audio alongside transcriptions. Useful for multilingual streams or when stream language changes during broadcast. Shows confidence level of language detection to help verify accuracy of transcription language selection. |

## Supported Languages

The application supports 98 languages through both ISO 639-1 language codes (e.g., 'en', 'es') and full language names (e.g., 'English', 'Spanish'). Some examples include:

- **en** - English
- **es** - Spanish
- **fr** - French
- **de** - German
- **ja** - Japanese
- **ko** - Korean
- **zh** - Chinese
- **ar** - Arabic
- **hi** - Hindi
- **it** - Italian
- **pt** - Portuguese
- **ru** - Russian
- **vi** - Vietnamese
- **th** - Thai
- **tr** - Turkish

For a complete list of supported languages, refer to the `modules/languages.py` file in the codebase.

## Details & Examples

### Basic Language Selection

Set the source language for improved accuracy:
```bash
python synthalingua.py --language ja --file_input video.mp4
```

### Translation

Translate transcribed text to a target language:
```bash
# Translate to English (default)
python synthalingua.py --translate --language ja

# Translate to specific target language
python synthalingua.py --translate --language ja --target_language en
```

### Stream Transcription with Language

Transcribe or translate live streams:
```bash
# Transcribe Japanese stream
python synthalingua.py --stream https://twitch.tv/channel --stream_language ja

# Translate stream to English
python synthalingua.py --stream https://youtube.com/watch?v=ID --stream_translate --stream_language es
```

### Content Filtering

Use blacklist to filter unwanted phrases:
```bash
python synthalingua.py --ignorelist blacklist.txt --auto_blocklist
```

Example `blacklist.txt` file:
```
thanks for watching
thank you for watching
please subscribe
subscribe to my channel
```

### Advanced Language Conditioning

Use previous text context for better coherence:
```bash
python synthalingua.py --condition_on_previous_text --language en --microphone_enabled "Microphone"
```

---
[Back to Index](./home)
