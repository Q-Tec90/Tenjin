[Deutsch](de/Qt-Anpassungen.md)

# Changes to Qt

Tenjin’s interface is built with [Qt](https://www.qt.io), a toolkit for building apps. Now and then a bug is in Qt itself. If Tenjin can’t work around it, I change Qt in that place. This page explains what the bug was and what I changed.

Right now there is exactly one change, and it only affects the Android app. On Windows, Linux and the Mac, Tenjin uses Qt unmodified.

## Android: sound, but no picture

**Affects:** Qt 6.12.1 on devices with Android 10 or later<br>
**Changed on:** 15 December 2026

**What was the bug?** After the move to Qt 6.12.1, films played with sound, but the picture stayed black. Tenjin shows the video underneath its interface and makes the interface transparent there. Since version 6.12.1, Qt first fills every window with the background color so that nothing flashes black when it opens. It does that for transparent windows too, so the color covered the video.

**What did I change?** Qt now checks whether a window is transparent and, if so, leaves it transparent. The video is visible again. Nothing changes for any other window.

As soon as a new version of Qt fixes the bug, Tenjin goes back to unmodified Qt on Android as well.

<details>
<summary>The change in Qt’s source code</summary>

It affects the files `QtSurface.java` and `QtWindow.java` from Qt 6.12.1:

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

## License

Qt is licensed under the [LGPL 3](https://www.gnu.org/licenses/lgpl-3.0.html). The same applies to this change, so you may use it yourself. The complete source code of Qt with this change is available next to the [downloads](https://github.com/Q-Tec90/Tenjin/releases).
