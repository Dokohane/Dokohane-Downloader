<p align="center"><img src="Banner.png" width="100%" alt="Dokohane Downloader — Your videos, at your own pace."></p>

<h1 align="center">Dokohane Downloader</h1>
<p align="center">Save one video, choose a few episodes or pick up a playlist where you left off.<br>Choose the format, the subtitle languages and the folder. The downloader checks each file before marking it complete.</p>

<p align="center">
  <a href="https://github.com/Dokohane/Dokohane-Downloader/releases/download/v2.0.4/Dokohane-Downloader-2.0.4-Setup.exe"><img alt="Download Windows x64 installer" src="https://img.shields.io/badge/Windows_x64-Download_Setup-FFB466?style=for-the-badge&labelColor=35231F"></a>
  <a href="https://github.com/Dokohane/Dokohane-Downloader/releases/download/v2.0.4/Dokohane-Downloader-2.0.4-Portable.zip"><img alt="Download portable ZIP" src="https://img.shields.io/badge/Portable-Download_ZIP-8CDEBC?style=for-the-badge&labelColor=23332F"></a>
</p>
<p align="center"><a href="https://github.com/Dokohane/Dokohane-Downloader/releases/tag/v2.0.4">2.0.4 Public Beta</a> · <a href="https://github.com/Dokohane/Dokohane-Downloader/releases/download/v2.0.4/SHA256SUMS.txt">SHA-256 checksums</a> · <a href="COMPATIBILITY.md">Site compatibility</a> · <a href="https://github.com/Dokohane/Dokohane-Downloader/issues">Report an issue</a> · <a href="https://discord.gg/RbEKqVydrF">Discord support</a></p>

## Get started

1. **Choose one download.** [Setup](<https://github.com/Dokohane/Dokohane-Downloader/releases/download/v2.0.4/Dokohane-Downloader-2.0.4-Setup.exe>) is the easiest choice for a personal PC. For the [portable edition](<https://github.com/Dokohane/Dokohane-Downloader/releases/download/v2.0.4/Dokohane-Downloader-2.0.4-Portable.zip>), extract the entire ZIP into a writable folder and open `Dokohane Downloader.exe`.
2. **Stay online for the first launch.** The app downloads its media tools from GitHub. Watch **Activity log** for progress. Once the status reads **Ready**, choose a destination under **Save to**.
3. **Paste a link.** Select **MP4** or **MP3** and click **Direct** for a single item. For a playlist or channel, click **Scan**, review **Selection**, then choose **Download selection**.

> Use the Windows files under **Releases**. GitHub’s **Code → Download ZIP** contains this guide and its images. The application source is private.

![Download page with a sample playlist, MP4 selected and a custom folder](Download.png)

## Choose what to keep

| Goal | Where to go |
|---|---|
| Save an audio track | Choose **MP3** or **More formats → Audio M4A**. Audio mode skips subtitles. |
| Keep a single video file | Use **MP4** and leave subtitle languages empty, or choose **Embed in video** for selectable tracks. MKV and WebM are also available. |
| Make captions visible in every player | Choose **Burn in**. This re-encodes the video and permanently places text in the picture. |
| Keep subtitle files for editing | Choose **Separate files** or **Both**. Manual tracks take priority when automatic captions are allowed. |
| Filter a long list | Set include and exclude terms before scanning. Check titles, IDs and languages in **Selection**. Export a CSV or bring one back later. |
| Organize a season | Open **Series**, choose the episodes and review the file names. You can create one folder for the season. |
| Continue tomorrow | Choose **Stop & save**, then **Resume** on the next launch. **Discard queue** clears the queue and keeps completed files. |
| Inspect an existing collection | Open **Queue tools → Check folder**. Follow the live counters and inspect failed files before retrying. |

<details>
<summary><b>View the selection table and season reader</b></summary>

The examples below use fictional titles. The selection table shows which items match the filters and which subtitle tracks were found.

![Example selection with English and Japanese captions](Selection.png)

The season reader supports Anime-Sama season pages with the Ansembed player. It requires the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). Check episode order and language before sending items to Selection.

![Six fictional episodes ready for review in Series](Series.png)
</details>

## Where does it work?

