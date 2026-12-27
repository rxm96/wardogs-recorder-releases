<p align="center"><img src="banner.png" alt="Wardogs Recorder: records your matches, finds your kills"></p>

<p align="center">A Windows app that records your Wardogs matches through OBS and finds your kills, without touching the game.</p>

<p align="center"><a href="https://github.com/rxm96/wardogs-recorder-releases/releases/download/v1.7.0/Wardogs-Recorder_1.7.0_x64-setup.exe"><img height="44" alt="Download Wardogs Recorder 1.7.0" src="https://img.shields.io/badge/Download-1.7.0-d1a23a?style=for-the-badge&labelColor=2b2b2b"></a></p>

<p align="center">
  <a href="https://github.com/rxm96/wardogs-recorder-releases/releases/tag/v1.7.0">What's new</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="https://github.com/rxm96/wardogs-recorder-releases/issues/new/choose">Report a problem</a>
</p>

<p align="center">
  <img alt="Windows 11" src="https://img.shields.io/badge/Windows-11-2b2b2b">
  <img alt="OBS 30.2 or newer" src="https://img.shields.io/badge/OBS-30.2%2B-2b2b2b">
  <img alt="The app is in English and German" src="https://img.shields.io/badge/app-English%20%7C%20Deutsch-2b2b2b">
</p>

## While you play

- **Auto-record.** Switch it on and every match gets its own file, with the map noted. The
  firing range and a server that is only being seeded are not recorded.
- **Live kills.** Each kill goes into a kill list and, as a chapter marker, into the recording.
- **A page for your second monitor.** Kills, deaths and money on one scoreboard, with a feed of
  what happened below it.

<p align="center"><img src="screenshots/record.png" width="900" alt="The Record page: a scoreboard of kills, deaths and money above the live feed"></p>
<p align="center"><sub>The screenshots show sample data.</sub></p>

## After the match

- **Event details.** Kind and amount of each kill, assists, cash, profit, lives and deaths,
  read from the HUD. A number is shown only when something bears it out.
- **Player.** Jump from kill to kill, life by life, and trim and export a clip.
- **Highlights.** Multikills, special kills and destroyed vehicles, drills and radars as cards,
  day by day.
- **Stats.** Your records for a life, a match and an evening, and totals over all your
  recordings.
- **Opponents' names** (experimental). Whom each kill hit, read from the kill feed.

<p align="center"><img src="screenshots/highlights.png" width="900" alt="The Highlights page: the best moments of each day as cards"></p>

## Share it

- **Clips.** Play, rename, copy, or drag them into Discord.
- **Evening reel.** An evening's best streaks and long shots in about a minute, with a title, an
  end card and the money you made.
- **Shorts.** Vertical videos of up to 60 seconds, cut to the beat of your own music, the first
  kill on the drop, with your own line of text. The app ships no music: check each track's
  licence before you post.
