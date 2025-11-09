
RogueCraft — Paquete completo
============================

Contenido:
- single-file/index.html
    Versión lista para abrir (único archivo con CSS + JS).
- web-version/
    Separación de archivos (index_embedded.html tiene la demo completa).
- react-app/
    Scaffold mínimo para ejecutar la demo dentro de un proyecto React (Vite).
- multiplayer-server/
    Esqueleto Node.js con WebSocket para empezar a convertir el juego a multijugador.

Instrucciones rápidas:
- Probar la versión single-file:
    1. Abrir single-file/index.html en el navegador (doble clic).
- Probar la web-version:
    1. Abrir web-version/index.html en el navegador.
- Ejecutar React (requiere Node.js y npm/yarn):
    1. cd react-app
    2. npm install
    3. npm run dev
- Ejecutar servidor multijugador (ejemplo):
    1. cd multiplayer-server
    2. npm install
    3. node server.js
    4. Abre http://localhost:3000 para servir los archivos de web-version
    Nota: el servidor es un esqueleto — integrar lógicas de sincronización necesarias.

Qué añadí/qué falta:
- Añadí scaffolds para que puedas:
  - subir al repositorio GitHub.
  - convertir a React o integrarlo con un servidor WebSocket.
- No incluí assets reales (imágenes/audio); he dejado carpeta assets/ para que pongas tus archivos.
- Si quieres, puedo:
  - añadir audio y sprites básicos (png/svg) generados por IA,
  - implementar la lógica de sincronización multijugador (posición, ataques, autoritativos o P2P),
  - transformar el juego a React con código modular (separar entidades, renderer, physics),
  - preparar un repo listo para GitHub Actions y deploy en Vercel/Netlify.

Licencia:
- Código de ejemplo: libre para uso personal y educativo. Si quieres licencia MIT explícita, la añado.

