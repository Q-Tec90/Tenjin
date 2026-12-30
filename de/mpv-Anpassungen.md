[Startseite](README.md) · [English](../mpv-changes.md)

# Anpassungen an mpv

Auf PC und Mac spielt Tenjin Videos mit [mpv](https://mpv.io) ab. Für die Mac-App habe ich es an drei Stellen geändert. Hier steht, was die Fehler waren und was ich geändert habe.

Unter Windows und Linux nutzt Tenjin mpv unverändert. In der Android-App steckt kein mpv.

**Betrifft:** mpv 0.41.0 auf dem Mac<br>
**Geändert am:** 18. November 2026

## Absturz bei einem Tongerät ohne Namen

**Was war der Fehler?** mpv fragt macOS nach den Namen der Tongeräte. Hat ein Gerät keinen Namen, wollte mpv ihn trotzdem aus dem Speicher räumen und stürzte ab.

**Was habe ich geändert?** mpv räumt den Namen nur noch weg, wenn es einen gibt.

## Absturz beim Start jedes Videos

**Was war der Fehler?** Tenjin hat ein eigenes Fenster und nutzt mpv deshalb ohne den Teil, der auf dem Mac Fenster zeichnet. Dann fehlte aber eine Datei, die mpv trotzdem braucht. Jedes Video brachte die App zum Absturz.

**Was habe ich geändert?** Die Datei ist auf dem Mac jetzt immer dabei.

## Hardware-Dekodierung nur mit dem Fenster von mpv

**Was war der Fehler?** Der Grafikchip kann dekodierte Bilder direkt an die Anzeige geben, ohne sie zu kopieren. Das erlaubte mpv nur zusammen mit seinem eigenen Fenster.

**Was habe ich geändert?** Es geht jetzt auch ohne dieses Fenster. Das spart Strom und hält 4K flüssig.

<details>
<summary>Die Änderungen im Quellcode von mpv</summary>

Betroffen sind die Dateien `ao_coreaudio_properties.c` und `meson.build` aus mpv 0.41.0:

```diff
--- a/audio/out/ao_coreaudio_properties.c
+++ b/audio/out/ao_coreaudio_properties.c
@@ -85,7 +85,7 @@ OSStatus ca_get_str(AudioObjectID id, ca_scope scope, ca_sel selector,
     CHECK_CA_ERROR_SILENT_L(coreaudio_error);
 
     *data = cfstr_get_cstr(string);
-    CFRelease(string);
+    if (string) CFRelease(string);
 coreaudio_error:
     return err;
 }
--- a/meson.build
+++ b/meson.build
@@ -433,6 +433,10 @@ if posix
                      'sub/filter_regex.c')
 endif
 
+if darwin and not features['cocoa'] # tenjin: utils-mac without cocoa
+    sources += files('osdep/utils-mac.c')
+endif
+
 if posix and not features['cocoa']
     sources += files('osdep/language-posix.c')
     main_fn_source = files('osdep/main-fn-unix.c')
@@ -1500,7 +1504,7 @@ if features['vdpau'] and features['vdpau-gl-x11']
 endif
 
 videotoolbox_gl = get_option('videotoolbox-gl').require(
-    features['gl-cocoa'] or features['ios-gl'],
+    features['gl-cocoa'] or features['ios-gl'] or (darwin and features['gl']), # tenjin: videotoolbox-gl without cocoa
     error_message: 'gl-cocoa nor ios-gl could be found!',
 )
 features += {'videotoolbox-gl': videotoolbox_gl.allowed()}
@@ -1516,6 +1520,7 @@ if features['videotoolbox-gl'] or features['videotoolbox-pl'] or features['ios-g
 endif
 if features['videotoolbox-gl']
     sources += files('video/out/hwdec/hwdec_mac_gl.c')
+    dependencies += dependency('appleframeworks', modules: ['OpenGL', 'IOSurface', 'CoreVideo'])
 endif
 if features['videotoolbox-pl']
     dependencies += corevideo
```

</details>

## Lizenz

Tenjin nutzt mpv ohne dessen GPL-Teile unter der [LGPL 2.1 oder neuer](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html). Das gilt auch für diese Änderungen, du darfst sie also selbst verwenden. Den vollständigen Quellcode von mpv mit den Änderungen gibt es neben den [Downloads](https://github.com/Q-Tec90/Tenjin/releases).
