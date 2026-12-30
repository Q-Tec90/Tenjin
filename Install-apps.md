[Deutsch](de/Apps-installieren.md)

# Installing the apps

Pick your device: [phone or tablet](#android-phone-or-tablet) · [Google TV and Android TV](#google-tv-android-tv-and-nvidia-shield) · [Fire TV](#fire-tv) · [Mac](#mac) · [Debian](#debian-13)

On Windows, just run the installer. All files are on the [Releases page](https://github.com/Q-Tec90/Tenjin/releases).

Tenjin is not in any app store yet. You install the file yourself, which is called sideloading on Android. Your device therefore asks once whether you trust the source. Only download Tenjin from this page. The names of menus can differ a little depending on the device and version.

## Android phone or tablet

1. Open the [Releases page](https://github.com/Q-Tec90/Tenjin/releases) in the browser on your device and tap the file ending in `android-arm64-v8a.apk`.
2. Open the file when the download has finished.
3. Android says that your browser may not install unknown apps. Tap *Settings*, allow it for your browser and go back.
4. Tap *Install*. If Google Play Protect offers to scan the app, you can let it.

Afterwards you can take the permission away from your browser again.

## Google TV, Android TV and NVIDIA Shield

The easiest way is the free app **Downloader** by AFTVnews from the Play Store on your TV.

1. Install Downloader and open it.
2. Enter `github.com/Q-Tec90/Tenjin/releases` as the address.
3. Select the file for your device:
   - **NVIDIA Shield TV Pro:** `android-arm64-v8a.apk`
   - **All other TVs, sticks and boxes, including the tube-shaped Shield TV:** `android-armeabi-v7a.apk`
4. The first time, your TV asks whether Downloader may install unknown apps. Allow it in the settings that open. If nothing opens, look under *Settings › Apps › Security & restrictions › Unknown sources*.
5. Go back to Downloader and select *Install*.

## Fire TV

This works with the Fire TV Cube, Fire TVs and older Fire TV sticks. Newer sticks that run Vega OS cannot install Android apps.

1. Install the free app **Downloader** by AFTVnews from the Amazon Appstore.
2. Open *Settings › My Fire TV › About*, highlight the name of your device and press the select button seven times. This unlocks the developer options.
3. Go back one step, open *Developer options › Install unknown apps* and turn it on for Downloader.
4. Open Downloader and enter `github.com/Q-Tec90/Tenjin/releases` as the address.
5. Select the file ending in `android-armeabi-v7a.apk`, then *Install*.

## Mac

You need a Mac with Apple silicon (M1 or later) and macOS 14.4 or later. The app is not notarized by Apple, so macOS blocks it the first time. You only have to allow it once per version.

1. Download the file ending in `macos-arm64.dmg` and open it.
2. Drag Tenjin onto the *Applications* folder.
3. Open Tenjin from your Applications folder. macOS says that it could not verify the app. Click *Done*, not *Move to Trash*.
4. Open *System Settings › Privacy & Security* and scroll down to *Security*. Next to the note about Tenjin, click *Open Anyway*. The button is there for about an hour after step 3.
5. Confirm with the password you use to log in to your Mac, or with Touch ID, and click *Open Anyway* once more if macOS asks.

Then macOS asks whether Tenjin may find devices on your local network. Allow it, otherwise the app cannot find your server. The explanation in this window is only in German at the moment.

## Debian 13

The app is built for Debian 13 on a PC with an Intel or AMD processor. It doesn’t start on most other distributions, such as Ubuntu.

1. Download the file ending in `linux-x64.tar.gz`, open a terminal in your download folder and unpack it:

   ```sh
   tar xzf tenjin-client-*-linux-x64.tar.gz
   cd tenjin-client-*/
   ```

2. Open `README.txt` in this folder and run the commands under *Install*. They install the libraries Tenjin needs from Debian and copy the app to `/opt/tenjin-client`. You need administrator rights (`sudo`).
3. Start Tenjin from your start menu.

## Updating

Install the new version over the old one. Your settings stay. On the Mac, choose *Replace*. On Debian, the command is in `README.txt` under *Update*.

## If something goes wrong

- **“App not installed” on Android** usually means that your device needs the other APK.
- **The file doesn’t open on the Mac:** Check under *Apple menu › About This Mac* that your Mac has an Apple chip. Tenjin does not run on Macs with an Intel processor.
- **Anything else:** Please use the [bug form](https://github.com/Q-Tec90/Tenjin/issues/new?template=bug_report.yml).
