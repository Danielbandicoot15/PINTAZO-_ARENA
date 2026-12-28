# PINTAZO! ARENA — sitio web

Este paquete contiene la web de presentación y el juego HTML.

## Archivos

- `index.html`: página principal del sitio.
- `jugar.html`: abre el juego dentro de la web.
- `game.html`: juego completo.
- `favicon.svg`: icono del sitio.
- `.nojekyll`: permite publicar los archivos estáticos directamente con GitHub Pages.

## Probarlo en tu ordenador

Abre `index.html` en Chrome. Para probar el modo online, usa la web publicada por HTTPS y abre la misma dirección desde otro ordenador o dispositivo.

## Publicarlo con GitHub Pages

1. Crea un repositorio en GitHub para el sitio.
2. Sube **todos** estos archivos a la raíz del repositorio (no subas solo `index.html`).
3. En el repositorio, abre **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**, selecciona la rama `main` y la carpeta `/(root)`, y guarda.
5. Cuando termine la publicación, abre la dirección que GitHub Pages muestra en esa pantalla.

La web es estática; no necesita un proceso de compilación ni un servidor PHP/Node. El multijugador de `game.html` usa PeerJS desde un servicio externo y conexión entre navegadores. Publicar la web no sustituye una prueba real de conexión entre dos redes; redes restrictivas pueden requerir un servicio TURN.

## Importante

El repositorio y la web publicados pueden ser públicos. No añadas contraseñas, datos personales ni claves privadas a estos archivos.
