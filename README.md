<div align="center">

<img src="docs/icon.png" width="96" alt="Pennoki icon">

# Pennoki

**A free expense tracker that works offline. A Saarathi product.**

Type "momo 180 esewa" and it fills in the rest. With the free AI helper you can also say it in Nepali or English, or take a photo of the bill. Then ask it where the money went. It works offline, with no account and no ads, and your entries stay on your device unless you turn on sync.

[![Latest release](https://img.shields.io/github/v/release/kafle1/pennoki?style=flat-square&color=0A4736&label=release)](https://github.com/kafle1/pennoki/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/kafle1/pennoki/total?style=flat-square&color=0A4736)](https://github.com/kafle1/pennoki/releases)

[**Website**](https://pennoki.saarathiacademy.com.np) · [**Open in browser**](https://pennoki-app.saarathiacademy.com.np) · [**Download**](#download) · [**Guide**](GUIDE.md) · [**Privacy**](https://pennoki.saarathiacademy.com.np/privacy/)

<br>

<a href="https://pennoki.saarathiacademy.com.np/#film"><img src="docs/film.gif" alt="Pennoki in action: type it, say it, snap it, share it, ask it, send it" width="360"></a>

<img src="docs/screens.png" alt="Typing momo 180 esewa, an answer about food spending, the month so far, and a statement for a friend" width="100%">

</div>

<br>

## Download

| Device | File | How to install |
|---|---|---|
| **Android** | [`Pennoki-android.apk`](https://pennoki.saarathiacademy.com.np/get/Pennoki-android.apk) | Open it on your phone and allow the install. If Google Play Protect asks to scan it, tap Scan app, then Install. It asks to read bank SMS and notifications, which stay on your phone, so some phones refuse it. Android 7.0 or newer |
| **iPhone** | [`Pennoki-iphone.ipa`](https://pennoki.saarathiacademy.com.np/get/Pennoki-iphone.ipa) | Not on the App Store yet. Open [the web app](https://pennoki-app.saarathiacademy.com.np) in Safari and Add to Home Screen, or sideload the file with Sideloadly. iOS 15 or newer |
| **Mac** | [`Pennoki-macos.dmg`](https://pennoki.saarathiacademy.com.np/get/Pennoki-macos.dmg) | Drag to Applications. macOS 12 or newer. It isn't signed yet, so the first open is blocked. Go to System Settings, Privacy & Security, and click Open Anyway |
| **Windows** | [`Pennoki-windows.zip`](https://pennoki.saarathiacademy.com.np/get/Pennoki-windows.zip) | Unzip and run `pennoki.exe`. It isn't signed yet, so Windows says it protected your PC the first time. Click More info, then Run anyway |
| **Linux** | [`Pennoki-linux-x64.tar.gz`](https://pennoki.saarathiacademy.com.np/get/Pennoki-linux-x64.tar.gz) | Extract and run `./pennoki` |
| **Browser** | [pennoki-app.saarathiacademy.com.np](https://pennoki-app.saarathiacademy.com.np) | Nothing to install |

Every file is on the [latest release](https://github.com/kafle1/pennoki/releases/latest) page too.

<details>
<summary><b>Updating from an older version</b></summary>

<br>

Install the new file over the old app. **Don't uninstall first**, on a phone that deletes your data. From 2.3 on, Pennoki shows a card on Home when a new version is out and installs it for you.

On Android, `Pennoki-android.apk` installs over every older Pennoki. If yours is 1.x, install [2.4.2](https://github.com/kafle1/pennoki/releases/tag/v2.4.2) and open it once first: it brings your old entries along, and newer ones can't read them. The other exception: if you have 1.3, or got 2.0.0 or 2.0.1 from `Pennoki-android.apk`, take [`Pennoki-android-for-1.3-and-2.0.apk`](https://pennoki.saarathiacademy.com.np/get/Pennoki-android-for-1.3-and-2.0.apk) once instead. Those were installed under a different app id, and a phone only updates an app with the same id.

</details>

## What it does

- Write down money out, money in, transfers between your accounts, and money you lent or borrowed. Rent, salary and other repeats add themselves once they're due, the next time you open the app.
- Type or say "khana 450" or "बिजुली बिल ११००" and it drafts the entry. A photo of a bill fills in the amount, date and shop.
- Ask "How much did I spend on food last month?", or tell it "Rent 15000 every month" or "Delete the last entry". It shows the change first, and you can undo it.
- Every day of the month is a bar you can slide along. See which category took the most, and who owes whom.
- On Android, let it read your bank SMS and notifications and payments record themselves. On an iPhone with iOS 27, set up the Shortcuts app once. There's also backup to a file, export to a spreadsheet, app lock and dark mode.

[GUIDE.md](GUIDE.md) shows every screen, with a short film.

## The AI helper

The helper is Google's **Gemma 4** model. It runs on your device, needs no account and sends nothing anywhere. You download it once from inside the app, then it works offline.

Every device gets the same model, Gemma 4 E2B. It's about 2.5 GB, and 2 GB in a browser, where it only does text. A helper you downloaded with an older version keeps working.

| Where | Chat | Voice | Bill photos |
|---|:---:|:---:|:---:|
| Android 11 or newer (64-bit phones with 4 GB of memory) | yes | yes | yes |
| iPhone and iPad with 4 GB of memory (the full app) | yes | yes | yes |
| Mac with Apple chip | yes | yes | yes |
| Windows and Linux (64-bit Intel or AMD) | yes | yes | yes |
| Browser (a recent Chrome or Edge, not on an iPhone) | yes | no | no |

Phones with less than 6 GB of memory may be slow. Everything else in Pennoki works without the helper. Voice on Linux needs `parecord` (package `pulseaudio-utils`) and `ffmpeg`.

## Sync and privacy

Sync is optional. You sign in with Google, and a random key made on your device encrypts every entry with **AES-256** before it's sent to Firebase. The server sees your email, the names of the records (like `acc-nabil`) and when they changed, but not what's in them.

- The key lives on your devices and in a hidden app folder in your Google Drive (the `drive.appdata` scope), so a new device finds it by itself. Settings has **Show sync key** as a backup. We never get the key. Google holds both the encrypted entries and your Drive, so sync hides your entries from us, not from Google.
- Bill photos stay on the device they were taken on.
- If two devices change the same entry, the newest change wins.

When it opens, Pennoki asks GitHub for the latest version number so it can tell you about updates. That request carries nothing about you or your money. The browser version asks its own site instead. When something breaks, the report stays on your device unless you tap Send. The [privacy page](https://pennoki.saarathiacademy.com.np/privacy/) has the rest.

## Credits

The small models that read payment messages learned from made-up messages with names of real places, and from the [SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) (CC BY 4.0). The names of places come from [OpenStreetMap](https://www.openstreetmap.org/copyright), © OpenStreetMap contributors, ODbL.

## This page

Pennoki is a product of [Saarathi Academy](https://saarathiacademy.com.np), Kathmandu. This page holds the app and its guide. The source code is not public. Found a problem? [Tell us here](https://github.com/kafle1/pennoki/issues), or tap Report a problem in the app's Settings.

## License

All rights reserved. You can install the app for yourself, but you can't copy, change, share or sell it. See [LICENSE](LICENSE).

<div align="center">
<br>
<sub>Made in Kathmandu by <a href="https://saarathiacademy.com.np">Saarathi Academy</a></sub>
</div>
