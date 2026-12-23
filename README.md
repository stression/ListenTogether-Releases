![ListenTogether 2 for Windows • One queue. Up to ten listeners.](media/listentogether.png)

<p align="center"><strong><a href="https://github.com/stression/ListenTogether-Releases/releases/download/v2.0.0-alpha.1/ListenTogether2-setup-2.0.0-alpha.1.exe">Download for Windows</a></strong> &nbsp; · &nbsp; <a href="https://github.com/stression/ListenTogether-Releases/releases/download/v2.0.0-alpha.1/ListenTogether2-portable-2.0.0-alpha.1.zip">Portable ZIP</a> &nbsp; · &nbsp; <a href="docs/releases/v2.0.0-alpha.1.md">Release notes</a> &nbsp; · &nbsp; <a href="https://github.com/stression/ListenTogether-Releases/releases/download/v2.0.0-alpha.1/ListenTogether2-2.0.0-alpha.1-source.zip">Rust source</a></p>

**ListenTogether 2** is a native YouTube Music player for Windows. Start a Jam with a playlist, let friends take turns picking songs, then save the night’s queue as a playlist you can play again.

**[2.0.0-alpha.1 prerelease](https://github.com/stression/ListenTogether-Releases/releases/tag/v2.0.0-alpha.1)** · Windows 10 or 11 (64-bit) · Free and open source

Prefer the stable Electron app? [Download 0.2.2](https://github.com/stression/ListenTogether-Releases/releases/tag/v0.2.2).

[Start a Jam](#start-a-jam) · [Explore the player](#explore-the-player) · [Moving from Electron](#moving-from-electron) · [Privacy](#privacy)

## Get started

| Choose a download | How to run it |
| --- | --- |
| [Windows installer](https://github.com/stression/ListenTogether-Releases/releases/download/v2.0.0-alpha.1/ListenTogether2-setup-2.0.0-alpha.1.exe) | Run the EXE for Start menu access and Jam links that open in the app. No administrator rights required. |
| [Portable ZIP](https://github.com/stression/ListenTogether-Releases/releases/download/v2.0.0-alpha.1/ListenTogether2-portable-2.0.0-alpha.1.zip) | Extract the whole folder and run `ListenTogether2.exe`. Your data stays in the adjacent `data` folder. |

Sign in with your Google account to load your YouTube Music library. The alpha is unsigned, so Windows may show a SmartScreen warning. You can compare your file’s SHA-256 hash with `SHA256SUMS.txt` under [release assets](https://github.com/stression/ListenTogether-Releases/releases/tag/v2.0.0-alpha.1). Check [Releases](https://github.com/stression/ListenTogether-Releases/releases/) for updates. This build doesn’t update automatically.

## Start a Jam

1. **Pick the first songs.** Start a Jam from a playlist and share the invite link or six-character code. Everyone needs the same alpha version.
2. **Pass the controls around.** Up to ten people can add, move or remove songs, pause playback and skip tracks. Chat and react with emoji as you listen. The host can remove a participant.
3. **Keep listening.** The next track starts for everyone, whoever added it. The Jam continues if the host leaves. Save the Jam history as a playlist before you go.

Each person streams the music directly from YouTube Music. The Jam relay coordinates playback and carries the queue, names, chat and reactions.

## Explore the player

**Find your way around** &nbsp; <kbd>Ctrl+B</kbd> opens the menu · <kbd>Ctrl+K</kbd> finds songs, pages and settings · <kbd>Ctrl+P</kbd> manages playlists

### Friends and listening history

- **Listen Along** with a friend, see what they’re playing or invite them to a Jam.
- Find friends by username, accept requests and catch up through profiles, posts, comments, reactions and the activity feed.
- See your listening stats and time spent together. Choose which friends can see your activity and stats.

### Library and discovery

- Browse Home, Explore, artists, albums and your library. Use song recognition to identify music you hear.
- Pin playlists, import or export them, and copy playlists from Spotify with optional syncing.
- Download songs or keep playlists available offline. Downloads are off by default.

### Sound and playback

- Listen to an album gaplessly or crossfade between tracks. Adjust the fade length and style, skip silence or turn on smart shuffle.
- Balance quiet and loud tracks with volume normalization. Tune the 10-band equalizer, stereo settings and reverb.
- Slow a song down without changing its pitch, transpose it, or loop a section with A–B repeat from the seek bar.
- Resume your queue, set a sleep timer or play through AirPlay and Chromecast speakers.

### Lyrics and desktop controls

- Follow line or word timing when available. Choose among LRCLib, Unison, YouTube Music and NetEase, adjust timing and text size, or translate and romanize lyrics.
- Paste or import missing lyrics. Keep desktop lyrics and the mini player above other windows.
- Arrange home widgets for friends, recent plays, stats and more. Show a clock, use album art as wallpaper or pick your own picture.
- Watch the visualizer, use Windows media controls and media keys, or close the player to the system tray.

### Optional connections

- **Discord** shows what you’re playing. **ListenBrainz** records plays on your profile and skips private listening.
- **Music assistant** lets you ask for recommendations, play suggestions and arrange pasted lyrics into lines. Connect Claude, OpenAI, Gemini or OpenRouter with your own key, or use a local model. The assistant is off by default.

## Moving from Electron

Version 2 runs alongside 0.2.2. The Rust player streams directly without a browser playing in the background. The project reports about **120 MB of memory during playback**, down from about **650 MB** in 0.2.2. Usage varies by PC.

Close the old app, then open **Settings → Import from the old ListenTogether**. Review the items found on this PC and choose what to copy. Your original data stays in place.

| Bring across | Set up again |
| --- | --- |
| Settings, widget layout, clock, wallpaper style and listening stats | Google sign-in, username, friends, Jam presets and any custom wallpaper image |

Old posts and cached lyrics stay behind. Version 2 and 0.2.2 cannot join each other’s Jams.

## Privacy

ListenTogether has no analytics or separate account signup. Listening history stays on your PC. Friends you authorize receive a summary.

<details>
<summary><strong>What leaves my PC?</strong></summary>

- **Jams** use a temporary relay. It keeps no room history after the Jam ends.
- **Friends** exchange encrypted messages over public Nostr relays. Your name claim is public. Username discovery also publishes your username and display name when enabled.
- **Optional services** receive the data they need. ListenBrainz profiles are public by default. The assistant sends requests to your chosen provider and can include listening context with permission. Private plays and listening companions stay out of that context.
- **Credentials** for Google and connected services use the Windows credential store. See `PRIVACY.md` in the [source archive](https://github.com/stression/ListenTogether-Releases/releases/download/v2.0.0-alpha.1/ListenTogether2-2.0.0-alpha.1-source.zip) for details.

</details>

## Help test the alpha

Especially useful tests include Jams across different households, high display scaling, AirPlay, Chromecast and Spotify transfers. If something breaks, include your Windows version, app version, steps and what happened. **Settings → Open log folder** contains `ytm-rs.log`. Share it privately because it can include song names.

## Contributors

[**@stression**](https://github.com/stression) leads ListenTogether and directs its design, testing, and releases.

Two AI coding assistants helped build the app.

- **Claude (Anthropic)** helped build the original desktop app and design its glass interface.
- **ChatGPT / Codex (OpenAI)** helped develop customizable widgets, fix playback and Jam issues, and set up the Windows installer and automatic updates.

---

[All releases](https://github.com/stression/ListenTogether-Releases/releases/) · [Complete source and build instructions](https://github.com/stression/ListenTogether-Releases/releases/download/v2.0.0-alpha.1/ListenTogether2-2.0.0-alpha.1-source.zip) · Built on [ytm-rs](https://github.com/grapedjuice/ytm-rs) · GPL-3.0

ListenTogether is an independent project unaffiliated with YouTube or Google.
