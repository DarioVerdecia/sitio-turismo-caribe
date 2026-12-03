# Progreso - Sitio turismo Caribe

Sitio web sencillo con un video de promoción de lugares turísticos, decorado con una foto del Caribe y un texto de entrada arriba del video. Es para que una amiga de Darío lo enseñe en una feria; lo único que falta es el video.

Carpeta del proyecto: `C:\DarioAI\projects\sitio-turismo-caribe`

> Nota para cualquier agente que continúe: trabajar SOLO dentro de esta carpeta. No tocar las otras carpetas de `C:\DarioAI\projects` (por ejemplo `portal-cafeteria`). Actualizar este archivo en cada avance. Darío pide terminar las tareas hasta el final, sin dejarlas a medias.

## Estado actual (2026-12-02)

El sitio esta completo y funciona con el servidor local: ya tiene el video (`assets/video/promo.mp4`, 35 s, 11 MB), el poster y la foto de fondo. Verificado en navegador en escritorio y en ancho de celular. Repositorio git local creado (rama `main`, 1 commit), listo para publicar en GitHub Pages; todavia NO se ha publicado nada (falta confirmar cuenta y nombre del repositorio). Falta solo el texto final de entrada de la amiga (el actual es provisional).

## Estructura

```
sitio-turismo-caribe/
  index.html        página (título, texto de entrada, marco del video, olas, pie)
  style.css         estilos (paleta caribeña, responsive)
  script.js         muestra un aviso si el video no existe o no carga
  server.js         servidor Node sin dependencias (puerto 3000), para uso local/túnel
  package.json      "npm start" arranca el servidor
  iniciar.bat       doble clic para arrancar el servidor
  progreso.md       este archivo
  .vscode/          settings.json (etiqueta del puerto 3000) y tasks.json (tarea "Iniciar servidor")
  assets/
    img/            fondo.jpg (hecho), poster.jpg (pendiente)
    video/          promo.mp4 (pendiente)
```

## Hecho

- [x] Estructura base, `index.html`, `style.css`, `script.js` (2026-11-23)
- [x] Foto de fondo `assets/img/fondo.jpg` (2026-11-24): muelle sobre agua turquesa con palmera, 1920 px de ancho, 418 KB. Origen: Wikimedia Commons, "Beach-holiday-vacation-caribbean (23696591474).jpg", autor www.Pixel.la Free Stock Photos, licencia CC0 (dominio público, no exige atribución). Página: https://commons.wikimedia.org/wiki/File:Beach-holiday-vacation-caribbean_(23696591474).jpg
- [x] Backend `server.js` (2026-11-24):
  - Solo sirve `index.html`, `style.css`, `script.js` y `assets/`. Archivos como `server.js`, `progreso.md` y `package.json` devuelven 404.
  - Soporta peticiones `Range`, así el video carga rápido y se puede adelantar.
  - Revalida siempre (`no-cache`): si se cambia `promo.mp4`, se actualiza sin reiniciar nada.
  - Cabeceras de seguridad (CSP, nosniff, etc.) y protección contra rutas con `..`.
  - API: solo `GET /api/estado` (estado del servidor y si existe el video).
  - Escucha en `0.0.0.0:3000`, o sea que también se puede entrar desde otros dispositivos de la misma red.
- [x] Ícono de pestaña (favicon) incluido en el HTML
- [x] `package.json`, `iniciar.bat`, `.vscode/settings.json`, `.vscode/tasks.json`
- [x] Pruebas hechas con el servidor: `/`, `style.css`, `script.js` y `fondo.jpg` responden 200; `Range` devuelve 206; `promo.mp4` devuelve 404 (aún no existe) y la página muestra el aviso; `/api/estado` funciona; `server.js`, `progreso.md`, `package.json` y rutas con `..` devuelven 404; la página se vio en el navegador (Brave) con la foto de fondo, el título y el texto
- [x] Contador de visitas: se agregó y luego se QUITÓ por completo a pedido de Darío (2026-11-24): fuera del HTML, CSS, JS y de `server.js` (ya no existe `/api/visita`, que devuelve 404), y se borró la carpeta `data/`. El servidor se reinició y la sintaxis de `server.js` y `script.js` se verificó con `node --check`.

## En curso

- [ ] Publicar en GitHub Pages (ver Hosting). Darío ya pidió montarlo en un hosting gratuito (2026-12-02); antes de crear el repositorio público hay que confirmar la cuenta y el nombre del repositorio.

## Pendiente

1. [x] Video listo (2026-12-02): `assets/video/promo.mp4`, 1080x582, H.264 + AAC, 35 s, 11 MB, con faststart. Ver notas abajo sobre cómo se generó.
2. [x] Póster hecho (2026-12-02): fotograma a 1,5 s en `assets/img/poster.jpg` (playa).
3. [ ] Escoger el texto final de entrada y reemplazar el provisional en `index.html` (está marcado con un comentario)
4. [ ] Revisar el título y el sobretítulo ("Bienvenido") por si se quieren cambiar
5. [ ] Decidir el hosting y publicar (ver Hosting). Decidir también de quién será la cuenta que publica el sitio, porque define la dirección web.
6. [x] Probado con el video (2026-12-02): el servidor responde 200 y 206 (Range), y el diseño se vio bien en escritorio (1366 px) y en ancho de celular (500 px). La reproducción real con sonido la debe probar Darío.
7. [ ] Tras publicar: abrir el enlace desde un celular con datos móviles y SIN VPN, para confirmar que los visitantes de Cuba pueden verlo
8. [x] Parte inferior de la página (olas y pie) revisada visualmente (2026-12-02): se ve bien.

