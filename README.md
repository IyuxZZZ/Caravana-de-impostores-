# Brawl Impostor para Android

Este proyecto crea una aplicación Android instalable que abre la versión web oficial de Brawl Impostor dentro de una ventana nativa de Android.

- Aplicación: Brawl Impostor
- URL cargada: https://impostor-mike.floot.app/
- Identificador Android: `com.homelab.brawlimpostor`
- Android mínimo: 7.0 (API 24)
- Necesita conexión a Internet para cargar el juego.
- Los cambios que publiques en la página web se reflejarán en la app sin recompilarla.

## Compilar en GitHub sin pagar Floot

1. Crea un repositorio nuevo en GitHub.
2. Sube todo el contenido de este ZIP al repositorio (la carpeta `.github` también).
3. Abre la pestaña **Actions** del repositorio.
4. Ejecuta **Build Brawl Impostor APK** (o espera a que termine el flujo automático).
5. En la ejecución completada, baja el artefacto **Brawl-Impostor-APK**.
6. Dentro encontrarás `app-debug.apk`; transfiérelo al Android y permite instalar apps desde esa fuente.

El workflow compila un APK de depuración firmado automáticamente para pruebas e instalación directa. Para distribuir una versión comercial permanente conviene generar una clave propia y compilar un APK `release` firmado con ella.

## Compilar localmente

Abre esta carpeta en Android Studio. Instala Android SDK Platform 35 y usa Gradle 8.9 con JDK 17. Ejecuta la tarea `:app:assembleDebug`.

## Importante

Este APK es una envoltura Android de la página publicada, no una copia offline del código web. Requiere Internet. No se publica en Google Play.
