# YT Live Monitor

**Record live streams, find the moment you need and export the clip.** YT Live Monitor is a Windows app for YouTube, Rumble, X and other sites supported by [yt-dlp](https://github.com/yt-dlp/yt-dlp).

The redesigned **Studio** brings the waveform, transcript, timecodes and clips together. Use **Ask AI** to find a conversation while the stream downloads, or **Clips only** to grab selected sections of a replay without saving the entire video. Transcription and AI run on your PC. No subscription or API key required.

## Download v11.1.2 · Windows x64

| Choose one | Download | After extracting the ZIP |
| --- | --- | --- |
| New users, v10.0 or older bundled editions | **[Full Windows installer](https://github.com/basedpill-dev/yt-live-monitor/releases/download/11.1.2/YT-Live-Monitor-11.1.2-Windows.zip)** | Run `YT-Live-Monitor-11.1.2-OnlineSetup.exe` |
| Existing online installations, v10.1 through v11.1.1 | **[Update to v11.1.2](https://github.com/basedpill-dev/yt-live-monitor/releases/download/11.1.2/YT-Live-Monitor-11.1.2-Update.zip)** | Close Live Monitor and run `YT-Live-Monitor-11.1.2-Update.exe` |

The full installer downloads Python, yt-dlp, Deno, FFmpeg and ffprobe, then creates desktop and Start menu shortcuts. The updater keeps your existing shortcut, settings, history and local models. Finish any recordings before updating.

[Release notes](https://github.com/basedpill-dev/yt-live-monitor/releases/tag/11.1.2) · [All releases](https://github.com/basedpill-dev/yt-live-monitor/releases)

## Six new themes in v11.1.2

Click the theme name beside **Settings** to see colour swatches for all 13 themes. Choose one to apply it across the dashboard and Studio. Live Monitor remembers your choice the next time you open it.

![Six dashboard themes, left to right by row: Vice City, Black Ice, Afterburn, Acid Lime, Rosewood and Porcelain](https://github.com/basedpill-dev/yt-live-monitor/releases/download/11.1.2/YTLM-11.1.2-Themes.png)

| Left | Right |
| --- | --- |
| **Vice City** · Neon pink on midnight purple | **Black Ice** · Cyan on deep navy |
| **Afterburn** · Burnt orange on charcoal | **Acid Lime** · Fluorescent lime on near-black |
| **Rosewood** · Champagne gold on burgundy | **Porcelain** · Cobalt blue on warm white |

The dashboard now opens in a smaller window centred on your available desktop. You can resize or maximise it as usual.

## Chat replay and thumbnails

- **YouTube chat replay:** Export a full replay or a time range as a transparent MOV. Place it above your footage in a compatible editor to show messages as they appeared during the stream.
- **Video thumbnails:** Cards and Studio now show the original thumbnail beside the title when available.

## Start a capture

Paste a link, choose a save folder and select **Video** or **Audio · MP3**. The app remembers the last folder you used.

| Mode | When to use it |
| --- | --- |
| **From start** | A stream is already live. Record from the beginning when the source makes it available. |
| **Wait** | A stream is scheduled. Leave the app open and your PC awake. Recording starts when a check detects it going live. |
| **Download** | Save an existing video or finished replay. |
| **Clips only** | Enter one or more start and end times, then download selected ranges from a seekable video or replay. |

Use **Watch channel** to monitor a YouTube channel for new broadcasts. Switch between **Cards** and **Compact** to track multiple recordings.

## Find a moment and turn it into a clip

1. Turn on **Auto transcribe**. Whisper transcribes available audio locally as it downloads. You can also use **Open media** for a recording you already have.
2. Double-click a recording to open **Studio**. Press **Ctrl+F** to search the transcript, or use **Ask AI** to ask something like *“When did they first discuss ticket prices?”* Click a timestamp to check the conversation.
3. Select a transcript line or Shift-click a range. Choose **Clip selection**, adjust the times and click **Add clip**.
4. Once the recording finishes, select the clips you want and choose **Export selected**. Each clip is saved separately.

**History** keeps saved marks and clip lists even if you haven't exported them. Reopen a recording to continue editing, search saved transcripts or export captions as SRT.

### Optional local AI

Open **Settings → Local AI**. Start with **Qwen3 8B**, **Auto** and **Balanced**. Allow about 6 GB of free space for the 8B model or 11 GB for 14B. Whisper uses a separate, smaller English model and works without Ask AI.

Models download during setup. Your recordings, transcripts and questions are processed locally. For a quick test, use **Open SRT** with the included `Try-Ask-AI.srt`.

## Mark moments directly on YouTube

Both ZIPs include the optional Chrome extension. Already using extension **10.9.4**? Keep it installed.

1. Keep the extracted `Chrome-Extension` folder somewhere permanent.
2. Open `chrome://extensions`, enable **Developer mode**, click **Load unpacked** and select that folder.
3. In Live Monitor, open **Settings → Pair Chrome**. Enter the pairing code in the extension and refresh your YouTube tab.

Hover over the player to access **Mark now**, **Enter time** and **Clips**. Press **Alt+Shift+M** to mark the current playhead, even after pausing or rewinding. Marking still works after a download stops as long as the desktop app stays open.

Export marks as **SRT** for CapCut and other editors that import captions, or **JSON** for Kdenlive. In CapCut, import the SRT as temporary captions and hide or remove them before your final export.

## Add YouTube chat to an edit

Open **Chat MOV** on a recording card or go to **History → Studio → Chat MOV**. YouTube must have an accessible chat replay for the finished stream. The app fetches chat on demand without downloading the video again.

For a clip from **12:30 to 13:15**, enter those same times in Chat MOV. Place the resulting 45-second overlay above the clip and line up their starts. For the whole replay, leave the default times.

The MOV contains a timed recreation of chat text and usernames with a transparent background. It does not reproduce every badge, sticker or emoji. Test a short range first to check your editor's support for QuickTime Animation with alpha.

## Help

- **A link stopped working?** Check for yt-dlp updates in **Settings**. You can also schedule daily or weekly checks.
- **No transcript?** Run **Settings → Test Whisper**. Some sources need the finished recording before audio can be read.
- **Need more detail?** See `START-HERE.txt` inside either download for setup, troubleshooting and export instructions.

