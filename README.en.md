<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="branding/dmrstudio-dark.svg">
    <img src="branding/dmrstudio-light.svg" width="84" alt="DMR Studio">
  </picture>
</p>

<h1 align="center">DMR Studio 1.1</h1>

<p align="center"><strong>Automatically record livestreams on Windows, keep the live chat and publish multipart replays.</strong></p>
<p align="center"><a href="README.md">简体中文</a> · English &nbsp; / &nbsp; Windows x64 &nbsp; / &nbsp; build 45</p>

<p align="center">
  <strong><a href="https://github.com/jiabenguiyin/DMRStudio/releases/latest/download/DMRStudio-Setup-1.1.exe">Download for Windows ↓</a></strong> &nbsp; · &nbsp;
  <strong><a href="https://www.bilibili.com/video/BV1Q72CzkEnr/">▶ Watch the 1.1 trailer on Bilibili</a></strong> &nbsp; · &nbsp;
  <a href="https://github.com/jiabenguiyin/DMRStudio/releases/latest">Release notes and checksums</a> &nbsp; · &nbsp;
  <a href="docs/quick-start.en.md">Quick start</a> &nbsp; · &nbsp;
  <a href="https://github.com/jiabenguiyin/DMRStudio/issues">Report an issue</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/v1.1/en-home-dark.png">
    <img src="docs/screenshots/v1.1/en-home-light.png" width="100%" alt="Home with two active recordings, session times, segment progress and processing queues">
  </picture>
  <br>
  <sub>Studio 1.1 with sample projects &nbsp; · &nbsp; <a href="docs/screenshots/v1.1/en-home-light.png">Light</a> &nbsp; / &nbsp; <a href="docs/screenshots/v1.1/en-home-dark.png">Dark</a></sub>
</p>

**Build 45 · Trim a replay right after recording.** Select **Edit** beside a finished video in Render Center to open it on a new timeline. In Recording History, choose **Edit clips** to pick the original or the danmaku version. [See the trimming guide](docs/quick-start.en.md#edit-and-caption-a-replay).

## A new look in 1.1

Home shows which rooms are recording, how long each session has run and where you are in the current segment. Switch between light, dark and system themes in the top bar. Under **System Settings → General and Appearance**, choose Liquid Glass or Classic. You can also turn motion off separately.

| Schedule the next stream | Preview danmaku before rendering |
| :--- | :--- |
| <a href="docs/screenshots/v1.1/en-schedule.png"><img src="docs/screenshots/v1.1/en-schedule.png" alt="Schedule a three-hour recording window in dark mode" width="440"></a> | <a href="docs/screenshots/v1.1/en-danmaku.png"><img src="docs/screenshots/v1.1/en-danmaku.png" alt="Preview scrolling comments at 80% opacity in the top third of the picture" width="440"></a> |
| Set a monitoring window or choose the one, three or six-hour preset. | Adjust size, speed and density. Test readability against light and dark scenes. |

## From live monitoring to a multipart replay

<a href="docs/screenshots/v1.1/en-tasks.png"><img src="docs/screenshots/v1.1/en-tasks.png" alt="Recording Tasks with live status, recording status and output folders for multiple rooms" width="100%"></a>

1. **Monitor multiple rooms.** Paste a room URL into **Recording Tasks**, choose an output folder, enable the task and start the engine. Leave monitoring active or set a time window using your PC’s local clock.
2. **Save long streams in parts.** At `1800` seconds per segment, an uninterrupted two-hour stream gives you about four files. Home shows separate timers for the session and the current segment. A stream that resumes within the configured wait period stays in the same session.
3. **Keep the video and live chat.** For supported rooms, enable **Record danmaku** and **Render danmaku version after recording**. Studio can render one segment while recording the next. Turn off automatic cleanup to keep source videos and ASS files for future renders.
4. **Organize and publish replays.** Find sessions, segment counts and output folders in Recording History. Choose **Do not upload** for local archives. For Bilibili, authorize an account, then choose the original, the danmaku version or both. Later segments of the same session are appended to the corresponding submission for each version.

**Only want the danmaku version on Bilibili?** Enable automatic rendering and danmaku uploads, then disable source video uploads. Follow progress in the Render Center and Upload Center. See the [recording and publishing guide](docs/quick-start.en.md).

<details>
<summary>Optional tools for captions and highlights</summary>

Drop a file into the [Video Editor](docs/screenshots/v1.1/en-workbench.png). Press <kbd>J</kbd> to jump to a time, <kbd>Q</kbd> to trim the clip before the playhead or <kbd>W</kbd> to trim after it. Open the [advanced editor](docs/screenshots/v1.1/en-advanced.png) for overlays, transitions, masks and keyframes.

Transcribe long recordings in sections, review a single draft with the original timestamps and export SRT. Whisper Tiny is built in. FunASR, Faster-Whisper and WhisperX run locally after an initial download.

</details>

## Install or upgrade

[Windows installer](https://github.com/jiabenguiyin/DMRStudio/releases/latest/download/DMRStudio-Setup-1.1.exe) · [ZIP package](https://github.com/jiabenguiyin/DMRStudio/releases/latest/download/DMRStudio-Setup-1.1-Windows.zip) · [All releases](https://github.com/jiabenguiyin/DMRStudio/releases)

- Choose either download. For the ZIP, extract it completely and run the installer inside. Choose a writable folder for the current user. Installing for everyone requires administrator privileges.
- To upgrade, stop the engine, let renders and uploads finish, quit Studio from the system tray and choose the existing installation folder. The installer is unsigned. Check the [release checksums](https://github.com/jiabenguiyin/DMRStudio/releases/latest).

## Common questions

**What happens if a streamer goes offline briefly?**

Check **Wait after stream ends (minutes)** in the task settings. With a 15-minute wait, a stream that returns after five minutes stays in the same session. Studio cannot recover footage from the offline interval. Longer waits delay final processing.

**How do I request original quality on Bilibili?**

Verify your default account in **Upload Accounts**. Under **System Settings → General and Appearance**, enable **Use the default Bilibili account for live-stream quality**. Save, then restart the engine. The available streams depend on the room and your account permissions.

**Can I connect a local agent?**

Create an MCP client configuration in **System Settings**. Access defaults to read-only. Keep Studio running and keep the generated keys private.

## Guides and support

[Quick start](docs/quick-start.en.md) · [Platform compatibility](docs/platforms.en.md) · [YAML and migration](docs/yaml-configuration.en.md) · [中文教程](docs/quick-start.md)

Only record, download and publish material you have permission to use. Include your build number, steps to reproduce and redacted diagnostics in [Issues](https://github.com/jiabenguiyin/DMRStudio/issues). Keep login QR codes, cookies and keys private.

<details>
<summary>Archive · DMR Studio 1.0 trailer (32 seconds)</summary>

[Watch on Bilibili](https://www.bilibili.com/video/BV13rWC6qEgg) · [Original MP4](https://github.com/jiabenguiyin/DMRStudio/blob/main/docs/media/DMRStudio-v1.0-promo.mp4)

</details>

This repository hosts documentation and Windows releases. The application source is maintained separately.
