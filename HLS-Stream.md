## Info
HLS (HTTP Live Streaming) is a protocol developed by Apple Inc. for streaming media over the internet. It works by breaking the overall stream into a sequence of small HTTP-based file downloads, each download loading one short chunk of an overall potentially unbounded transport stream. These small files are usually in MPEG-2 Transport Stream (.ts) format.

## Breakdown
Here's a breakdown of how HLS works and what a .ts file is:

* **Segmentation**: The media content, such as a video or audio stream, is divided into small segments. These segments typically last a few seconds each. Segmentation allows for adaptive streaming, where the client can switch between different quality levels or resolutions based on available bandwidth and device capabilities.
* **Playlist Generation**: HLS uses a playlist file, usually with the extension .m3u8, which contains information about the available segments and their URLs. This playlist file is served by an HTTP server and is periodically updated with new segments as they become available.
* **Transport Stream (.ts) Files**: Each segment of the media content is stored as a separate .ts file. These files are typically encrypted for content protection and are served over HTTP. The .ts format is based on the MPEG-2 transport stream format, which is commonly used for broadcasting digital television.
* **Adaptive Bitrate Streaming**: HLS allows for adaptive bitrate streaming, where the client can dynamically switch between different quality levels based on network conditions. The playlist file contains multiple variant streams at different bitrates, and the client selects the appropriate stream based on available bandwidth.
* **Client-Side Playback**: The client, such as a web browser or media player, downloads the playlist file and selects the appropriate segments to download based on the current playback position. The segments are downloaded sequentially and played back in the correct order, providing a smooth streaming experience.

Downloading each chunk of a .ts file in HLS streaming is relatively straightforward due to the segmented nature of the content delivery. Here's a breakdown of the process and how it facilitates near real-time translation or transcription:

* **Segmented Delivery**: In HLS, the media content is divided into small segments, typically lasting a few seconds each. Each segment is stored as a separate .ts file on the server.
* **Sequential Download**: When a client, such as a web browser or media player, requests to play a streaming video, it first downloads the playlist file (.m3u8) from the server. This playlist file contains the URLs of the individual .ts files corresponding to each segment of the video.
* **Downloading Segments**: The client then sequentially downloads each segment of the video by following the URLs provided in the playlist file. Since each segment is a separate `.ts` file, the client can download them one by one without needing to download the entire video at once.
* **Real-Time Processing**: As each segment of the video is downloaded, it can be processed in near real-time for translation or transcription. This processing can be done concurrently with the downloading of subsequent segments, allowing for almost instantaneous conversion of the content.
* **Streaming Playback**: Once a segment is downloaded and processed, it can be read back to the user.
* **Continuous Operation**: The process continues as the client downloads and processes each subsequent segment of the video. This allows for a seamless streaming experience where the content can be translated or transcribed in real-time as it is being viewed by the user.

## HLS Wrapper Settings
| GUI Element | Description |
| ----------- | ----------- |
| Stream URL | This is the url you will put of the live stream link. Example: `https://someurl.come/stream.m3u8` or a live stream url like `https://youtu.be/DyeEL5y4iOI` or `https://www.twitch.tv/laplusdarknesss_hololive` |
| Stream Chunk Size | How many chunks of the stream to download, depending on the service, chunk size varies. 1 chunk can be 1s, to 10s. You'll need to experiment. |
| Show original text | Show the spoken text heard. |
