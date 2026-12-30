[Startseite](README.md) · [English](../Install-apps.md)

# Apps installieren

Wähle dein Gerät: [Handy oder Tablet](#android-handy-oder--tablet) · [Google TV und Android TV](#google-tv-android-tv-und-nvidia-shield) · [Fire TV](#fire-tv) · [Mac](#mac) · [Debian](#debian-13)

Unter Windows führst du einfach das Installationsprogramm aus. Alle Dateien stehen auf der Seite [Versionen](Versionen.md).

Tenjin gibt es noch in keinem App-Store. Du installierst die Datei selbst, bei Android heißt das Sideloading. Dein Gerät fragt deshalb einmal nach, ob du der Quelle vertraust. Lade Tenjin nur von dieser Seite. Je nach Gerät und Version können die Menüs etwas anders heißen.

## Android-Handy oder -Tablet

1. Öffne die Seite [Versionen](Versionen.md) im Browser auf deinem Gerät und tippe auf die Datei, die auf `android-arm64-v8a.apk` endet.
2. Öffne die Datei, sobald sie geladen ist.
3. Android meldet, dass dein Browser keine unbekannten Apps installieren darf. Tippe auf *Einstellungen*, erlaube es für deinen Browser und geh zurück.
4. Tippe auf *Installieren*. Bietet Google Play Protect eine Prüfung der App an, kannst du sie zulassen.

Danach kannst du deinem Browser die Erlaubnis wieder entziehen.

## Google TV, Android TV und NVIDIA Shield

Am einfachsten geht es mit der kostenlosen App **Downloader** von AFTVnews aus dem Play Store auf deinem Fernseher.

1. Installiere Downloader und öffne die App.
2. Gib als Adresse `github.com/Q-Tec90/Tenjin/releases` ein.
3. Wähle die Datei für dein Gerät:
   - **NVIDIA Shield TV Pro:** `android-arm64-v8a.apk`
   - **Alle anderen Fernseher, Sticks und Boxen, auch die Shield TV in Röhrenform:** `android-armeabi-v7a.apk`
4. Beim ersten Mal fragt dein Fernseher, ob Downloader unbekannte Apps installieren darf. Erlaube es in den Einstellungen, die sich öffnen. Öffnet sich nichts, findest du es unter *Einstellungen › Apps › Sicherheit und Einschränkungen › Unbekannte Quellen*.
5. Geh zurück zu Downloader und wähle *Installieren*.

## Fire TV

Das geht mit dem Fire TV Cube, Fernsehern mit Fire TV und älteren Fire-TV-Sticks. Auf neueren Sticks mit Vega OS lassen sich keine Android-Apps installieren.

1. Installiere die kostenlose App **Downloader** von AFTVnews aus dem Amazon Appstore.
2. Öffne *Einstellungen › Mein Fire TV › Info*, geh auf den Namen deines Geräts und drücke siebenmal die Auswahltaste. Das schaltet die Entwickleroptionen frei.
3. Geh einen Schritt zurück, öffne *Entwickleroptionen › Unbekannte Apps installieren* und schalte es für Downloader ein.
4. Öffne Downloader und gib als Adresse `github.com/Q-Tec90/Tenjin/releases` ein.
5. Wähle die Datei, die auf `android-armeabi-v7a.apk` endet, und danach *Installieren*.

## Mac

Du brauchst einen Mac mit Apple-Chip (M1 oder neuer) und macOS 14.4 oder neuer. Die App ist nicht von Apple beglaubigt, deshalb blockiert macOS sie beim ersten Mal. Du musst sie nur einmal pro Version erlauben.

1. Lade die Datei, die auf `macos-arm64.dmg` endet, und öffne sie.
2. Zieh Tenjin auf den Ordner *Programme*.
3. Öffne Tenjin aus dem Ordner Programme. macOS meldet, dass es die App nicht überprüfen konnte. Klicke auf *Fertig*, nicht auf *In den Papierkorb legen*.
4. Öffne *Systemeinstellungen › Datenschutz & Sicherheit* und scrolle zu *Sicherheit*. Klicke neben dem Hinweis zu Tenjin auf *Dennoch öffnen*. Die Taste ist nach Schritt 3 etwa eine Stunde lang da.
5. Bestätige mit dem Passwort, mit dem du dich an deinem Mac anmeldest, oder mit Touch ID, und klicke noch einmal auf *Dennoch öffnen*, falls macOS fragt.

Danach fragt macOS, ob Tenjin Geräte in deinem lokalen Netzwerk finden darf. Erlaube es, sonst findet die App deinen Server nicht.

## Debian 13

Die App ist für Debian 13 auf einem PC mit Intel- oder AMD-Prozessor gebaut. Auf den meisten anderen Linux-Systemen startet sie nicht, zum Beispiel unter Ubuntu.

1. Lade die Datei, die auf `linux-x64.tar.gz` endet, öffne ein Terminal im Download-Ordner und entpacke sie:

   ```sh
   tar xzf tenjin-client-*-linux-x64.tar.gz
   cd tenjin-client-*/
   ```

2. Öffne in diesem Ordner die Datei `README.txt` (auf Englisch) und führe die Befehle unter *Install* aus. Sie installieren die Bibliotheken, die Tenjin von Debian braucht, und kopieren die App nach `/opt/tenjin-client`. Dafür brauchst du Administratorrechte (`sudo`).
3. Starte Tenjin aus dem Startmenü.

## Aktualisieren

Installiere die neue Version über die alte. Deine Einstellungen bleiben erhalten. Auf dem Mac wählst du *Ersetzen*. Unter Debian steht der Befehl in der `README.txt` unter *Update*.

## Wenn etwas nicht klappt

- **„App wurde nicht installiert“ bei Android** heißt meistens, dass dein Gerät die andere APK braucht.
- **Auf dem Mac startet nichts:** Sieh unter *Apple-Menü › Über diesen Mac* nach, ob dein Mac einen Apple-Chip hat. Auf Macs mit Intel-Prozessor läuft Tenjin nicht.
- **Alles andere:** Nutze bitte das [Formular](https://github.com/Q-Tec90/Tenjin/issues/new?template=fehler_melden.yml).
