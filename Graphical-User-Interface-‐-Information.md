# Page is currently under work.

## Main User Interface 

This is the main user interface. I know it looks overwhelming at first. Once you understand what is what and how it works, it's pretty much "oh neat" sort of thing. This UI is meant to be super simple as possible with out feeling like you are being overwhelmed. If you feel like the UI is overwhelming, please do feel free to reach out, suggest changes and I'll see what can be done. This UI is not 'final' but it's what I like sofar with it.

<img src="https://github.com/user-attachments/assets/9811063e-4e94-4fab-a64d-a6044c2f9a66" width=30%>


## Audio Source
![Synthalingua_Wrapper_oVDVelFz6V](https://github.com/user-attachments/assets/dd6619e5-fb6a-4204-938e-fe0be92e1af2)

Lets take a look at the audio source section. Each section has it's own tab in the GUI which are in the center like shown here below.

![Synthalingua_Wrapper_XzggwOJjRe](https://github.com/user-attachments/assets/f4eb2c91-f9ab-48b0-8536-73e75434418e) 

You'll need to remember to choose the function you want, then switch to that tab in the gui. This will be automatically done for you, but for now it's manually required of you to swap tabs your self.

### HLS Stream
This Option is for live stream style content that involves services like Twitch, YouTube, and media streams that allow streaming sources in formats of like m3u8 [[Learn about m3u8 here.](https://www.lifewire.com/m3u8-file-2621956#:~:text=A%20file%20with%20the%20M3U8,for%20an%20internet%20radio%20station.)]. Most of the time, the built in function using yt-dlp can detect said stream source just from a url alone. Please note, that this function is for live streams only and not video content like a normal youtube video. Well not anyway 😏 it's on my todo list, but not higher up.

### Microphone
This option is used for microphone inputs or audio input used from like headsets or virtual audio cables like [Voicemeeter](https://vb-audio.com/Voicemeeter/). Usually this option is more advertised towards streamers or someone with some knowledge of audio routing, this option is a bit more advanced but once you understand how it works, it's pretty much a walk in the park per~say.

### Generate Captions.
This is what it says it does. You can insert media files, eg: mp3s or mp4s, mov so on, Most filetypes are supported if it carries sound. This setting will set the gui to use generate captions functionality of the program.


## Proc Device

![Synthalingua_Wrapper_XBPSom5JER](https://github.com/user-attachments/assets/4bb608e9-e7e3-47c3-b2f5-c01600bda371)

Processor Device, "Proc Device" for short, is what the program will use for handling speech input and captions output.
* Cuda - This means it will use the GPU (Nvidia GPU). I don't have access to AMD Card so I am unable to work on AMD side of things sadly, so I am unable to create accurate working code for AMD with out additional testing or testers. Though from previous experience with reports, some users can use their AMD cards with linux installs just after getting some tinkering done.
* CPU - This is the universal option. This works on all CPUs so it's not as strong as the CPU option but it does fair well on really strong CPUs. This option is only recommended for those with not compatible systems.

## Web Server
![Synthalingua_Wrapper_OIKso7oUeV](https://github.com/user-attachments/assets/81301b1f-1782-4216-8a6c-0a5fee2e6936)

The Application requires the web server to be enabled for the Sub Title Window. You may disable it if you are sending to discord webhook or want to use the command prompt. You'll want to pick a port number, default is 2000 since nothing uses it (as what I know.) 

## Browser Source

![image](https://github.com/user-attachments/assets/215c5546-1a6e-456a-bcce-12879236a8f1)

### Use Web Browser
<img src="https://github.com/user-attachments/assets/74f9d796-5b99-4828-94b3-ce691fe50afc" width=30%>

This allows you customize a simple web browser video container to show you twitch stream or youtube stream (more options later) and overlay captions on them. This allows you to share with friends if you are advanced enough or use locally on your network and watch on your phone.
Like so: 

<img src="https://github.com/user-attachments/assets/18a9809e-f9ab-4ae2-8309-60a634e4b375" width=30%>

### Click to Copy: Original Text, Translation, Translation 2
These allow you to spawn an OBS or xsplit/streaming source to overlay on your stream, nothing really fancy, but the option is there. It's barebones for now, but will improve as time goes on.

### Show sub title window
This will show the sub title window; you can see the features of that here (placeholder)(there is no page yet 🏗️🚧)

## Features
![opera_NTph6QT5s9](https://github.com/user-attachments/assets/d48205a6-821f-4601-b2a3-dfef824b029e)

### Repeat Protection
This will try to reduce the error rate of the Language Model, sometimes random noises like a car, or sneeze, mumble or some noise will make it seem like there are words/voices speaking. The Language Model will try to convert those sound waves to text, so can be random words or letters language so on. Imagine it's like trying to Lip Read someone; you can see movement but you dont understand the full word, just how the lips are moving so you try to figure out the lip movement with know words. So if you say "Like" and "Hike" your lips move the same and to ai, it could try to determine if a passing car sounds like "lets make a cake" or something of that nature. This option will try to reduce that. This also tries to make sure it doesn't go too crazy on spamming words like "Hello. Hello. Hello. Hello. ~~" over and over. It's not full proof; but still helps.

### Use Word Block List, Edit Block List, Load Word List
This will filter out certain words or phrases from being displayed, such as sentence enhancers such as the y'ol American f-bomb from being shown. Most of the time the language model will filter out bad words, but not reliable. This will search a list of phrases or words from being displayed in the final text. So if you have like "tuna" in the list, and someone says "tunafish" it will remove "tuna" from the text and have "fish". It's a dirty method yes, but helps out on random words that may have certain things in them.

## Script or Portable Location
![Synthalingua_Wrapper_nMeFVAPE6n](https://github.com/user-attachments/assets/bd82ec5d-5b4f-44fd-a8a1-db0595208a6e)

This should be filled out automatically if not look for python file or portable exe of where it's location at.

## Ram Size + Force Ram
Valid Ram Sizes are: 1GB, 2GB, 4GB, 6GB, 12GB

This will tell the Language Model how much RAM or VRAM (if using CUDA/GPU) to use. The higher the RAM option, the more resources required and slower it may be [depending on the GPU of course.]

* Force RAM - Use this option if you want to tell the program to try and fit inside the available VRAM. So if you have a 8GB GPU, You'll choose 6GB and choose Force Ram and it'll make sure to put all 6 gigs of the AI inside the GPU. or if you have as 12GB GPU you can try to force 12GB vram max possible. This may cause instability not recommended but is worth a go if desired.


## Cookie File Name
![image](https://github.com/user-attachments/assets/cf2ebe91-7861-4ea4-8034-d53bf6cd3277)

Some streams may require cookies set or if you are subbed to a twitch channel or youtube premium, this will allow you to avoid ads, you'll need to save cookies as `netscape` format into the cookies folder as a `.txt` file. If a folder doesn't exist, create it. You can save cookies using this https://cookie-editor.com/ or any other cookie editor, but it must be in netscape format.
What ever you named the text file in the cookies folder, you'll be able to see the file if you click the refresh button next to it. If you are unsure about how to grab a cookie from a browser, make a ticket and I'll help you.

You'll need to remember that stream sites will slip ads into video streams like youtube and twitch, and thus the script will also view those ads to comply with those services. You can use cookies to avoid such things. Remember this program is meant to be legitimate; not a way to bypass protections. 

## Stream Language
The meat and potatoes of the application. Many languages are supported, though some are better than others in terms of translation. Stream language is the primary language source of the video stream or speaker. So if the person speaks Japanese, set to Japanese.

### English Translated Captions
Enable the option if you want to translate to English.

### Secondary Translation
Enable the check box and click the language you wish to cross translate to. This will allow you to translate Japanese to French for example. Please note cross translation is not full proofs, errors may happen. Content can be lost, or missed. This is not meant to be a replacement.

## Discord Web Hook
You can send your out put to discord in a channel when you use the webhook option. Pretty much allows you to host a caption service for you and friends to watch a stream together.


***

# HLS Settings

### Stream URL
Input the stream URL here, like https://twitch.tv/<streamername> or https://example.com/stream/source.m3u8 - If the url is compatible with HLS format it will work.

### Stream Chunk Size
Think as this as how many parts the program will download and combine before doing captions. For example: A general youtube live stream of normal latency will have roughly 3s of audio in a chunk. So a chunk size of 3 will wait for 9s of audio to be downloaded. A chunk size of 1 will wait have 3 seconds of audio. Meaning it will be quicker in captions but less accurate. From testing, Chunk size of 5 is plenty enough for most streams, but you can use your own amount. I like using chunk size of 3 for youtube, gives about 9s audio. Twitch is hit or miss, depends on the streamer so like chunk size of 2 or 3 works.

### Show Original Text
This will show you what the native language is being spoke and the native stream captions. So if the streamer is speaking Japanese it will show Original Japanese Text like Kanji.

### HLS Stream has Password
If the stream is behind a paywall, you can use cookies, or if the stream is behind a passwords system via URL you can use this method. Cookies are recommended, HLS password is more of there as last effort.


***

# Microphone Settings

### Energy Threshold
Set the energy threshold. This is the amount of energy required to start recording. The higher the number the more energy is required to start recording.

## Microphone Calibration Time
Set the microphone calibration time. This is the amount of time to calibrate the microphone. The higher the number the more time it will take to calibrate the microphone but the better of sound activation will be. Meaning it will monitor the microphone and if it peaks past a certain db it will start recording. meaning random key strokes wont easily set it off.

## Record Timeout
How long the program records from microphone for once it's activated.

## Phrase Timeout
How long between phrases before it's considered a new sentence. This will extend the recording time but will stop recording after x seconds.
So if you have Record time out of 5 seconds, you speak, it starts recording your voice, and after 5 seconds if you are still speaking it will still record until your sentence is done. Lets say you have a Phrase time out of 3 seconds, after your are done speaking it will wait 3 seconds, and if nothing happens then the recording will stop and the a.i. will begin it's captioning service or translation.

Record Timeout of 5s and Phrase time out 3s
|Time scale| 1s    | 2s     | 3s    | 4s     | 5s     | 6s | 7s | 8s | 9s |
| -------- | --    | --     | --    | --     | --     | -- | -- | -- | -- |
|          | Hello | Well c | ome t | o my s | stream |    |    |    | \<stops recording\> |

Record Timeout of 5s and Phrase time out 3s
|Time scale| 1s    | 2s     | 3s    | 4s     | 5s     | 6s | 7s | 8s      | 9s     | 10s   | 11s | 12s | 13s | 14s | 15s |
| -------- | --    | --     | --    | --     | --     | -- | -- | --      | --     | --    | --  | --- | --- | --- | --- | 
|          | Hello | Well c | ome t | o my s | stream |    |    | Today I | will e | at fo | od |      |     |     | \<stops recording\> |


## Set Microphone
Click on `Get IDs` to grab a list of microphones IDs. Please allow some time to get the IDs. This is a slow option, but will list all available IDs for you to use. The lower the ID the better/faster the process will be for latency. The Index Number will be the ID

![cmd_V4eF9uVVVh](https://github.com/user-attachments/assets/12b3e93a-3f65-4e0d-98a8-cfa862d6e544)


***

# Generate Captions
## ⚠️ Please note: as of right now there are known issues where the file names will not work if not in English, please make sure to use English lettering in the file path/names; will be fixed at a later date. Captions are English only for right now. You can use caption editing software to translate if you wish.

### Input file
The input file

### Save Location
Where to save the exported captions at

### Export Name
The name of caption file.


***

# Save Current Configuration
Save the entire GUI inputs for next time you run it. Will auto load.

# Generate, Run
This is the vital last step. After you are done setting the stuff you want. You will click Generate. This will create the script for the application to run. After you click Generate, click run. This will run the command for you. You can click the unhide check box if you wish to see the command being run, its hidden by default just incase of info you don't want people seeing like discord webhook.

# Save to File
You may save to a command (batch) file to run later if you wish. Great for creating a simple shortcut for recurring streams like twitch.


