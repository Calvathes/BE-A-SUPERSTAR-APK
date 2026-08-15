# BE A SUPER STAR P6.44 — Android vertical

Proyecto Android nativo con el juego incluido para funcionar sin conexión. La actividad está bloqueada mediante `sensorPortrait`, por lo que admite las dos posiciones verticales y nunca muestra el juego en horizontal.

## Generar el APK

1. Abre esta carpeta en Android Studio.
2. Espera a que finalice la sincronización de Gradle.
3. Elige **Build > Build APK(s)**.
4. Android Studio generará `app/build/outputs/apk/debug/app-debug.apk`.

Para distribución pública, utiliza **Build > Generate Signed App Bundle or APK** y firma una compilación `release` con tu clave.

## Características

- Juego completamente incluido en la aplicación y disponible sin conexión.
- Orientación vertical nativa obligatoria en móviles y tablets.
- Partidas persistentes en el almacenamiento local de la aplicación.
- Importación y exportación de carreras y del progreso de hitos mediante el selector de documentos de Android.
- Modo inmersivo sin barras durante la partida.

Requisitos recomendados: Android Studio Ladybug o posterior, Android SDK 35 y JDK 17.
