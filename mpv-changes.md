[Deutsch](de/mpv-Anpassungen.md)

# Changes to mpv

On a PC or Mac, Tenjin plays videos with [mpv](https://mpv.io). In the Mac app I changed it in three places. This page explains what the bugs were and what I changed.

On Windows and Linux, Tenjin uses mpv unmodified. The Android app doesn’t contain mpv.

**Affects:** mpv 0.41.0 on the Mac<br>
**Changed on:** 18 November 2026

## Crash with an audio device without a name

**What was the bug?** mpv asks macOS for the names of the audio devices. If a device has no name, mpv still tried to free it from memory and crashed.

**What did I change?** mpv now only frees the name if there is one.

## Crash at the start of every video

**What was the bug?** Tenjin has its own window, so it uses mpv without the part that draws windows on the Mac. One file was missing in that case although mpv still needs it. Every video crashed the app.

**What did I change?** The file is now always included on the Mac.

## Hardware decoding only with mpv’s own window

**What was the bug?** The graphics chip can hand decoded pictures directly to the display, without copying them. mpv only allowed that together with its own window.

**What did I change?** It now works without that window too. This saves power and keeps 4K smooth.

<details>
<summary>The changes in mpv’s source code</summary>

They affect the files `ao_coreaudio_properties.c` and `meson.build` from mpv 0.41.0:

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

## License

Tenjin uses mpv without its GPL parts, under the [LGPL 2.1 or later](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html). The same applies to these changes, so you may use them yourself. The complete source code of mpv with these changes is available next to the [downloads](https://github.com/Q-Tec90/Tenjin/releases).
