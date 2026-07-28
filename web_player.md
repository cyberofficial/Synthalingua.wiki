# Web Player (html_data)

The Synthalingua Web Player provides a real-time, browser-based interface for viewing live transcriptions, translations, and original subtitles from streams or microphone input. It is served automatically when you launch Synthalingua with the `--portnumber` argument.

---

## Features
- **Live subtitle, translation, and transcription display**
- **Dark mode** and font size customization via URL parameters
- **Responsive video player** with overlayed headers
- **Supports Twitch, YouTube, and custom HLS streams**
- **Easy browser access on local network**

---

## How to Use

### 1. Start the Web Server
Run Synthalingua with the `--portnumber` argument to start the HTTP server. Use `--serverip` to control which interface is exposed (defaults to `127.0.0.1`, meaning local machine only):

    # Restrict access to the local machine only (default behavior)
    python synthalingua.py --stream <stream_url> --stream_language <lang> --stream_translate --serverip 127.0.0.1 --portnumber 8080

    # Publicly accessible on the local network
    python synthalingua.py --stream <stream_url> --stream_language <lang> --stream_translate --serverip 0.0.0.0 --portnumber 8080

Optionally, add `--https <port>` to launch a self-signed TLS endpoint alongside HTTP:

    python synthalingua.py --stream <stream_url> --stream_language <lang> --stream_translate --serverip 127.0.0.1 --portnumber 8080 --https 8443

After starting the server, open your browser and go to `http://<server-ip>:8080` (or `https://<server-ip>:8443` if HTTPS is enabled).

### 2. Web Player Layout
- **Video Frame**: Embedded stream or video
- **Headers**: Three overlayed text bars for original, translated, and transcribed text
- **Dark Mode**: Toggle with `?darkmode=true` in the URL
- **Font Size**: Adjust with `?fontsize=24` (any px value)

### 3. URL Parameters
- `showoriginal` – Show original detected text
- `showtranslation` – Show translated text
- `showtranscription` – Show transcribed text
- `darkmode` – Enable dark mode (`true`/`false`); use `viewport-fit` for safe-area-aware dark mode on notched devices
- `fontsize` – Set header font size in px (e.g., `fontsize=28`)
- `captionwidth` – Set caption text width in px (e.g., `captionwidth=800`)
- `videosource` – Set video source (Twitch, YouTube, HLS)
- `id` – Video ID for supported platforms

Example:

    http://localhost:8080/player.html?showoriginal&showtranslation&darkmode=true&fontsize=28

### 4. Customization
- **Dark Mode**: Changes background and header colors for low-light viewing
- **Font Size**: Makes headers easier to read from a distance
- **Header Visibility**: Show/hide any combination of original, translated, or transcribed text

---

## File Structure
- `html_data/index.html` – Main landing page
- `html_data/player.html` – Main web player UI
- `html_data/static/index.js` – JS for index page
- `html_data/static/player_script.js` – JS for player page (handles URL params, header updates, video embedding)
- `html_data/static/styles.css` – Styling for all web UI

---

## Advanced: Embedding and Remote Access
- You can embed the player in OBS or other tools using the local URL.
- For remote access, bind to `0.0.0.0` with `--serverip 0.0.0.0` (default is `127.0.0.1`), then open the chosen port(s) in your firewall/router.
- Enable HTTPS with `--https` if you need encrypted browser access. (A temporary self-signed certificate is generated automatically.)
- Password protection is available via `--remote_hls_password_id` and `--remote_hls_password`.

---

## Troubleshooting
- If the web player does not load, ensure the server is running and the port is open
- For custom video sources, check the `videosource` and `id` URL parameters
- For more help, see [web_discord](./web_discord) or [troubleshooting](./troubleshooting)

---

[Back to Index](./home)
