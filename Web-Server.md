The webserver is the API service of the tool. If you want floating captions/ or OBS/XSplit source, you'll need this enabled.

| Source Type | URL | Description |
| ----------- | --- | ----------- |
| Original | http://localhost:2000?showoriginal | This will show the original detected text. So if someone says `Kon'nichiwa` it'll show as `こんにちは`. |
| Translation | http://localhost:2000?showtranslation | This will show text translated into English, this will also do normal captions for English. So if someone says `Kon'nichiwa` it'll show `Hello`. This is the option you want for `Any` -> `English` translation.  |
| Translation 2 | http://localhost:2000?showtranscription | This is the option to show the input to desired output, so if someone says `Kon'nichiwa` and you chose French, it'll show `Bonjour`. This is the option you want for `Any` -> `Any` translation. |

Port `2000` is default, you can change this setting.