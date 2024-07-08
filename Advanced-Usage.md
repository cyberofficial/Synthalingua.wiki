## Advanced Usage

This guide covers some of the more advanced features and options available in Synthalingua, allowing you to fine-tune its behavior and performance.

### Automatic Language Detection and Model Swapping

Synthalingua can automatically detect the language being spoken and switch to the most appropriate Whisper model. This is especially useful if you're dealing with audio where the language might change.

**Enable Automatic Language Detection:**

```bash
python transcribe_audio.py --auto_language_lock true [options]
```

**Enable Automatic Model Swapping:**

```bash
python transcribe_audio.py --auto_model_swap true [options]
```

**Example:**

```bash
python transcribe_audio.py --microphone_enabled true --ram 4gb --translate --auto_language_lock true --auto_model_swap true
```
This command will automatically detect the language spoken into the microphone, lock onto that language, and swap to the appropriate model for optimal transcription and translation.

### Using a Fine-Tuned Model

Synthalingua provides access to a fine-tuned Whisper model that can potentially improve accuracy, especially for specific domains or accents. However, using the fine-tuned model may require more RAM and processing time.

**Enable Fine-Tuned Model:**

```bash
python transcribe_audio.py --use_finetune true [options]
```

**Example:**

```bash
python transcribe_audio.py --microphone_enabled true --ram 6gb --language ja --translate --use_finetune true
```
This command will use the fine-tuned model for transcribing and translating Japanese audio from your microphone.

### Controlling Console Output

By default, Synthalingua displays a log of all transcriptions and translations. You can change this behavior to only show the most recent output.

**Show Only the Last Output:**

```bash
python transcribe_audio.py --no_log true [options]
```

**Example:**

```bash
python transcribe_audio.py --microphone_enabled true --ram 4gb --language en --translate --no_log true
```
This command will only display the latest translated English text from your microphone, without showing the previous transcription history.

### Word Block List

You can use a word block list to filter out specific words or phrases from the output, both in the console and in the web server interface. This is useful for removing unwanted language or common errors made by the AI.

**Specify a Word Block List:**

```bash
python transcribe_audio.py --ignorelist "C:\path\to\wordlist.txt" [options]
```

**Example:**

```bash
python transcribe_audio.py --microphone_enabled true --ram 4gb --language en --translate --ignorelist "C:\MyLists\filter_words.txt"
```
This command will filter out words and phrases listed in the `filter_words.txt` file from the transcription and translation output.

### Remote Microphone Streaming

Synthalingua allows you to stream audio from your microphone to another device over a network using HTTP Live Streaming (HLS). This can be useful for scenarios where you need to transcribe audio from a microphone that is not directly connected to the computer running Synthalingua.

To use remote microphone streaming, you'll need to run the `remote_microphone.py` script. This script will start a local web server that streams your microphone audio. You can then access the stream from another device using a media player that supports HLS.

**Run the Remote Microphone Script:**

```bash
python remote_microphone.py
```

The script will provide you with a URL and a stream key. You can use this information to access the stream from another device.

**Example:**

```
Access the HLS playlist at http://localhost:8888/index.m3u8?key=your_stream_key
```

You can then use this URL in a media player like VLC to listen to the audio stream from your microphone.

### Additional Tips

* **Experiment:** Don't hesitate to experiment with different settings and combinations of arguments to find what works best for your needs.
* **Monitor Resources:** Keep an eye on your system's CPU and RAM usage, especially when using larger models or multiple features.
* **Stay Updated:** Check the Synthalingua repository for updates and new features.

This guide provides a starting point for exploring the advanced capabilities of Synthalingua. As you become more familiar with the tool, you can discover even more ways to customize it for your specific transcription and translation tasks. 
