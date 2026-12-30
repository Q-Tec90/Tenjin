<p align="center">
  <img src="../docs/images/icon.png" width="104" alt="App-Symbol von Tenjin">
</p>

<h1 align="center">Tenjin</h1>

<p align="center">
  Dein eigener Media Server für Filme, Serien und Anime,<br>
  mit Apps für Fernseher, Handy, Tablet, PC und Mac.
</p>

<p align="center">
  <a href="Versionen.md"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="#installation">Installation</a> &nbsp;·&nbsp;
  <a href="https://github.com/Q-Tec90/Tenjin/issues/new?template=fehler_melden.yml">Fehler melden</a> &nbsp;·&nbsp;
  <a href="../README.md">English</a>
</p>

![Startseite von Tenjin auf dem Fernseher](../docs/images/de/tv-home.png)

> **Beta, vorerst nur die Apps:** Die erste Beta enthält die Apps. Die Serverpakete sind noch in Prüfung und folgen. Die Apps brauchen einen Tenjin-Server, allein kannst du sie also noch nicht nutzen.

## Warum Tenjin?

Mit den bekannten Media-Servern bin ich nie warm geworden. Bei Plex hatte ich nicht das Gefühl, einen eigenen Server zu betreiben: Es gab wenig einzustellen, und ich wusste nicht, wer Zugang zu meinen Daten hat. Besonders gestört haben mich E-Mails darüber, was in meiner Bibliothek gerade im Trend liegt, nur weil jemand aus meiner Familie etwas angesehen hatte. Im Server ließen sie sich nicht abstellen. Das ging nur in den Privatsphäre-Einstellungen der Person, wegen der sie verschickt wurden.

Deshalb gibt es Tenjin. Vier Dinge sind mir wichtig:

- **Es telefoniert nicht nach Hause.** Tenjin ist ein geschlossenes System. Konten gibt es nur auf deinem eigenen Server, und deine Daten gehen nicht an mich. Von außen holt sich der Server nur, was deine Bibliothek braucht, zum Beispiel Poster und Beschreibungen von TMDB.
- **Es ist schnell.** Du wählst einen Film, und er läuft. Der Server soll mit wenig Hardware auskommen. Wer mehr hat, kann Extras wie KI-Untertitel und Sprachsteuerung nutzen.
- **Du hast die Kontrolle.** In der Verwaltung lässt sich fast alles einstellen und auf deine Geräte abstimmen.
- **Es ist sicher.** Server und Apps sprechen nur verschlüsselt miteinander.

**Einen Webclient wird es nie geben.** Ich bin fest davon überzeugt, dass Tenjin im Browser nie so schnell wäre wie in den eigenen Apps.

## Was Tenjin macht

Tenjin liest die Videoordner auf deinem PC oder NAS ein, ergänzt Poster und Beschreibungen und spielt alles in den eigenen Apps ab.

- **Zuerst das Original.** Kann ein Gerät die Datei abspielen, bekommt es sie unverändert. Sonst wandelt der Server sie beim Ansehen um, wenn möglich auf einer Grafikkarte von NVIDIA, Intel oder AMD. HDR und Dolby Vision passt er für Bildschirme ohne HDR an.
- **Zu Hause und unterwegs.** Die Apps verbinden sich direkt und verschlüsselt mit deinem Server. Wo das nicht geht, hilft ein eigenes Relay.
- **Auf jedem Gerät weiterschauen.** Tenjin merkt sich, wo du aufgehört hast. Intro und Abspann lassen sich überspringen, dazu gibt es Kapitel und Vorschaubilder beim Spulen.
- **Offline.** Lade Filme und Folgen auf Handy oder Tablet herunter.
- **Untertitel.** Suche sie online, oder lass deinen Server sie mit lokal laufenden KI-Modellen erzeugen und übersetzen.
- **Entdecken.** Trends, Kalender mit Startterminen, Trailer, Wunschliste, Sammlungen und Wiedergabelisten.
- **Gemeinsam.** Eigene Konten mit Rechten, gemeinsames Schauen, das Handy als Fernbedienung und Sprachbefehle.
- **Umziehen.** Übernimm Bibliothek, Nutzer und Wiedergabestand aus Jellyfin oder Plex.

Die App gibt es auf Deutsch, Englisch, Französisch, Spanisch und Italienisch. Musik, Hörbücher und Bücher unterstützt Tenjin noch nicht.

