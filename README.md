# YT Live Monitor v10.8

Record livestreams, watch YouTube channels and save timecodes while you watch.
For Windows 10 and 11 (64-bit).

**[Download the latest release](https://github.com/basedpill-dev/yt-live-monitor/releases/latest)**

## Installation

Choose one file under **Assets** and extract it before running the EXE.

- **New users, 10.0 or the bundled edition:** Use **YT-Live-Monitor-10.8-Windows.zip**.
  Run OnlineSetup with internet access. It installs a separate copy with the tools you need.
- **Online edition 10.1 through 10.7.2:** Export your marks and transcripts, close the app,
  then use **YT-Live-Monitor-10.8-Update.zip**. Run Update to keep your settings and tools.

## New in 10.8: YouTube markers in Chrome

The optional Chrome extension is included in both ZIPs.

1. Keep the extracted folder. In Chrome, open `chrome://extensions`, enable **Developer mode**,
   click **Load unpacked** and select the **Chrome-Extension** folder.
2. In YT Live Monitor, go to **Settings → Pair Chrome**. Open **YT Live Monitor • Marks**
   from Chrome's extensions menu, enter the eight-digit code and click **Pair**.
3. Refresh YouTube and open the same video you're capturing. Move the mouse over the player.
4. Click **Mark Now** or press **Alt+Shift+M** to save the playback time, even if you've
   paused or rewound. **Enter Time** lets you enter a timecode, end time and label.
5. Open **Marks** in the desktop app to edit and export SRT captions for CapCut and other
   editors, or JSON markers for Kdenlive. Export before closing the app.

The extension sends the player time unchanged. If the recording starts late, use
**Shift all on export** to adjust for the difference. Desktop **Mark** still uses the
live runtime. Pairing is local to your PC and the extension does not read your cookies.

## Features

- Record live streams from the available beginning or wait for a stream to end.
- Download existing videos from YouTube, Rumble, X and other sites supported by yt-dlp.
- Watch YouTube channels for new streams and start captures automatically.
- Transcribe English locally with Whisper, search the text and export TXT or SRT.
- Save video or MP3 audio, track runtime and progress, and remember your last folder.
- Schedule yt-dlp updates and choose from five colour themes.

Transcription is optional. First use downloads Whisper and an English model
(about 148 MB). Text can lag while recording. Some formats need to finish first.
