[English](../Qt-changes.md)

# Anpassungen an Qt

Die Oberfläche von Tenjin ist mit [Qt](https://www.qt.io) gebaut, einem Baukasten für Programme. Ab und zu steckt ein Fehler in Qt selbst. Lässt er sich in Tenjin nicht umgehen, ändere ich Qt an dieser Stelle. Hier steht, was der Fehler war und was ich geändert habe.

Zurzeit ist das genau eine Stelle, und sie betrifft nur die Android-App. Unter Windows, Linux und auf dem Mac nutzt Tenjin Qt unverändert.

## Android: Ton, aber kein Bild

**Betrifft:** Qt 6.12.1 auf Geräten ab Android 10<br>
**Geändert am:** 15. Dezember 2026

**Was war der Fehler?** Nach dem Wechsel auf Qt 6.12.1 lief bei Filmen der Ton, aber das Bild blieb schwarz. Tenjin zeigt das Video unter der Oberfläche an und macht sie an dieser Stelle durchsichtig. Damit beim Öffnen eines Fensters nichts schwarz aufblitzt, füllt Qt es seit Version 6.12.1 zuerst mit der Hintergrundfarbe. Das macht Qt aber auch bei durchsichtigen Fenstern, und so verdeckte die Farbe das Video.

**Was habe ich geändert?** Qt prüft jetzt, ob ein Fenster durchsichtig ist, und lässt es dann auch durchsichtig. Damit ist das Video wieder zu sehen. Für alle anderen Fenster ändert sich nichts.

Sobald eine neue Version von Qt den Fehler behebt, nutzt Tenjin auch auf Android wieder das unveränderte Qt.

<details>
<summary>Die Änderung im Quellcode von Qt</summary>

Betroffen sind die Dateien `QtSurface.java` und `QtWindow.java` aus Qt 6.12.1:

```diff
--- a/src/android/jar/src/org/qtproject/qt/android/QtSurface.java
+++ b/src/android/jar/src/org/qtproject/qt/android/QtSurface.java
@@ -26,12 +26,16 @@
 class QtSurface extends SurfaceView implements SurfaceHolder.Callback2
 {
     private final int m_format;
+    // Tenjin patch: a translucent window (alpha buffer) shows what lies under it - its background buffer
+    // must not cover that (video SurfaceView under the Qt window).
+    private final boolean m_opaque;
     private final QtSurfaceInterface m_surfaceCallback;
     private boolean m_backgroundPrimed = false;
     private SurfaceControl m_renderControl;
     private Surface m_renderSurface;
 
-    QtSurface(Context context, QtSurfaceInterface surfaceCallback, boolean onTop, int imageDepth)
+    QtSurface(Context context, QtSurfaceInterface surfaceCallback, boolean onTop, int imageDepth,
+              boolean isOpaque)
     {
         super(context);
         setFocusable(false);
@@ -39,6 +43,7 @@
         setZOrderMediaOverlay(onTop);
         m_surfaceCallback = surfaceCallback;
         m_format = imageDepth == 16 ? PixelFormat.RGB_565 : PixelFormat.RGBA_8888;
+        m_opaque = isOpaque;
         SurfaceHolder holder = getHolder();
         holder.setFormat(m_format);
         holder.addCallback(this);
@@ -224,7 +229,7 @@
                         + Integer.toHexString(EGL14.eglGetError()));
                 return false;
             }
-            final int color = resolveBackgroundColor();
+            final int color = m_opaque ? resolveBackgroundColor() : 0x00000000;
             GLES20.glClearColor(
                     ((color >> 16) & 0xff) / 255f,
                     ((color >> 8) & 0xff) / 255f,
--- a/src/android/jar/src/org/qtproject/qt/android/QtWindow.java
+++ b/src/android/jar/src/org/qtproject/qt/android/QtWindow.java
@@ -440,7 +440,7 @@
     private void addSurfaceContainer(boolean onTop, boolean isOpaque, int surfaceContainerType)
     {
         if (surfaceContainerType == 0)
-            m_surfaceContainer = new QtSurface(getContext(), QtWindow.this, onTop, 32);
+            m_surfaceContainer = new QtSurface(getContext(), QtWindow.this, onTop, 32, isOpaque);
         else
             m_surfaceContainer = new QtTextureView(getContext(), QtWindow.this, isOpaque);
         m_surfaceContainer.setLayoutParams(new QtLayout.LayoutParams(
```

</details>

## Lizenz

Qt steht unter der [LGPL 3](https://www.gnu.org/licenses/lgpl-3.0.html). Das gilt auch für diese Änderung, du darfst sie also selbst verwenden. Den vollständigen Quellcode von Qt mit der Änderung gibt es neben den [Downloads](https://github.com/Q-Tec90/Tenjin/releases).