- **Shorts with AI** (off by default). An AI app on your PC that supports MCP, such as Claude,
  looks through your recordings and makes shorts with you, also while the recorder is closed.
  Shorts are made only while the game is closed and OBS isn't recording. It deletes and
  publishes nothing; see [Privacy](#privacy) for what it reads.

<p align="center"><img src="screenshots/studio.png" width="900" alt="The Studio: an evening's moments as upright cards, ready to make into shorts"></p>

## Hands off the game

**Wardogs runs anti-cheat, so this app stays outside the game.**

- **No access to the game process.** No memory reading, no DLL injection, no hooks, no
  changes to game files.
- **No input.** The app sends no keyboard or mouse input to the game or the desktop. The pilot
  keys (which keys you press while flying a helicopter, shown in the recording) are read by
  OBS's input-overlay plugin, never by the app.
- **No overlay.** Nothing is drawn over the game on your screen; the pilot keys appear only in
  what OBS records.
- **Pictures from OBS only.** Every picture the app looks at comes from OBS, the way a
  streaming tool gets it.

## Install

1. Download [Wardogs-Recorder_1.7.0_x64-setup.exe](https://github.com/rxm96/wardogs-recorder-releases/releases/download/v1.7.0/Wardogs-Recorder_1.7.0_x64-setup.exe).
   - SHA-256: `33fc59517df844b83303dcdd44d11b729f51ace3d7038f9c6c5c14355db4f06e`
   - [VirusTotal scan](https://www.virustotal.com/gui/file/33fc59517df844b83303dcdd44d11b729f51ace3d7038f9c6c5c14355db4f06e)
2. Run it. Windows may show "Windows protected your PC": click **More info**, then **Run
   anyway**. The installer is not code-signed, so Windows doesn't know its publisher; the
   SHA-256 and the VirusTotal scan above are of exactly this file. Unsigned installers are
   often flagged by one or two heuristic engines on VirusTotal.
3. On the first start a setup guide opens. Press **Let's go**: it connects the app to OBS, adds
   the game and sets how OBS records. If you already use OBS, it asks before it changes your scenes
   or recording settings. If OBS isn't installed yet, it takes you to the download.

The app installs for your Windows user and needs no administrator rights. From then on it
updates itself: it looks for a new version a minute after start and every six hours,
downloads it while you don't play, and installs it when you click.

This repository holds the releases; the source is private. Every version:
[releases](https://github.com/rxm96/wardogs-recorder-releases/releases).

## Requirements

- Windows 11. Windows 10 should work but has not been tried.
- [OBS Studio](https://obsproject.com) 30.2 or newer. The setup guide turns on its
  WebSocket server for you.
- For chapter markers: the recording format Hybrid MP4 in OBS. The setup guide sets it; without
  it the kill list is still written.
- The game in 16:9 at 1920×1080, or at 2560×1440 fitted into a 1920×1080 canvas in OBS. Other
  sizes are untested: kills may be missed and the HUD may go unread.
- Wardogs in English or German.
- Windows text recognition for English or German, which comes with an English or German
  language in Windows (Settings → Time & language → Language & region). It reads the HUD.
- For pilot keys (optional): OBS 33 or newer with the input-overlay plugin.

<details>
<summary><b>What it changes in OBS</b></summary>

Only what you ask for, in the setup guide, in Settings or on the Record page:

- its WebSocket server, turned on by the guide, and its first-start assistant, skipped if OBS never
  ran before;
- a game capture source named "Wardogs", if OBS has no game capture yet
  (added without asking only to an OBS nobody has set up);
- the recordings folder, resolution, quality, bitrate, codec and the format Hybrid MP4; a
  fixed bitrate also sets the streaming encoder and bitrate;
- the encoder, if you take the offer to record with your graphics card instead of the processor;
- the size of the game source, if you have it fitted into the canvas;
- with pilot keys on, an input-overlay source named "Pilot keys";
- chapter markers in the recordings, one per kill.

It starts OBS hidden when it needs it, closes the OBS it started when it quits, and restarts
OBS when a recording stands still.

</details>

<details>
<summary><b>Uninstall</b></summary>

Windows Settings → Apps → Installed apps → Wardogs Recorder → Uninstall. The uninstaller
removes the app and its start-with-Windows entry, and offers to delete its data (settings,
thumbnails, the log) in `%APPDATA%\com.wardogs.recorder` and
`%LOCALAPPDATA%\com.wardogs.recorder`. What stays:

- your recordings and clips, and the hidden `.wardogs` folders beside the recordings (kill
  lists and event details);
- in OBS, the sources the app added and the settings it changed. Remove the "Wardogs" and
  "Pilot keys" sources there if you no longer want them.

</details>

## Privacy

- No telemetry, no account, no analytics.
- Unless you turn on "Shorts with AI", nothing leaves your PC but the update check: the app
  asks this repository on GitHub for `latest.json` a minute after start and every six hours,
  and downloads the installer from here when there is a new version. GitHub sees your IP
  address, as with any download.
- Your recordings and what the app reads from them, the opponents' names from the kill feed
  included, stay on your PC.
- "Shorts with AI" (Settings → App, off by default) lets AI apps on your PC, such as Claude,
  read them: what the AI reads, opponents' names and stills of your shorts included,
  goes to its maker.
- A report reaches anyone only if you paste it somewhere yourself.

## Report a problem

Open an issue here: [new issue](https://github.com/rxm96/wardogs-recorder-releases/issues/new/choose). In the app, Settings → **Copy
diagnostics** (in German: Einstellungen → Diagnose kopieren) copies its version, what OBS said,
your settings without the OBS password, and the end of its log; paste that into the issue.
Look it over first: it names your folders.

## Disclaimer

Wardogs Recorder is provided as is, without warranty of any kind. It is not affiliated with or
endorsed by the makers of Wardogs or the OBS Project.

<details>
<summary><b>Licences</b></summary>

The installer carries FFmpeg and FFprobe (GPL v3, the "essentials" build from gyan.dev), the
fonts Inter, Barlow and Barlow Semi Condensed (SIL Open Font License), and the open-source
Rust crates and npm packages the app is built from (MIT, Apache-2.0 and others). Their licences are in
THIRD-PARTY-NOTICES.txt in the installation folder and under "Third-party licences" in the
app's Settings. FFmpeg's source, `ffmpeg-9.0.2.tar.xz`, is attached to every
release; the notices also hold a written offer of the complete source of the FFmpeg build.

</details>
