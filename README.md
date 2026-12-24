<p align="center">
  <img src="docs/images/icon.png" width="104" alt="Tenjin app icon">
</p>

<h1 align="center">Tenjin</h1>

<p align="center">
  Your own media server for films, series and anime,<br>
  with apps for TV, phone, tablet and PC.
</p>

<p align="center">
  <a href="https://github.com/Q-Tec90/Tenjin/releases"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="#installation">Installation</a> &nbsp;·&nbsp;
  <a href="https://github.com/Q-Tec90/Tenjin/issues/new?template=bug_report.yml">Report a bug</a> &nbsp;·&nbsp;
  <a href="de/README.md">Deutsch</a>
</p>

![Tenjin home screen on a TV](docs/images/en/tv-home.png)

> **The first beta is in preparation.** As soon as it is out, you will find the downloads here.

## Why Tenjin?

I never warmed to the established media servers. With Plex I didn’t feel that I was running my own server: there was little to configure, and I didn’t know who had access to my data. What bothered me most were emails about what was trending in my library, just because someone in my family had watched something. There was no way to turn them off on the server. That was only possible in the privacy settings of the person whose viewing had triggered them.

That is why Tenjin exists. Four things matter to me:

- **It doesn’t phone home.** Tenjin is a closed system. Accounts exist only on your own server, and none of your data is sent to me. The server only fetches what your library needs, such as posters and descriptions from TMDB.
- **It is fast.** You pick a film and it plays. The server is meant to get by with modest hardware. If you have more, you can use extras such as AI subtitles and voice control.
- **You are in control.** Almost everything can be configured in the administration and tuned to your devices.
- **It is secure.** The server and the apps only talk to each other over encrypted connections.

**There will never be a web client.** I am convinced that Tenjin could never be as fast in a browser as it is in its own apps.

## What it does

Tenjin reads the video folders on your PC or NAS, adds posters and descriptions, and plays everything in its own apps.

- **Original quality first.** Files play untouched whenever the device can handle them. Otherwise the server converts them while you watch, on an NVIDIA, Intel or AMD GPU if there is one. HDR and Dolby Vision are adapted for screens without HDR.
- **At home and away.** The apps connect to your server directly and encrypted. Where that isn’t possible, you can run your own relay.
- **Continue on any device.** Tenjin remembers where you stopped. Skip intros and credits, jump by chapter, and see preview images while seeking.
- **Offline.** Download films and episodes to your phone or tablet.
- **Subtitles.** Search for them online, or let your server create and translate them with AI models that run locally.
- **Discover.** Trends, a release calendar, trailers, a wishlist, collections and playlists.
- **Together.** Separate accounts with permissions, watching in sync, the phone as a remote, and voice commands.
- **Moving in.** Import your library, users and watch progress from Jellyfin or Plex.

The app speaks English, German, French, Spanish and Italian. Music, audiobooks and books are not supported yet.

<p align="center">
  <img src="docs/images/en/phone-home.png" width="31%" alt="Home screen on a phone">
  <img src="docs/images/en/phone-film.png" width="31%" alt="Film page on a phone">
  <img src="docs/images/en/phone-downloads.png" width="31%" alt="Downloaded films and series on a phone">
</p>

## Download

Every version is on the [Releases page](https://github.com/Q-Tec90/Tenjin/releases), newest first. Pick the file for your device:

| Device | File |
|---|---|
| Android phone or tablet, NVIDIA Shield TV Pro | `tenjin-client-…-android-arm64-v8a.apk` |
| Google TV, Android TV, Chromecast, NVIDIA Shield TV (tube), Fire TV | `tenjin-client-…-android-armeabi-v7a.apk` |
| Windows PC | `tenjin-client-…-windows-x64.msi` |
| PC with Debian 13 | `tenjin-client-…-linux-x64.tar.gz` |
| **Server** on Windows | `tenjin-server-…-windows-x64.msi` |
| **Server** on a NAS or Linux with Docker | `tenjin-server-image-docker.tar`<br>`docker-compose.server.yml` |
| **Server** on Debian 13 without Docker | `tenjin-server-…-linux-x64.tar.gz` |
| **Relay** (optional, for access from outside) | `tenjin-relay-…` |

You need Android 9 or later, or 64-bit Windows 10 or 11. The Linux files are built for Debian 13 and don’t start on most other distributions, such as Ubuntu. With Docker, the server runs on any 64-bit PC or NAS with an Intel or AMD processor.

Newer Fire TV sticks that run Vega OS cannot install Android apps. Apps for iPhone, iPad and Apple TV and a server for the Mac are planned.

## Installation

1. **Start the server.** On Windows, run the installer. It sets up a service that starts with the PC. With Docker, enter your media folders in `docker-compose.server.yml` and run:

   ```sh
   docker load -i tenjin-server-image-docker.tar
   docker compose -f docker-compose.server.yml up -d
   ```

2. **Get the setup code.** On its first start the server writes the code to its log, after the words “setup code”. On Windows, open `C:\ProgramData\Tenjin\Server\logs\server.log`; this needs administrator rights. With Docker, run `docker compose -f docker-compose.server.yml logs tenjin-server`.
3. **Connect the app.** Pick your server from the list or enter `https://<server address>:7800`. Confirm its certificate, enter the setup code and create your admin account.
4. **Add your media.** Enter a free [TMDB API key](https://www.themoviedb.org/settings/api) under *Administration › Metadata › Providers & keys*, then create a library under *Administration › Media › Libraries*.

**Updating:** install the new version over the old one. Your library, settings and watch progress stay. With Docker, repeat the two commands from step 1.

## Good to know

- **“Windows protected your PC”** appears because the installers are not signed yet. Choose *More info › Run anyway*.
- **Android asks for permission** before your browser or file manager may install an app. That is normal for apps from outside the Play Store.
- **“App not installed”** usually means that your device needs the other APK from the table.
- **“Source code”** is added to every release by GitHub and contains only this page. Tenjin itself is closed source.

## Feedback

Please use the [bug form](https://github.com/Q-Tec90/Tenjin/issues/new?template=bug_report.yml). *Settings › About › Copy version info* gives you the details to paste in. Everything you post there is public, so leave out addresses, names and anything else you want to keep private.

## License

© 2026 Q-Tec90. All rights reserved. You may use Tenjin free of charge for private use. The details are in the [terms of use](LICENSE.md).

Open source components such as Qt, mpv and FFmpeg keep their own licenses. The app lists them under *Settings › About*, the server in its `LICENSES` folder. Tenjin uses the TMDB API but is not endorsed or certified by TMDB.

**Changes to Qt:** Because of a bug in Qt, I changed something there myself. You can read what the bug was and what is different now under [Changes to Qt](Qt-changes.md).
