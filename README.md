# TV Cast HTML (Android 12 IPTV + Teléfono)

Proyecta fotos, presentaciones (slideshow) y videos (archivos o enlaces MP4/WebM/HLS `.m3u8`) desde tu teléfono hacia tu IPTV con Android 12 usando WebRTC (PeerJS) y `hls.js`.

## Qué hace GitHub Actions automáticamente
Al subir este repositorio a GitHub:
1. Reemplaza automáticamente la URL de GitHub Pages dentro de `MainActivity.java` usando tu usuario y el nombre exacto de tu repositorio.
2. Compila `app-debug.apk` en la nube con Java 17 y Gradle 8.4.
3. Publica el APK descargable en la pestaña **Actions → TVCast-Android12-APK**.

## Activación rápida
1. Sube todos los archivos conservando la estructura de carpetas (incluyendo `.github/workflows/build-apk.yml`).
2. Ve a **Settings → Pages → Build and deployment**.
3. Elige **Deploy from a branch**, rama **`main`** y carpeta **`/ (root)`**, luego pulsa **Save**.
4. Ve a **Actions**, abre la ejecución en verde y descarga **`TVCast-Android12-APK`**.
5. Instala `app-debug.apk` en tu IPTV con Android 12 y escanea el QR con tu teléfono.
