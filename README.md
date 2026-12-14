<p align="center">
  <img src="assets/hero.gif" alt="Glyph Lyrics: the tagline sung word by word under the app's name, over a dot seek bar" width="100%">
</p>

<p align="center">
  <a href="https://github.com/pauwma/glyph-lyrics/releases"><img src="assets/download.png" alt="Download the APK" width="252"></a>
</p>

<p align="center">
  <a href="#install">Install</a> &nbsp;·&nbsp; <a href="#looks">Looks</a> &nbsp;·&nbsp; <a href="#on-the-glyph-matrix">Glyph Matrix</a> &nbsp;·&nbsp; <a href="CHANGELOG.md">Changelog</a> &nbsp;·&nbsp; <a href="PRIVACY.md">Privacy</a> &nbsp;·&nbsp; <a href="#removal-requests">Removal requests</a>
</p>

<br>

Glyph Lyrics shows synced lyrics for the song playing on your phone, in full screen. It follows the music app you choose, highlights the line being sung and, when the lyrics carry word timing, the word too. Tap any line to jump there.

<p align="center">
  <img src="assets/screens.png" alt="Three screens of Glyph Lyrics: Wipe and lift, Dots, and Interlude dots" width="100%">
</p>

## What it does

<p align="center">
  <img src="assets/features.png" alt="Six features: follows your music, line and word timing, a seek bar that knows the song, works offline, your own .lrc files, and a timing offset" width="100%">
</p>

<details>
<summary>The same, as text</summary>

- **Follows your music.** Pick your music apps in Settings, Music apps. When a new one starts playing, the app offers to add it.
- **Line and word timing.** The line lights up and each word wipes in as it is sung. Tap any line to jump there.
- **Knows the song.** Tall marks on the seek bar show where each part starts. Drag it and it snaps to them.
- **Works offline.** The lyrics of up to 200 recent songs stay on your phone.
- **Your own .lrc files.** Use a folder of your own files, on their own or before LRCLIB.
- **Timing offset.** Nudge a song earlier or later when its lyrics run out of step.

</details>

<p align="center">
  <img src="assets/seek.gif" alt="The seek bar dragged to the start of the next part, where the lyrics jump to its first line" width="100%">
</p>

## Looks

| Setting | Choices |
|---|---|
| **Style** | Wipe and lift, or Stage |
| **Font** | NType 82 or NDot 55 |
| **Text size** | 20 to 56 sp |
| **Effects** | Focus on the current line, word lift, emphasis on held words, interlude dots |

All of them live on the Look page in Settings, with a live preview of each change.

## On the Glyph Matrix

If Glyph Museum is installed on the same phone, Glyph Lyrics can send it the lyrics of the song playing, and its Lyrics theme sings them word by word on the back of the phone. The setting is off by default and appears only when Glyph Museum is installed.

> [!NOTE]
> This needs Glyph Museum 2.5 or later, the first version with the Lyrics theme.

**[How to set it up, step by step →](MATRIX.md)**

While it sends, Glyph Lyrics keeps a notification, and you choose what it shows in Settings, Notification: the line being sung and the next one on a card, the lyrics in a player of their own with a button that pauses the Matrix, or one quiet line. Two quick settings tiles switch the lyrics in the notification and the sending to the Matrix.

<p align="center">
  <img src="assets/whats-new-1.1.png" alt="The Notification page with the Lyrics card and the Player, the Look page, and the two quick settings tiles" width="100%">
</p>

<p align="center">
  <img src="assets/matrix.gif" alt="A Phone (3) and a Phone (4a) Pro singing a lyric line word by word on their Glyph Matrix" width="100%">
</p>

<p align="center"><sub>Rendered with the frames Glyph Museum draws for this line. The song is made up.</sub></p>

## Install

Glyph Lyrics needs Android 14 or newer. It is not on Google Play.

**[Read the install guide](INSTALL.md)**: Obtainium, adb or a browser download, with screenshots.

The quickest way is [Obtainium](https://github.com/ImranR98/Obtainium): open Add app, paste this repository's URL and tap Install. It also offers new releases as updates.

Opening the APK straight from a browser is blocked on many phones: Play Protect blocks apps that ask for notification access when they come from a browser, and offers no Install anyway. The guide explains why and how to get past it.

### Security scans

Every release APK is scanned before it goes up.

| Scanner | 1.1.0 |
|---|---|
| [VirusTotal](https://www.virustotal.com/gui/file/dd088eb81cd8e65bf9e32e5f895ce0cdaaeae8d2d47e31e9de9946e9039339e3) | No engine flags it (0 of 67) |
| [Koodous](https://koodous.com/apks/dd088eb81cd8e65bf9e32e5f895ce0cdaaeae8d2d47e31e9de9946e9039339e3) | Not detected |

SHA-256: `dd088eb81cd8e65bf9e32e5f895ce0cdaaeae8d2d47e31e9de9946e9039339e3`

The app does not check for updates itself. Obtainium does, or install the newer APK over the one you have.

## Lyrics

Lyrics come from [LRCLIB](https://lrclib.net), a community database, or from your own `.lrc` files. The lyrics belong to their authors and publishers. Glyph Lyrics does not own them and grants no rights to them.

## Privacy

No accounts, no analytics, no ads. To find lyrics, the app sends the song's title, artist, album and length to LRCLIB. Everything else stays on your phone. The details are in [PRIVACY.md](PRIVACY.md).

## Removal requests

To ask for something to be removed, ask on X: [@pauwmaa](https://x.com/pauwmaa).

<br>

<p align="center">
  <sub>Made by <a href="https://x.com/pauwmaa">pauwma</a></sub>
</p>
