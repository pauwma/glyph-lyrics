# Installing Glyph Lyrics

Glyph Lyrics is not on Google Play. It needs Android 14 or newer. There are three ways to install it:

| Way | What you need | Updates |
|---|---|---|
| [Obtainium](#1-obtainium-recommended) (recommended) | Your phone | Obtainium offers them |
| [adb](#2-adb-from-a-computer) | A computer and a USB cable or wireless debugging | Install the new APK the same way |
| [Browser download](#3-browser-download) | Your phone, with Play Protect paused while you install | Download the new APK |

After any of them, Glyph Lyrics asks for [notification access](#after-installing-notification-access). That is how it sees which song is playing.

## Why the browser download is blocked

Glyph Lyrics reads the notification of your music app to know the song and where it is. On many phones, Google Play Protect blocks any app that asks for notification access when it comes from a browser, a messaging app or a file manager. The block shows **App blocked to protect your device** and has only an OK button: there is no Install anyway.

<p align="center">
  <img src="assets/install/browser-3-blocked.png" alt="Google Play Protect: App blocked to protect your device. Glyph Lyrics. This app can request access to sensitive data." width="270">
</p>

Obtainium and adb are not blocked. Every release is also scanned by VirusTotal and Koodous; the reports are in the [README](README.md#security-scans).

## 1. Obtainium (recommended)

[Obtainium](https://github.com/ImranR98/Obtainium) installs apps straight from their GitHub releases and tells you when there is a new one.

1. Install Obtainium from its [releases](https://github.com/ImranR98/Obtainium/releases) or from [F-Droid](https://f-droid.org/packages/dev.imranr.obtainium.fdroid/).
2. Open **Add app**, paste `https://github.com/pauwma/glyph-lyrics` and tap **Add**.
3. Tap **Install**, then **Install** again when Android asks.

<p align="center">
  <img src="assets/install/obtainium-1-add-app.png" alt="Obtainium, Add app, with the repository URL pasted" width="200">
  <img src="assets/install/obtainium-2-install.png" alt="Obtainium showing glyph-lyrics by pauwma, Not installed, v1.0.0 Latest, with an Install button" width="200">
  <img src="assets/install/obtainium-3-confirm.png" alt="Android asking Install this app? for Glyph Lyrics" width="200">
</p>

Glyph Lyrics then appears in Obtainium's list, which checks for new releases.

<p align="center">
  <img src="assets/install/obtainium-4-installed.png" alt="Obtainium's Apps list with Glyph Lyrics v1.0.0 by pauwma" width="200">
</p>

## 2. adb from a computer

1. Turn on **USB debugging** (or **Wireless debugging**) in Developer options and connect the phone.
2. Download `glyph-lyrics-X.Y.Z.apk` from [Releases](https://github.com/pauwma/glyph-lyrics/releases) on the computer.
3. Run:

```
adb install glyph-lyrics-X.Y.Z.apk
```

It prints `Success`. To update, run the same command with `-r` and the newer APK.

## 3. Browser download

This works only while Play Protect's app scanning is paused. Pause it, install, and turn it back on.

1. On the phone, open [Releases](https://github.com/pauwma/glyph-lyrics/releases) and tap `glyph-lyrics-X.Y.Z.apk`. The browser warns that the file might be harmful: tap **Download anyway**.
2. Open the Play Store, tap your profile picture, then **Play Protect** and the gear. Turn off **Scan apps with Play Protect** and choose **Pause**. Android asks for your fingerprint or PIN. Paused scanning turns itself on again the next day.
3. Open the downloaded APK and tap **Install**. If Android asks, allow your browser to install apps.
4. Go back to Play Protect's settings and turn **Scan apps with Play Protect** on again.

<p align="center">
  <img src="assets/install/browser-1-download-anyway.png" alt="Brave asking File might be harmful, with Cancel and Download anyway" width="200">
  <img src="assets/install/playprotect-2-pause.png" alt="Play Protect asking Pause app scanning instead?, with Pause, Turn off and Cancel" width="200">
  <img src="assets/install/playprotect-3-paused.png" alt="Play Protect settings with both switches off and the note App scanning is paused. It will automatically turn on again tomorrow." width="200">
</p>

<p align="center">
  <img src="assets/install/browser-2-install.png" alt="Android asking Install this app? for Glyph Lyrics" width="200">
  <img src="assets/install/playprotect-1-settings.png" alt="Play Protect settings with Scan apps with Play Protect switched on again" width="200">
</p>

### One more step: allow restricted settings

An app installed from a browser can't get notification access straight away. The switch reads **Controlled by restricted setting**, and turning it on shows **App was denied access**.

1. Close that message.
2. Open **Settings › Apps › Glyph Lyrics**, tap **⋮** at the top right and choose **Allow restricted settings**. Android asks for your fingerprint or PIN.
3. Go back to notification access and continue [below](#after-installing-notification-access).

<p align="center">
  <img src="assets/install/restricted-1-switch.png" alt="Notification access for Glyph Lyrics, switch greyed out: Controlled by restricted setting" width="200">
  <img src="assets/install/restricted-2-denied.png" alt="Android: App was denied access, with a Close button" width="200">
  <img src="assets/install/restricted-3-menu.png" alt="Glyph Lyrics' App info with the menu open on Allow restricted settings" width="200">
</p>

Obtainium and adb installs skip this step.

## After installing: notification access

The first time you open Glyph Lyrics, it asks for notification access. It reads only your music apps' notifications, never the text of the others.

1. Tap **Allow notification access**.
2. Find **Glyph Lyrics** in the list and turn on **Allow notification access**.
3. Tap **Allow**.

<p align="center">
  <img src="assets/install/access-1-onboarding.png" alt="Glyph Lyrics' first screen: See what is playing, with an Allow notification access button" width="200">
  <img src="assets/install/access-2-switch.png" alt="Android's notification access page for Glyph Lyrics, with the Allow notification access switch off" width="200">
  <img src="assets/install/access-3-allow.png" alt="Android asking Allow notification access for Glyph Lyrics? with Allow and Deny" width="200">
</p>

Back in the app, pick your music apps and you are done.
