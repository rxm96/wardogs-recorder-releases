<p align="center"><img src="banner.png" alt="Wardogs Recorder: records your matches, finds your kills"></p>

# Wardogs Recorder

Wardogs Recorder is a Windows app for the PC shooter Wardogs. While OBS Studio records your
matches, it finds every kill on its own and keeps it as a kill list and as a chapter marker in
the recording. Afterwards it reads what the HUD said about each kill (kind and amount, assists,
lives, deaths), shows it all in a player built around kills, and cuts clips, highlights and an
evening reel. With auto-record on, every match gets its own file.

This repository holds the releases; the source is private.

## Download

**Latest: 1.6.0**

- [Wardogs-Recorder_1.6.0_x64-setup.exe](https://github.com/rxm96/wardogs-recorder-releases/releases/download/v1.6.0/Wardogs-Recorder_1.6.0_x64-setup.exe)
- SHA-256: `748e28c2a6982a5970de995ef3feca7a9ac2896af62378f75b9609e1b434cda7`
- [VirusTotal scan](https://www.virustotal.com/gui/file/748e28c2a6982a5970de995ef3feca7a9ac2896af62378f75b9609e1b434cda7)

Every version: [releases](https://github.com/rxm96/wardogs-recorder-releases/releases).

## Requirements

- Windows 11. Windows 10 should work but has not been tried.
- [OBS Studio](https://obsproject.com) 30.2 or newer with its WebSocket server turned on
  (Tools → WebSocket Server Settings).
- For chapter markers: the recording format Hybrid MP4 in OBS. The setup guide sets it; without
  it the kill list is still written.
- The game in 16:9 at 1920×1080, or at 2560×1440 fitted into a 1920×1080 canvas in OBS. Other
  sizes are untested: kills may be missed and the HUD may go unread.
- Wardogs in English or German.
- Windows text recognition for English or German, which comes with an English or German
  language in Windows (Settings → Time & language → Language & region). It reads the HUD.
- For pilot keys (optional): OBS 33 or newer with the input-overlay plugin.

## Hands off the game

Wardogs runs anti-cheat, and this app is built to give it nothing to object to:

- **No access to the game process.** No memory reading, no DLL injection, no hooks, no
  changes to game files.
- **No input.** The app sends no keyboard or mouse input to the game or the desktop. The pilot
  keys are read by OBS's input-overlay plugin, never by the app.
- **No overlay.** Nothing is drawn over the game on your screen; the pilot keys appear only in
  what OBS records.
- **Pictures from OBS only.** Every picture the app looks at comes from OBS, the way a
  streaming tool gets it.

## Install

1. Download the installer above.
2. Run it. Windows may show "Windows protected your PC": click **More info**, then **Run
   anyway**. The installer is not code-signed, so Windows doesn't know its publisher; the
   SHA-256 and the VirusTotal scan above are of exactly this file. Unsigned installers are
   often flagged by one or two heuristic engines on VirusTotal.
3. On the first start a setup guide opens. It connects to OBS (port and password come from
   OBS's own WebSocket settings), picks or adds the source that captures the game, and sets the
   recording format.

The app installs for your Windows user and needs no administrator rights. From then on it
updates itself: it looks for a new version a minute after start and every six hours,
downloads it while you don't play, and installs it when you click.

## What it changes in OBS

Only what the setup guide and Settings show, when you ask for it:

- a game capture source named "Wardogs", if you let the guide add one;
- the recordings folder, quality, bitrate, codec and the format Hybrid MP4;
- with pilot keys on, an input-overlay source named "Pilot keys";
- chapter markers in the recordings, one per kill.

It starts OBS hidden when it needs it, closes the OBS it started when it quits, and restarts
OBS when a recording stands still.

## Uninstall

Windows Settings → Apps → Installed apps → Wardogs Recorder → Uninstall. The uninstaller
removes the app and its start-with-Windows entry, and offers to delete its data (settings,
thumbnails, the log) in `%APPDATA%\com.wardogs.recorder` and
`%LOCALAPPDATA%\com.wardogs.recorder`. What stays:

- your recordings and clips, and the hidden `.wardogs` folders beside the recordings (kill
  lists and event details);
- in OBS, the sources the app added and the settings it changed. Remove the "Wardogs" and
  "Pilot keys" sources there if you no longer want them.

## Privacy

Unless you turn on "Shorts with AI", nothing leaves your PC but the update check: the app asks this repository on GitHub for
`latest.json` a minute after start and every six hours, and downloads the installer from here
when there is a new version. GitHub sees your IP address, as with any download. There is no
telemetry, no account and no analytics. Your recordings and what the app reads from them, the
opponents' names from the kill feed included, stay on your PC. "Shorts with AI" (Settings →
App, off by default) lets AI apps on your PC, such as Claude, read them: what the AI reads,
opponents' names and stills of your shorts included, goes to its maker. A report reaches anyone only if
you paste it somewhere yourself.

## Report a problem

Open an issue here: [new issue](https://github.com/rxm96/wardogs-recorder-releases/issues/new/choose). In the app, Settings → **Copy
diagnostics** (in German: Einstellungen → Diagnose kopieren) copies its version, what OBS said,
your settings without the OBS password, and the end of its log; paste that into the issue.
Look it over first: it names your folders.

## Disclaimer

Wardogs Recorder is provided as is, without warranty of any kind. It is not affiliated with or
endorsed by the makers of Wardogs or the OBS Project.

## Licences

The installer carries FFmpeg and FFprobe (GPL v3, the "essentials" build from gyan.dev), the
fonts Inter, Barlow and Barlow Semi Condensed (SIL Open Font License), and the open-source
Rust crates and npm packages the app is built from (MIT, Apache-2.0 and others). Their licences are in
THIRD-PARTY-NOTICES.txt in the installation folder and under "Third-party licences" in the
app's Settings. FFmpeg's source, `ffmpeg-9.0.2.tar.xz`, is attached to every
release; the notices also hold a written offer of the complete source of the FFmpeg build.