<p align="center">
  <img src="../docs/images/de/phone-home.png" width="31%" alt="Startseite auf dem Handy">
  <img src="../docs/images/de/phone-film.png" width="31%" alt="Filmseite auf dem Handy">
  <img src="../docs/images/de/phone-downloads.png" width="31%" alt="Heruntergeladene Filme und Serien auf dem Handy">
</p>

## Download

Alle Versionen stehen auf der Seite [Versionen](Versionen.md), die neueste zuerst. Nimm die Datei für dein Gerät:

| Gerät | Datei |
|---|---|
| Android-Handy oder -Tablet, NVIDIA Shield TV Pro | `tenjin-client-…-android-arm64-v8a.apk` |
| Google TV, Android TV, Chromecast, NVIDIA Shield TV (Röhre), Fire TV | `tenjin-client-…-android-armeabi-v7a.apk` |
| Windows-PC | `tenjin-client-…-windows-x64.msi` |
| Mac mit Apple-Chip | `Tenjin-…-macos-arm64.dmg` |
| PC mit Debian 13 | `tenjin-client-…-linux-x64.tar.gz` |

Du brauchst Android 9 oder neuer, Windows 10 oder 11 mit 64 Bit, macOS 14.4 oder neuer oder Debian 13 auf einem PC mit Intel- oder AMD-Prozessor. Auf den meisten anderen Linux-Systemen startet die App nicht, zum Beispiel unter Ubuntu. Auf neueren Fire-TV-Sticks mit Vega OS lassen sich keine Android-Apps installieren.

Der Server für Windows, Docker und Debian 13 ist noch in Prüfung und folgt. Apps für iPhone, iPad und Apple TV und ein Server für den Mac sind geplant.

## Installation

- **Windows:** Führe das Installationsprogramm aus und folge den Schritten.
- **Android-Handy, -Tablet und -Fernseher, Fire TV, Mac, Debian:** Hier sind beim ersten Mal ein paar Schritte mehr nötig. Die [Anleitung](Apps-installieren.md) führt dich hindurch.
- **Server:** Wie du ihn einrichtest, steht hier, sobald die Serverpakete da sind.

**Aktualisieren:** Installiere die neue Version über die alte. Deine Einstellungen bleiben erhalten.

## Gut zu wissen

- **„Der Computer wurde durch Windows geschützt“** erscheint, weil das Installationsprogramm noch nicht signiert ist. Wähle *Weitere Informationen › Trotzdem ausführen*.
- **Android fragt nach**, bevor Browser oder Dateimanager eine App installieren dürfen. Das ist bei Apps von außerhalb des Play Store normal.
- **Dein Mac blockiert Tenjin beim ersten Mal**, weil die App nicht von Apple beglaubigt ist. Wie du sie öffnest, steht in der [Anleitung](Apps-installieren.md#mac).
- **„App wurde nicht installiert“** heißt meistens, dass dein Gerät die andere APK aus der Tabelle braucht.
- **„Source code“** hängt GitHub an jede Version an und enthält nur diese Seite. Tenjin selbst ist nicht quelloffen.

## Rückmeldung

Fehler meldest du über das [Formular](https://github.com/Q-Tec90/Tenjin/issues/new?template=fehler_melden.yml). Die Angaben dafür bekommst du in der App unter *Einstellungen › Über › Versionsinfo kopieren*. Alles, was du dort schreibst, ist öffentlich. Lass deshalb Adressen, Namen und andere private Angaben weg.

## Lizenz

© 2026 Q-Tec90. Alle Rechte vorbehalten. Du darfst Tenjin kostenlos privat nutzen. Genaueres steht in den [Nutzungsbedingungen](Nutzungsbedingungen.md).

Für quelloffene Bestandteile wie Qt, mpv und FFmpeg gelten deren eigene Lizenzen. Die App nennt sie unter *Einstellungen › Über*, beim Server werden sie im Ordner `LICENSES` liegen. Tenjin nutzt die TMDB-API, wird von TMDB aber weder unterstützt noch zertifiziert.

**Anpassungen an Qt und mpv:** Wegen einiger Fehler habe ich in beiden selbst etwas geändert. Was die Fehler waren und was jetzt anders ist, liest du unter [Anpassungen an Qt](Qt-Anpassungen.md) und [Anpassungen an mpv](mpv-Anpassungen.md).