## Hosting gratuito (investigado 2026-11-24, NADA publicado todavía)

Recomendación: GitHub Pages.

Por qué:
- Es un sitio estático (HTML, CSS, JS, imagen y video), así que no necesita backend. `server.js` solo sirve para uso local o por túnel; en GitHub Pages no se ejecuta ni hace falta.
- La página oficial de GitHub sobre controles comerciales (docs.github.com, "GitHub and trade controls") dice que sus servicios en la nube, gratis y de pago, están generalmente disponibles para desarrolladores ubicados en Cuba. Otros servicios consultados bloquean países sancionados o filtran registros (Webflow, Heroku, Zoho); Cloudflare dice que filtra clientes con vínculos sancionados y en el foro de Netlify hay hilos sobre países no soportados al registrarse (no se confirmó nada específico sobre Cuba para estos dos).
- Límites (documentación de GitHub Pages): sitio publicado de hasta 1 GB, límite blando de 100 GB de ancho de banda al mes, 10 compilaciones por hora. Gratis requiere repositorio PÚBLICO (cualquiera puede ver el código, la foto y el video). Un video de 30 a 50 MB alcanza para miles de reproducciones al mes.
- Límite por archivo en GitHub: aviso a los 50 MB y bloqueo a los 100 MB (dato de memoria, no verificado en esta investigación). Por eso comprimir el video.
- Dirección resultante: `https://USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`

Alternativas descartadas o de respaldo:
- Cloudflare Pages: ancho de banda ilimitado gratis, pero máximo 25 MiB por archivo (el video probablemente no cabe) y el registro desde Cuba no está confirmado. Cloudflare indica que Pages se está integrando con Workers; el límite de 25 MiB por archivo es el mismo.
- Netlify y Vercel: 100 GB de ancho de banda gratis, pero el registro desde Cuba no está confirmado (Vercel Hobby es solo para uso no comercial).
- Neocities: el plan gratis no permite archivos de video.
- Video en YouTube como "No listado" y embebido en la página: respaldo si el MP4 pesa demasiado; el ancho de banda lo pone YouTube. Exigiría cambiar la etiqueta `<video>` por un `<iframe>`.

Plan B para la feria: si no hay buena conexión en el lugar, usar el servidor local (`iniciar.bat`) con el reenvío de puerto de VS Code (ver abajo) o la misma wifi.

## Cómo ejecutarlo en local

- Doble clic en `iniciar.bat` (abre una ventana con el servidor; se detiene con Ctrl+C o cerrándola), o en VS Code: `Terminal > Run Build Task` (tarea "Iniciar servidor"), o `npm start`.
- Abrir `http://localhost:3000`.
- Si el puerto 3000 está ocupado: `set PORT=3001 && node server.js` (cmd de Windows). Si se cambia el puerto, hay que ajustarlo también en `.vscode/settings.json`.
- Live Server (puerto 5500) también muestra el sitio, pero comparte toda la carpeta del proyecto si se expone por túnel; para compartir es mejor este servidor.
- Windows puede pedir permiso de firewall para Node la primera vez: aceptar en redes privadas para que otros dispositivos de la misma wifi puedan entrar.

## Compartirlo con otra persona (reenvío de puerto en VS Code)

1. Dejar el servidor corriendo (puerto 3000).
2. En VS Code abrir el panel Ports (`Ctrl+Shift+P`, "Ports: Focus on Ports View").
3. "Forward a Port", escribir `3000`. Hace falta haber iniciado sesión en VS Code con GitHub o Microsoft.
4. Clic derecho sobre el puerto, "Port Visibility", "Public", para que entre cualquiera con el enlace (con "Private" solo entra quien tenga sesión con tu cuenta).
5. Copiar la dirección que aparece y enviarla. La primera vez puede aparecer una pantalla de aviso del túnel; hay que continuar.
6. Al terminar, volver a poner el puerto en Private o detener el reenvío.

En la misma red local (misma wifi) se puede entrar con `http://IP-DE-LA-PC:3000`; la IP aparece en la ventana del servidor al arrancar.

## Decisiones y notas

- Los nombres de archivo de `assets` deben ser exactamente `fondo.jpg`, `poster.jpg` y `promo.mp4`, porque así están referenciados en el código.
- Mientras no exista `promo.mp4`, se muestra el aviso "El video estará disponible muy pronto."
- Sin librerías externas: todo es HTML, CSS y JS puro, y el servidor usa solo módulos de Node (requiere Node 18 o superior; el equipo tiene Node 24).
- El puerto es 3000 para no chocar con Live Server (5500) del proyecto `portal-cafeteria`.
- La CSP del servidor solo permite recursos del propio sitio: si se agrega una fuente, imagen o script externo, hay que ajustarla en `server.js`.
- Darío NO quiere contador de visitas: no volver a agregarlo.
- El texto actual de entrada es PROVISIONAL.

