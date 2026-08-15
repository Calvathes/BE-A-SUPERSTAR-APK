# BE A SUPER STAR — PWA para iPhone

Esta carpeta contiene la versión P6.42 preparada como aplicación web instalable.

## Publicación

La PWA debe publicarse en un servidor con HTTPS. Sube **todo el contenido de esta carpeta**, manteniendo su estructura, a cualquier alojamiento estático compatible con HTTPS.

El archivo de entrada es `index.html`. El servidor debe entregar los archivos `.webmanifest` y `.js` sin redirigirlos al HTML.

## Instalación en iPhone

1. Abre la URL publicada utilizando Safari.
2. Pulsa el botón **Compartir**.
3. Elige **Añadir a pantalla de inicio**.
4. Confirma con **Añadir**.
5. Abre **BE A SUPER STAR** desde el nuevo icono.

Conviene abrir el juego una primera vez con conexión para que Safari almacene la aplicación. A partir de la segunda carga, el núcleo del juego funciona sin conexión.

## Actualizaciones

Para publicar una versión posterior, sustituye `index.html` y cambia el nombre de `CACHE_NAME` en `sw.js`. Esto obliga a Safari a renovar los archivos almacenados.

## Partidas

Las partidas se conservan en el almacenamiento local de la PWA. El botón **Exportar carrera** permite crear una copia de seguridad antes de borrar la aplicación, limpiar los datos de Safari o cambiar de dispositivo.
