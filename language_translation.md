# Language & Translation

These arguments control language selection and translation features.

## Arguments
| Flag                    | Description                                                      |
|-------------------------|------------------------------------------------------------------|
| `--language`            | Source language of the audio content for improved transcription accuracy. Use language codes like 'en', 'es', 'fr', 'de', 'ja', etc. |
| `--target_language`     | Target language for translation output when using --translate mode. Must be used in combination with --translate flag. |
| `--translate`           | Automatically translate transcribed text to English using built-in translation capabilities. Works with both live microphone input and file processing. |
| `--transcribe`          | Force transcription mode instead of real-time processing. Automatically enabled for file inputs, but can be explicitly set for microphone input. |
| `--condition_on_previous_text` | Use previous output as prompt for next window (reduces repetition). |

## Details & Examples

### `--language` & `--target_language`
Set the source and target languages. Example:
```python
python synthalingua.py --language ja --target_language en
```

### `--translate` & `--transcribe`
Enable translation or transcription to a target language. Example:
```python
python synthalingua.py --translate --language ja
python synthalingua.py --transcribe --target_language es
```

### `--condition_on_previous_text`
Helps prevent repeated or similar outputs by conditioning on previous text.

---
[Back to Index](./home)
