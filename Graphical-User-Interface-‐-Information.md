# Page is currently under active work.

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
* CPU - This is the universal option. This works on all CPUs so it's not as strong as the CPU option but it does fair well.