## Notas del video y de la verificación (2026-12-02)

- El archivo original que entregó Darío (`InShot_20261202_161327744.mp4`, 19 MB) está en la raíz del proyecto pero NO se publica (está en `.gitignore`). Es vertical, 1080x1920, con barras negras arriba y abajo: el contenido real es horizontal.
- `promo.mp4` se generó recortando esas barras (el audio se copió sin recomprimir):
  `ffmpeg -i InShot_20261202_161327744.mp4 -vf "crop=1080:582:0:669" -c:v libx264 -crf 21 -preset slow -pix_fmt yuv420p -c:a copy -movflags +faststart assets/video/promo.mp4`
- El marco del video en `style.css` usa `aspect-ratio: 1080 / 582` (proporción real del video recortado). Si se cambia el video, ajustar ese valor.
- El contenido del video (playa, buceo, manglar, edificio histórico, ciudad desde el aire, DJ) motivó el texto provisional de entrada.
- Capturas de verificación: el antivirus de la laptop bloqueó un script de PowerShell que captura la pantalla, y la herramienta de captura de Windows-MCP falla por tamaño (más de 1 MB). Se usó Chrome sin ventana: `chrome.exe --headless=new --screenshot=ruta.png --window-size=1366,800 http://localhost:3000`. En modo headless el ancho mínimo de ventana es de unos 500 px, así que una captura más angosta sale recortada aunque la página esté bien.
- Repositorio git local: rama `main` (historial reorganizado el 2026-12-02: primero el sitio sin video y luego el video en un commit aparte, porque la conexión de Darío daba error 408 al subir todo junto). Incluye `.nojekyll` (para GitHub Pages) y `.gitignore`.

## Pasos para publicar en GitHub Pages (pendientes de confirmación)

1. Crear un repositorio PÚBLICO en GitHub (nombre sugerido: `sitio-turismo-caribe`) en la cuenta que se decida.
2. `git remote add origin https://github.com/USUARIO/sitio-turismo-caribe.git` y `git push -u origin main` desde la carpeta del proyecto.
3. En el repositorio: Settings, Pages, Source "Deploy from a branch", rama `main`, carpeta `/ (root)`.
4. Esperar uno o dos minutos. Dirección: `https://USUARIO.github.io/sitio-turismo-caribe/` (las rutas del sitio son relativas, funcionan en esa subcarpeta).
5. Probar desde un celular con datos móviles y sin VPN (pendiente 7).

## Estado de la publicación (2026-12-02)

- Darío decidió publicar con SU cuenta de GitHub (usuario `DarioVerdecia`, según el correo noreply de git) y con repositorio público; es un uso único para que la amiga lo vea.
- Remoto local ya configurado: `origin` = `https://github.com/DarioVerdecia/sitio-turismo-caribe.git`. El repositorio todavía NO existe en GitHub.
- Intento de crearlo con el conector de GitHub: error 403 (la integración no tiene permiso para crear repositorios). No se usó la credencial guardada de git para llamar a la API.
- Falta: (1) crear el repositorio vacío y público en github.com/new con ese nombre, sin README, sin .gitignore y sin licencia; (2) `git push -u origin main` (git ya tiene una credencial de github.com guardada en Windows); (3) Settings, Pages, rama `main`, carpeta `/ (root)`; (4) probar el enlace desde el celular.
- Subida (2026-12-02): git push de todo junto falló dos veces (conexión reiniciada y error 408 por tiempo agotado; el paquete pesa 11 MB). Se separó en dos commits para subir primero lo liviano.

## Publicación: actualización (2026-12-02, tarde)

- El repositorio `DarioVerdecia/sitio-turismo-caribe` ya existe y la rama `main` está subida (commit `13852a7`).
- La subida desde esta laptop va a unos 26 KB/s; GitHub corta (error 408 / conexión reiniciada) los envíos que tardan más de ~60 s. Por eso el video publicado es la versión LIVIANA: `assets/video/promo.mp4` (640x346, 1 MB). Los videos de mayor calidad se guardan localmente y NO están en git: `assets/video/promo-medio.mp4` (960x518, 4,2 MB) y `assets/video/promo-hd.mp4` (1080x582, 10,7 MB).
- Para publicar un video de mejor calidad: en github.com, repositorio, Add file, Upload files, subir el archivo ya renombrado como `promo.mp4` dentro de `assets/video/` (la subida por el navegador no tiene el límite de ~60 s). Después hacer `git pull` aquí para no perder la sincronía.
- Pendiente: activar Pages (Settings, Pages, rama `main`, carpeta `/ (root)`) si aún no está activo, y probar la dirección `https://DarioVerdecia.github.io/sitio-turismo-caribe/` desde un celular.
