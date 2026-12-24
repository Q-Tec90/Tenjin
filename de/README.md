<p align="center">
  <img src="../docs/images/icon.png" width="104" alt="App-Symbol von Tenjin">
</p>

<h1 align="center">Tenjin</h1>

<p align="center">
  Dein eigener Media Server für Filme, Serien und Anime,<br>
  mit Apps für Fernseher, Handy, Tablet und PC.
</p>

<p align="center">
  <a href="Versionen.md"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="#installation">Installation</a> &nbsp;·&nbsp;
  <a href="https://github.com/Q-Tec90/Tenjin/issues/new?template=fehler_melden.yml">Fehler melden</a> &nbsp;·&nbsp;
  <a href="../README.md">English</a>
</p>

![Startseite von Tenjin auf dem Fernseher](../docs/images/de/tv-home.png)

> **Die erste Beta ist in Vorbereitung.** Sobald sie da ist, findest du hier die Downloads.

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
| PC mit Debian 13 | `tenjin-client-…-linux-x64.tar.gz` |
| **Server** unter Windows | `tenjin-server-…-windows-x64.msi` |
| **Server** auf NAS oder Linux mit Docker | `tenjin-server-image-docker.tar`<br>`docker-compose.server.yml` |
| **Server** unter Debian 13 ohne Docker | `tenjin-server-…-linux-x64.tar.gz` |
| **Relay** (optional, für Zugriff von unterwegs) | `tenjin-relay-…` |

Du brauchst Android 9 oder neuer oder Windows 10 oder 11 mit 64 Bit. Die Linux-Dateien sind für Debian 13 gebaut und starten auf den meisten anderen Systemen nicht, zum Beispiel unter Ubuntu. Mit Docker läuft der Server auf jedem 64-Bit-PC oder NAS mit Intel- oder AMD-Prozessor.

Auf neueren Fire-TV-Sticks mit Vega OS lassen sich keine Android-Apps installieren. Apps für iPhone, iPad und Apple TV und ein Server für den Mac sind geplant.

## Installation

1. **Server starten.** Unter Windows das Installationsprogramm ausführen. Es richtet einen Dienst ein, der mit dem PC startet. Mit Docker trägst du deine Medienordner in `docker-compose.server.yml` ein und führst aus:

   ```sh
   docker load -i tenjin-server-image-docker.tar
   docker compose -f docker-compose.server.yml up -d
   ```

2. **Einrichtungscode holen.** Beim ersten Start schreibt der Server den Code in sein Protokoll, hinter die Worte „setup code“. Unter Windows öffnest du dafür `C:\ProgramData\Tenjin\Server\logs\server.log`, das geht nur mit Administratorrechten. Mit Docker hilft `docker compose -f docker-compose.server.yml logs tenjin-server`.
3. **App verbinden.** Wähle deinen Server aus der Liste oder gib `https://<Adresse des Servers>:7800` ein. Bestätige sein Zertifikat, gib den Einrichtungscode ein und lege dein Admin-Konto an.
4. **Medien hinzufügen.** Trage unter *Verwaltung › Metadaten › Provider & Schlüssel* einen kostenlosen [TMDB-Schlüssel](https://www.themoviedb.org/settings/api) ein und lege unter *Verwaltung › Medien › Bibliotheken* eine Bibliothek an.

**Aktualisieren:** Installiere die neue Version einfach über die alte. Bibliothek, Einstellungen und Wiedergabestand bleiben erhalten. Mit Docker wiederholst du die zwei Befehle aus Schritt 1.

## Gut zu wissen

- **„Der Computer wurde durch Windows geschützt“** erscheint, weil die Installationsprogramme noch nicht signiert sind. Wähle *Weitere Informationen › Trotzdem ausführen*.
- **Android fragt nach**, bevor Browser oder Dateimanager eine App installieren dürfen. Das ist bei Apps von außerhalb des Play Store normal.
- **„App wurde nicht installiert“** heißt meistens, dass dein Gerät die andere APK aus der Tabelle braucht.
- **„Source code“** hängt GitHub an jede Version an und enthält nur diese Seite. Tenjin selbst ist nicht quelloffen.

## Rückmeldung

Fehler meldest du über das [Formular](https://github.com/Q-Tec90/Tenjin/issues/new?template=fehler_melden.yml). Die Angaben dafür bekommst du in der App unter *Einstellungen › Über › Versionsinfo kopieren*. Alles, was du dort schreibst, ist öffentlich. Lass deshalb Adressen, Namen und andere private Angaben weg.

## Lizenz

© 2026 Q-Tec90. Alle Rechte vorbehalten. Du darfst Tenjin kostenlos privat nutzen. Genaueres steht in den [Nutzungsbedingungen](Nutzungsbedingungen.md).

Für quelloffene Bestandteile wie Qt, mpv und FFmpeg gelten deren eigene Lizenzen. Die App nennt sie unter *Einstellungen › Über*, der Server im Ordner `LICENSES`. Tenjin nutzt die TMDB-API, wird von TMDB aber weder unterstützt noch zertifiziert.

**Anpassungen an Qt:** Wegen eines Fehlers in Qt habe ich dort selbst etwas geändert. Was der Fehler war und was jetzt anders ist, liest du unter [Anpassungen an Qt](Qt-Anpassungen.md).
