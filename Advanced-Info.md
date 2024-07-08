**Synthalingua** is a powerful, open-source, real-time audio translation tool driven by artificial intelligence. It leverages the power of OpenAI's Whisper model to provide accurate transcriptions and translations across a multitude of languages. Whether you're a language enthusiast, a gamer connecting with international communities, or simply want to enjoy content from around the world, Synthalingua has something to offer.

### Features

* **Real-time Transcription and Translation:** Experience near-instantaneous conversion of spoken language into text and translations.
* **Multilingual Prowess:**  Synthalingua supports a vast library of languages, breaking down communication barriers and opening up a world of content.
* **Hardware Accelerated:**  Harness the power of your GPU for lightning-fast processing or utilize your CPU's multi-core capabilities for efficient performance.
* **Highly Customizable:** Fine-tune every aspect of your experience with granular control over RAM usage, microphone sensitivity, output formats, and much more.
* **Seamless Discord Integration:**  Share real-time transcriptions and translations directly to your Discord server, enhancing communication and accessibility.
* **Live Stream Transcription:**  Follow along with your favorite Twitch or YouTube streams, even if they're in another language, with live transcription and translation.
* **Effortless Caption Generation:**  Create accurate subtitles for your video and audio files, making them accessible to a wider audience.
* **Intuitive Web Server Interface:**  View and interact with transcriptions and translations conveniently through your web browser.

### Unleashing Synthalingua's Potential: Command Line Arguments

Synthalingua's true power lies in its extensive command-line interface. Here's a breakdown of key arguments and how they can be combined to create powerful workflows:

**Resource Management:**

* `--ram`: Tailor the model size to your hardware's capabilities, choosing from 1GB, 2GB, 4GB, 6GB, or 12GB options.
* `--ramforce`: Override safety checks and force a specific RAM allocation. Use with caution!
* `--device`: Select between CPU (`cpu`) and GPU (`cuda`) processing based on your system's strengths.
* `--cuda_device`: Specify which GPU to utilize if you have multiple.

**Audio Input and Control:**

* `--energy_threshold`: Fine-tune microphone sensitivity to filter out background noise and focus on the speaker.
* `--mic_calibration_time`: Calibrate your microphone for optimal performance or skip the process entirely.
* `--list_microphones`:  Easily identify and select the correct microphone from a list of available devices.
* `--set_microphone`:  Set your preferred microphone as the default input source.
* `--stream`:  Provide a direct URL to an HLS stream (e.g., Twitch, YouTube) for live transcription and translation.
* `--file_input`:  Specify the path to a local audio or video file for caption generation or offline processing.

**Language Selection and Translation:**

* `--language`:  Define the source language of the audio you want to transcribe or translate.
* `--target_language`:  Set the desired output language for translations and transcriptions.
* `--translate`:  Enable translation of the transcribed text into English.
* `--transcribe`:  Transcribe the audio into the specified target language.
* `--auto_model_swap`:  Dynamically switch between language models based on detected speech, ensuring optimal accuracy.
* `--auto_language_lock`:  Lock onto a detected language after a few successful recognitions to reduce latency and improve consistency.

**Output Customization and Integration:**

* `--no_log`:  Display only the most recent translation or transcription, ideal for real-time displays.
* `--discord_webhook`:  Provide your Discord webhook URL to receive instant transcription and translation updates.
* `--save_transcript`:  Save the generated transcript to a text file for later review or archival.
* `--save_folder`:  Specify a custom output directory for your transcripts.
* `--makecaptions`:  Activate caption generation mode, requiring `--file_input`, `--file_output`, and `--file_output_name` flags.
* `--portnumber`:  Launch a local web server on the specified port, allowing you to view transcriptions and translations in your browser.

**Advanced Features:**

* `--use_finetune`:  Leverage a fine-tuned model for potentially higher accuracy, but at the cost of increased resource usage.
* `--stream_chunks`:  Adjust the number of audio chunks used for stream processing, balancing accuracy with latency.
* `--cookies`:  Utilize cookie files to access password-protected or region-restricted streams.
* `--ignorelist`:  Provide a text file containing words or phrases to exclude from the output.
* `--condition_on_previous_text`:  Improve text coherence by conditioning the model on previously generated text.

### Examples

* **Real-time Japanese to English translation with microphone input:**
   ```bash
   python transcribe_audio.py --ram 6gb --translate --language ja --energy_threshold 300
   ```
* **Generate English captions for a French movie and send them to Discord:**
   ```bash
   python transcribe_audio.py --ram 12gb --makecaptions --file_input "movie.mkv" --file_output "subtitles" --file_output_name "eng_subs" --language fr
   ```
* **Transcribe a live Korean Twitch stream in real-time, displaying the original text and English translation in your browser:**
   ```bash
   python transcribe_audio.py --ram 12gb --stream_translate --stream_language ko --stream "https://www.twitch.tv/yourstream" --stream_original_text --portnumber 4000 
   ```

### Troubleshooting and Support

For solutions to common issues, refer to the "Troubleshooting" section in the main README file. If you need further assistance or want to contribute to the project, visit the Synthalingua GitHub repository. 
