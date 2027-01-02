# From live monitoring to a multipart Bilibili replay

[Project home](../README.en.md) · [Supported platforms](platforms.en.md) · [简体中文](quick-start.md)

For **DMR Studio 1.1 on Windows**. For a local archive, follow the first two sections. Before publishing, check the account and which version you want to share.

## Install or upgrade

Download the EXE from the [latest release](https://github.com/jiabenguiyin/DMRStudio/releases/latest) or extract the ZIP completely and run the installer inside. Choose a writable folder for the current user. An all-users installation requires administrator privileges.

To upgrade, stop the engine, wait for renders and uploads to finish, quit Studio from the tray and select the existing folder. The installer is unsigned. Compare the download and SHA-256 checksum with the release page.

## Record a livestream

1. In **Recording Tasks**, create a task. Enter a name and paste the URL of a room you have permission to record.
2. Choose a writable **Output Directory** with enough free space. Enable **Record video** and optionally **Record danmaku**. For a first test, choose **Upload to → Do not upload**.
3. To save a new file every half hour, set **Segment length (seconds)** to `1800`. Set a monitoring window in **Scheduling & Config** if needed. Schedules use local time.
4. Save and enable the task. Select **Start Engine**. Studio waits until the room is live. Check the session and segment timers on Home, then open the task folder to confirm that Studio is writing the recording.

![Recording tasks with room and task states](screenshots/v1.1/en-tasks.png)

**For original quality on Bilibili**, sign in under **Upload Accounts**, set your default account and verify the login. Under **System Settings → General and Appearance**, turn on **Use the default Bilibili account for live-stream quality**. Save and restart the engine. Actual quality depends on the room and account.

## Check the recording status

- Room status describes the stream. Task status describes what Studio is doing. The session timer keeps counting when Studio starts a new segment and resets the segment timer.
- Set **Wait after stream ends (minutes)** for brief interruptions. With a 15-minute wait, a stream that returns after five minutes stays in the same session. Missing footage cannot be recovered, and a longer wait delays final processing.
- In Recording History, search by creator or date, check the number of segments and open the output folder. Turn off **Clean files after processing** to keep the originals.

## Render danmaku

Open **Danmaku Rendering**. Try **80% opacity, 100% font size and One third**. A lower opacity makes the text more transparent. Placement limits the part of the screen used for comments. Density adjusts spacing between rows. Check both preview backgrounds.

- To render automatically, enable chat capture and **Render danmaku version after recording**.
- Use **Render Center** to check progress. Keep the original and its matching ASS file to render again with different settings.

## Publish a multipart replay to Bilibili

For example, a two-hour stream with 1,800-second segments can produce four parts. To keep the original files locally and publish only the danmaku version, follow these steps.

1. Authorize Bilibili under **Upload Accounts** and verify the login. Choose Bilibili in the recording task and check the account, category, title and tags.
2. Enable video, danmaku capture and automatic rendering. Enable danmaku uploads and turn off source uploads. If you select both versions, each has a separate submission.
3. Save the task. Later eligible segments from the same session are added to the corresponding submission. Bilibili submissions become public after review, so make sure you have permission to publish the replay. The number of files can vary with stream duration, interruptions and short final segments. Check the minimum length setting if the last part is missing.
4. Check automatic jobs in **Upload Center**. To pick files manually, use **Select videos** in Recording History. Check existing uploads before submitting the same files again.

Editing is optional. A full replay can go straight to the upload queue.

## Edit and caption a replay

![Text, overlays, video and audio tracks in the Video Editor](screenshots/v1.1/en-workbench.png)

### Trim the wait before a stream starts

These steps apply to **1.1 build 45**. A [one-page illustrated guide](screenshots/v1.1/zh-quick-edit.png) is also available in Chinese.

1. **Open a replay.** In Render Center, select **Edit** next to a finished video. Video Editor creates a project with the video on the main track and keeps your previous project. To choose a segment or the original recording, select **Edit clips** in Recording History.
2. **Find the first frame to keep.** Press `J` or click the blue time below the preview. Enter a time such as `01:23:45` and press Enter. Space plays or pauses. The left and right arrows step one frame at a time.
3. **Trim the start.** Select the clip on the main track. Drag its left edge to the playhead or press `Q`. The main track closes the gap. If you remove the first two seconds, the project now starts at the original two-second mark and keeps the ending.
4. **Trim the end.** Move to the desired end, then drag the right edge to the playhead or press `W`. Press `S` to split a clip or `Ctrl+Z` to undo.
5. **Save a separate file.** Choose **Export video**, check the destination and select **Start export**. Open **Exports** to preview the result or open its folder. Your original stays intact.

For local media, select **Import** or drop files into Video Editor to place them directly on the timeline. To keep files in the bin for later, right-click **Import** and select **Import to bin only**. Double-click a file already in the bin to add it to the timeline.

**For advanced editing**, choose **Advanced → Copy timeline**. Allow disk space for the copy. On an empty timeline in the advanced editor, your first import places video and audio on separate tracks. Later imports stay in the bin so you can choose where to place them.

### Add captions

1. Open **Captions** to transcribe the timeline, or right-click an audible clip and select **Transcribe clip**. Whisper Tiny is built in. Try FunASR for Mandarin, Faster-Whisper for multilingual audio or WhisperX for Mandarin alignment.
2. Studio automatically divides audio longer than 15 minutes into sections. It reads up to six extra seconds on each side of a boundary and joins the results on the original timeline. The source video stays intact.
3. Select a timecode to seek and use the speaker button to hear a line. Edit the text or open **Edit SRT** to change timing. Add captions to the timeline or export the SRT before closing.

**Resume a run** by returning to the same project, range, audio tracks and recognition settings. Select **Resume**. Studio keeps up to eight incomplete runs locally for seven days. If progress is available only on the current page, keep it open.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| No recording | Engine, task switch, schedule, live status, folder permissions and free space |
| No captions | Muted tracks or clips, solo mode and language settings |
| No rendered video | Chat capture, the rendering switch and errors in Render Center |
| No upload | Authorization, selected version, minimum duration, queue and platform quota |

When reporting an [issue](https://github.com/jiabenguiyin/DMRStudio/issues), include your build number, reproduction steps and redacted diagnostics. Keep cookies, QR codes and credentials private.

[Platform support](platforms.en.md) · [YAML and configuration migration](yaml-configuration.en.md)