[See the full table of 105 domains](COMPATIBILITY.md) or click **Compatibility** beside **Video source**. A scan checks whether the app can read a listing. File tests separately check whether a sample could be saved and decoded. In this snapshot, 25 domains passed complete samples in both MP4 and MP3.

| Sample | What worked | Limitation |
|---|---|---|
| YouTube | Single video, playlist, channel, MP4 and MP3 | A channel’s Videos tab may omit other tabs. Some pages require sign-in. |
| VK Video | Single video, playlist, MP4 and MP3 | One playlist failed and the tested channel did not load. |
| Instagram | Reel with sound, MP4 and MP3 | Another Reel was silent. Full profile support is unconfirmed. |
| TikTok | Single video, profile, MP4 and MP3 | The test collection returned no items. |
| Twitch | Replay, collection and creator scans | File tests covered short excerpts only. |

Results vary by link, region, account and site changes. Only save media you have permission to download. The app does not include a VPN or remove access restrictions.

**Missing a site?** [Request support for it](https://github.com/Dokohane/Dokohane-Downloader/issues/new?template=feature_request.md) with the site name and a public example link. I’ll take a look and see what I can add. **The downloader can’t bypass paywalls.**

## Common questions

**How do updates work?**  
Each launch checks stable releases of [yt-dlp](https://github.com/yt-dlp/yt-dlp), [Deno](https://github.com/denoland/deno) and [FFmpeg for Windows by Gyan](https://github.com/GyanD/codexffmpeg). Downloads are checked against the publisher’s GitHub SHA-256 digest and expected version before replacement. Existing working copies stay in place if a check fails. The application itself is updated separately through **About → Install update** with a newer signed portable ZIP.

**Why is the first launch slower?**  
The Windows packages are about 25 MB each. The media tools download separately on first use and require additional disk space. If setup is interrupted, reopen the app with internet access and check **Activity log**. If your Windows profile has no Downloads folder, choose an existing folder with **Browse**.

**Why is verification still running after the transfer?**  
The downloader decodes the video and primary audio to check the file. The activity log separates transfer, finalization and verification times. The optional shutdown countdown only starts after a successful queue.

**Why can’t I see embedded captions?**  
Select the subtitle track in your video player. To make captions permanent, choose **Burn in** before downloading. A language must be available on the source. Text already printed in the picture cannot be switched off.

**Do I need an account?**  
Public links start without cookies. Optional cookie files are sensitive account credentials. Never share them. If a site asks for verification, follow its instructions and respect access limits.

**Where are my settings?**  
Portable mode keeps a private `Data` folder next to the executable. Setup uses your Windows local application data. Share the original release files only. Keep working folders, logs, history, private links and cookies out of public issues.

## Feedback and support

**Need help or want to share feedback?** [Join The Dokohane Inn on Discord](https://discord.gg/RbEKqVydrF). Once you have access as a **Traveler**, open [🐛 support-and-feedback](https://discord.com/channels/1576447234764054588/1582690635130077204) under **The Keeper’s Workshop**. You can ask questions, report bugs, suggest features, request a website or share artwork. Choose a tag and start one post per topic.

For website requests, include a public example link. For troubleshooting, leave cookies, personal paths and private links out of screenshots and logs.

**Prefer GitHub?**

[Report a bug](https://github.com/Dokohane/Dokohane-Downloader/issues/new?template=bug_report.md) with your app version, Windows version, selected format and steps to reproduce. Remove private details from any screenshots or log excerpts.

**A note on the artwork.** I’m not a graphic designer, so I used AI to create the illustrations you see in the app and on this page. If you’re an artist and feel like volunteering your own take on the raccoon or the scenery, I’d love to see it! [Send it to me on Discord](https://discord.gg/RbEKqVydrF).

**Dokohane Downloader is free.** I put a lot of time and some of my own money into building it. If you enjoy using it and want to support my work, you can buy me a coffee using the button below. It’s entirely optional, and I appreciate it! ☕

<p align="center">
<a href="https://discord.gg/RbEKqVydrF"><img alt="Join the Discord community" src="https://img.shields.io/badge/Join_Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>
<a href="https://buymeacoffee.com/dokohane"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy_me_a_coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=161616"></a>
</p>

[Release notes](CHANGELOG.md) · [Third-party notices](THIRD_PARTY.md) · Developed by Dokohane with help from Codex.
