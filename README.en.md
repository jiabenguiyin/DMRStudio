<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="branding/dmrstudio-dark.svg">
    <img src="branding/dmrstudio-light.svg" width="84" alt="DMR Studio">
  </picture>
</p>

<h1 align="center">DMR Studio 1.1</h1>

<p align="center"><strong>Record livestreams, render danmaku and edit highlights on Windows.</strong></p>
<p align="center"><a href="README.md">简体中文</a> · English &nbsp; / &nbsp; Windows x64 &nbsp; / &nbsp; build 44</p>

<p align="center">
  <strong><a href="https://github.com/jiabenguiyin/DMRStudio/releases/latest/download/DMRStudio-Setup-1.1.exe">Download for Windows ↓</a></strong> &nbsp; · &nbsp;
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

## A new look in 1.1

Home shows which rooms are recording, how long each session has run and where you are in the current segment. Switch between light, dark and system themes in the top bar. Under **System Settings → General and Appearance**, choose Liquid Glass or Classic. You can also turn motion off separately.

| Schedule the next stream | Preview danmaku before rendering |
| :--- | :--- |
| <a href="docs/screenshots/v1.1/en-schedule.png"><img src="docs/screenshots/v1.1/en-schedule.png" alt="Schedule a three-hour recording window in dark mode" width="440"></a> | <a href="docs/screenshots/v1.1/en-danmaku.png"><img src="docs/screenshots/v1.1/en-danmaku.png" alt="Preview scrolling comments at 80% opacity in the top third of the picture" width="440"></a> |
| Set a monitoring window or choose the one, three or six-hour preset. | Adjust size, speed and density. Test readability against light and dark scenes. |

## Turn a long stream into a one-minute clip

<a href="docs/screenshots/v1.1/en-advanced.png"><img src="docs/screenshots/v1.1/en-advanced.png" alt="Advanced editor with transitions, keyframes, overlays, captions and an audio waveform" width="100%"></a>

1. **Record automatically.** Open **Recording Tasks**, enter a room URL, choose an output folder, enable the task and start the engine. Check both the room and the recording status on the [monitor cards](docs/screenshots/v1.1/en-tasks.png).
2. **Choose the moment.** Import a recording or a local file into the [Video Editor](docs/screenshots/v1.1/en-workbench.png). Press <kbd>S</kbd> to split a clip, then drag its edges to fine-tune the cut. In the Material Library, use chat activity, volume and event markers where available.
3. **Transcribe the replay.** Open **Captions** for the entire timeline, or right-click a single clip with audio. Studio splits audio longer than 15 minutes into sections, then joins the captions on the original timeline. Resume an interrupted run, review each line or export one SRT file.
4. **Finish and publish.** Add captions to the timeline and choose **Advanced → Copy timeline** to work with picture-in-picture, transitions, masks and keyframes. Export a local video or review a submission to Bilibili or YouTube in the Upload Center.

**Whisper Tiny** is built in. Choose **FunASR** for Mandarin, **Faster-Whisper** for multilingual audio or **WhisperX** for Mandarin timestamp alignment. Both editors share the optional models, which run locally after download.

## Install or upgrade

[Windows installer](https://github.com/jiabenguiyin/DMRStudio/releases/latest/download/DMRStudio-Setup-1.1.exe) · [ZIP package](https://github.com/jiabenguiyin/DMRStudio/releases/latest/download/DMRStudio-Setup-1.1-Windows.zip) · [All releases](https://github.com/jiabenguiyin/DMRStudio/releases)

- Choose either download. For the ZIP, extract it completely and run the installer inside. Choose a writable folder for the current user. Installing for everyone requires administrator privileges.
- To upgrade, stop the engine, let renders and uploads finish, quit Studio from the system tray and choose the existing installation folder. The installer is unsigned. Check the [release checksums](https://github.com/jiabenguiyin/DMRStudio/releases/latest).

## Common questions

**Does Studio automatically pick highlights?**

Recording segments split files by duration. Transcription sections keep speech recognition manageable and leave the original video intact. You choose the moments to keep in the player or timeline.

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
