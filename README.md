# Apple Music para Kodi (no oficial)

<p align="center">
    <img src="img/icon.png" alt="icon" width="500">
</p>
 
Complemento de música para **Kodi** que permite navegar y reproducir **Apple Music** con tu propia
suscripción. Está escrito solo en Python: no necesita Electron, Qt ni ningún programa externo.
 
> **Proyecto no oficial, sin relación con Apple ni con Kodi.** "Apple Music" es una marca de Apple Inc.
> El complemento usa las mismas direcciones que el reproductor web de Apple Music, que no están
> documentadas, pueden cambiar sin aviso y su uso puede ir contra las condiciones de servicio de Apple.
> Úsalo bajo tu responsabilidad y solo con una suscripción propia y activa.
> No descarga ni guarda audio, y no descifra nada por su cuenta: el descifrado lo hace el módulo
> Widevine de Kodi, como en cualquier otro complemento con DRM.
 
**Relación con el complemento "Apple Music" del repositorio oficial de Kodi:** es un proyecto independiente, con otro
identificador (`plugin.audio.applemusicunoficial`) y otro nombre, así que pueden instalarse los dos a la vez.
 
## Qué hace
 
- **Biblioteca:** playlists, álbumes, artistas y canciones de tu cuenta, con carátulas y las vistas de muro de Kodi.
  Incluye la música propia que hayas subido a tu biblioteca (iTunes Match o archivos tuyos).
- **Reproducciones recientes** (dentro de Inicio): los álbumes y playlists que has oído, igual que el apartado «Recientes» de
  Apple Music (las emisoras no se muestran).
- **Historial de reproducción:** las últimas canciones que has oído, una a una. Sirve para comprobar si
  Apple ha registrado una reproducción; Apple puede omitir algunas, y la lista «Recientes» de la web y la app
  solo muestra álbumes, playlists y emisoras.
- **Cola de reproducción:** en álbumes, playlists y canciones, el menú contextual (pulsación larga o `C`)
  ofrece **Añadir a la cola** y **Reproducir a continuación**, sin interrumpir lo que suena. La cola es la
  lista de reproducción de Kodi (puedes verla, reordenarla y vaciarla desde «Reproduciendo»).
- **Inicio:** las mismas filas que «Escuchar ahora» en Apple Music (Top selecciones, Reproducciones recientes,
  Novedades para ti, Playlists para ti...), tal como las ofrezca Apple en cada momento: si añade, renombra o
  retira una, el complemento lo refleja solo. Las filas que son solo emisoras no se muestran.
- **Biblioteca:** Añadido recientemente, Artistas, Álbumes, Canciones y Playlists.
- **Radio:** las emisoras en directo de Apple (Apple Music 1, Hits, Country, Uno, Club, Chill y las que Apple
  ponga en «En directo ahora»). Las emisoras de artista o género todavía no se pueden reproducir.
- **Búsqueda** de canciones, álbumes, artistas, playlists y radios. En los artistas del catálogo, también sus
  canciones destacadas.
- **Ajustes** en el menú principal, sin tener que usar el menú contextual.
- **Reproducción** del audio en AAC 256 kbps con DRM Widevine, a través de `inputstream.adaptive`.
- **Inicio de sesión automático:** intenta coger tu sesión del navegador en lugar de pedirte tokens.
- **Letras:** el complemento no trae letras propias, pero es compatible con los complementos de letras de los
  repositorios oficiales de Kodi (probado con dos). Se recomienda [Lyrics View](https://kodi.tv/addons/omega/script.module.lyricsview/),
  por su aspecto moderno.
- **Instala Widevine por ti** si Kodi no lo tiene, como hacen los complementos de Prime Video o Netflix.
- **Opcional:** puede avisar a Apple de lo que escuchas, para que salga en "reproducido recientemente".
 
## Requisitos
 
- Kodi 21 (Omega) o superior, con suscripción activa de Apple Music.
- Un navegador con la sesión de music.apple.com iniciada, para el inicio de sesión automático
  (si no, se puede pegar la cookie a mano).
- Dependencias, que Kodi instala solas desde su repositorio oficial: `script.module.requests`,
  `inputstream.adaptive` y `script.module.inputstreamhelper`.
 
> **Probado en:** Manjaro Linux (Kodi 21, modo nativo y compatible), y SteamOS, Windows, Batocera y LibreELEC
> x86_64 (modo compatible; el modo nativo falló en SteamOS y Windows). En macOS, Android y Raspberry Pi (ARM) no
> está probado.
 
## Instalación
 
### Con el repositorio (recomendado: recibes las actualizaciones)
 
1. En Kodi: **Ajustes → Explorador de archivos → Añadir fuente**, escribe `https://aperricio.github.io/kodi-addons/`
   y ponle un nombre (por ejemplo, `aperricio`).
2. **Complementos → Instalar desde archivo zip**, elige esa fuente y el `.zip` del repositorio.
3. **Complementos → Instalar desde repositorio →** el repositorio **→ Complementos de música → Apple Music (Unoficial)**.
 
Los archivos también están en <https://github.com/aperricio/kodi-addons>.
 
### Con el zip del complemento
 
1. Descarga el `.zip` del complemento.
2. En Kodi: **Complementos → Instalar desde archivo zip** (puede que tengas que permitir *orígenes desconocidos*).
 
### Antes de abrirlo
 
Entra en <https://music.apple.com> con tu cuenta en tu navegador.
 
## Primer uso: qué pasa y en qué orden
 
1. **Abres el complemento.** Si falta la sesión, te deja elegir cómo iniciarla: importarla del navegador,
   pegar el token, leerlo de un archivo de texto o abrir los ajustes. Con cualquier opción se comprueba el
   token con Apple y se rellena tu tienda (por ejemplo `es`).
2. **Pulsas una canción.** Si Widevine o `inputstream.adaptive` faltan, el ayudante de Kodi ofrece instalarlos
   (confirma los avisos). Esto solo ocurre la primera vez.
3. **Suena la canción.** Una sola vez aparece un aviso con la forma de cambiar de reproductor por si en tu
   sistema las canciones saltan sin sonar (ver más abajo).
 
## Inicio de sesión
 
Apple identifica tu cuenta con una cookie llamada `media-user-token` y exige además un token público de
desarrollador. El complemento se ocupa de los dos.
 
### Token de usuario (`media-user-token`)
 
Hay cuatro formas de dárselo, y todas se comprueban con Apple antes de guardarse:
 
1. **Importar del navegador** (botón en los ajustes, o al abrir el complemento por primera vez). Busca, en este
   orden, Firefox, LibreWolf, Chrome, Chromium, Brave, Vivaldi y Edge, en todos sus perfiles, y se queda con la
   primera sesión que Apple acepte.
   - **Firefox y LibreWolf:** Linux, Windows y macOS, con las carpetas de perfil habituales (en Linux, también
     las de Snap y Flatpak, si Kodi puede verlas). En macOS no está probado.
   - **Navegadores basados en Chromium:** solo en Linux, y necesitan `openssl` (o `pycryptodome`). Para leer la
     clave del llavero GNOME/libsecret hace falta `secret-tool`; sin llavero se usa la clave por defecto.
     No funcionan con KWallet ni en Windows o macOS.
   - **Si Kodi está en Flatpak o Snap** (por ejemplo, en SteamOS), no puede ver los datos del navegador y esta
     vía no encontrará nada. Usa una de las siguientes.
2. **Pegar el token:** botón «Pegar el token a mano» en los ajustes. Abre un cuadro de texto de Kodi. Acepta el
   valor suelto, con el prefijo `media-user-token=` o toda la línea de cookies. Necesitas poder pegar (Ctrl+V);
   con mando o pantalla táctil puede no ser posible, y entonces usa la tercera.
3. **Leer el token de un archivo de texto:** guarda el valor de la cookie en un `.txt` cualquiera (puedes
   copiarlo en otro equipo y llevarlo en un USB) y elige el archivo con «Leer el token de un archivo de texto».
4. **Editar `settings.xml`** (con Kodi **cerrado**). Es el fichero de datos del complemento:
   - Linux: `~/.kodi/userdata/addon_data/plugin.audio.applemusicunoficial/settings.xml`
   - Windows: `%APPDATA%\Kodi\userdata\addon_data\plugin.audio.applemusicunoficial\settings.xml`
   - Kodi en Flatpak: dentro de la carpeta de la aplicación en `~/.var/app/`, en `userdata/addon_data/...`
   - LibreELEC: `/storage/.kodi/userdata/addon_data/plugin.audio.applemusicunoficial/settings.xml` (se puede copiar por red,
     por SMB, al recurso compartido `Userdata`). En Batocera también se puede copiar el fichero por red.
 
   Si el fichero no existe, ábrelo una vez desde Kodi para que se cree, o créalo. Añade una línea dentro de
   `<settings>`, con el token en una sola línea, sin espacios ni saltos:
 
   ```xml
   <settings version="2">
       <setting id="media_user_token">0.AQUI_TU_TOKEN</setting>
   </settings>
   ```
 
**Cómo conseguir el valor de la cookie a mano:** entra en <https://music.apple.com> con tu cuenta, abre las
herramientas de desarrollador del navegador (F12), busca en *Almacenamiento* (Firefox) o *Application* (Chrome)
las cookies de `music.apple.com` y copia el valor de `media-user-token`. Caduca a los seis meses más o menos.
 
### Token de desarrollador
 
Es el que el propio reproductor web de Apple Music lleva dentro de su JavaScript. El complemento lo descarga
solo, lo guarda y lo renueva cuando caduca. Si algún día falla la detección, puedes pegarlo a mano en los
ajustes (cabecera `Authorization: Bearer ...` de cualquier petición a `amp-api.music.apple.com`, sin la palabra
`Bearer`).
 
## Widevine
 
Antes de reproducir, el complemento llama a `script.module.inputstreamhelper`. Si Widevine no está instalado,
el ayudante lo descarga e instala (con tu confirmación). Si ya lo tienes, no hace nada ni pregunta.
Para audio no importa el nivel de seguridad de Widevine: el límite de calidad de vídeo de los Widevine por
software no afecta a esta música.
 
## Reproductor: modo nativo y modo compatible
 
En los ajustes, la casilla **"Usar el reproductor de música de Kodi"** viene **activada**.
 
- **Modo nativo (por defecto):** el complemento convierte el manifiesto HLS de Apple en un manifiesto DASH
  que ya declara frecuencia y canales del audio, para que el reproductor de música de Kodi lo abra sin
  trucos. No hace falta ninguna configuración.
- **Modo compatible:** si en tu sistema las canciones saltan sin sonar, desactiva la casilla. En ese modo el
  complemento usa el reproductor de vídeo de Kodi y necesita una regla en `playercorefactory.xml`.
  La primera vez ofrece **crearla él mismo** (hace copia de seguridad si ya tenías ese fichero, fusiona sin
  perder tus reglas y pide reiniciar Kodi). Si prefieres hacerlo a mano, crea
  `userdata/playercorefactory.xml` con esto y reinicia Kodi:
 
```xml
<playercorefactory>
  <rules action="prepend">
    <rule name="applemusic-url" filename=".*127\.0\.0\.1:52786.*" player="VideoPlayer"/>
    <rule name="applemusic-mime" mimetypes="application/vnd.apple.mpegurl" player="VideoPlayer"/>
  </rules>
</playercorefactory>
```
 
> **En las pruebas:** el modo nativo funcionó en Manjaro y falló en SteamOS y Windows. Cuando falla, las
> canciones saltan sin sonar y el complemento avisa de que se desactive la casilla; al hacerlo, ofrece crear la
> regla del modo compatible, que funcionó en los tres sistemas.
 
> La **radio** no depende de esta casilla: Kodi la reproduce siempre con su reproductor de vídeo.
 
> **Atención:** si ya tienes esa regla puesta, Kodi usará el reproductor de vídeo también en modo nativo.
> Para probar el modo nativo de verdad, quita o renombra ese fichero.
 
## Enviar lo que escuchas a Apple (experimental)
 
La casilla **"Experimental: informar a Apple de lo que escuchas"** está **desactivada por defecto**.
Con ella activada, el complemento imita lo que hace el reproductor web de Apple Music:
 
- Al empezar una canción envía un evento de inicio, con la duración exacta.
- Al terminar, saltar o parar envía un evento de fin, con el segundo en que paraste y el motivo.
- Si la canción empieza desde un álbum o una playlist (de tu biblioteca o del catálogo), indica ese contexto,
  como hace la web. Para las playlists del catálogo el formato es una deducción sin verificar.
- Las canciones sueltas, sin álbum ni playlist, se envían con el formato que usa la web para una canción
  de los resultados de búsqueda. En otras pantallas (canciones destacadas, Canciones de la biblioteca,
  recomendaciones) es una deducción sin verificar.
- Ignora las pistas de menos de 3 segundos y la música que no es de este complemento.
- Cada envío deja una línea `[applemusic] actividad ...` en `kodi.log` con el código HTTP de Apple.
 
Lo que se ha comprobado: las canciones aparecen en **"reproducido recientemente"**. Lo que **no** se ha
comprobado: si cuentan para **Replay**. Es ingeniería inversa de un servicio no documentado, así que puede
dejar de funcionar sin aviso, y puede ir contra las condiciones de Apple. Los tokens viajan en las cabeceras y en el
cuerpo del mensaje (la propia web también los incluye en el cuerpo), y solo hacia servidores de Apple.
 
## Ajustes
 
| Ajuste | Para qué sirve |
|---|---|
| Importar sesión desde el navegador | Botón que busca y comprueba el `media-user-token`. |
| Pegar el token a mano | Botón: abre un cuadro de texto para pegar el valor de la cookie. |
| Leer el token de un archivo de texto | Botón: elige un `.txt` que contenga el token. |
| Media-User-Token | Cookie de tu sesión (se rellena sola al importar; se puede pegar a mano). |
| Tienda (storefront) | País de tu cuenta (`es`, `us`, `mx`...). Se rellena al importar. |
| Idioma | Idioma que se pide a Apple (`es-ES`, `en-US`...). |
| Developer token (opcional) | Solo si falla la detección automática. |
| Usar el reproductor de música de Kodi | Activada: modo nativo. Desactivada: modo compatible. |
| Informar a Apple de lo que escuchas | Experimental, desactivada por defecto. |
| Radio: usar el certificado de Widevine | Solo si una emisora en directo no suena. |
| Vistas de muro en Inicio y Radio | Activada: ofrecen muro, shift y muro de información, pero la vista de lista pierde los iconos pequeños. Desactivada: al revés. |
| ID de vista forzada | Opcional. En Estuary: `500` muro, `52` muro de iconos, `51` póster. Vacío: la elige tu skin. |
 
## Cómo funciona por dentro
 
- **API de catálogo y biblioteca:** peticiones a `amp-api.music.apple.com` con el token de desarrollador
  y tu `Media-User-Token`.
- **Audio:** se pide a Apple la reproducción de la canción (formato AAC 256 kbps con cifrado CENC) y se pasa a
  `inputstream.adaptive`. La licencia Widevine la obtiene el CDM de Kodi.
- **Servicio en segundo plano (`service.py`):** abre un pequeño servidor **solo en `127.0.0.1:52786`**.
  Adapta el manifiesto (DASH en modo nativo, HLS reescrito en modo compatible) y traduce las peticiones
  de licencia de Kodi al formato JSON que espera Apple. Solo acepta direcciones https de Apple.
- **Sesión (`browsers.py`):** lee de una copia temporal de la base de datos del navegador **una sola cookie**
  (`media-user-token` de apple.com), solo cuando pides importar, y la borra al terminar.
 
## Limitaciones conocidas
 
- Solo audio en AAC 256 kbps: sin Lossless, Dolby Atmos ni vídeos musicales.
- La música subida a tu biblioteca suena, pero de momento no se informa a Apple de esas reproducciones.
- De la radio solo se reproducen las emisoras en directo; las de artista y género no.
- La biblioteca es de solo lectura: no añade ni quita canciones, ni crea playlists.
- El envío de reproducciones imita formatos observados en la web; en pantallas no verificadas puede no
  contarse en el historial de Apple.
- Depende de direcciones no documentadas de Apple: si las cambia, el complemento deja de funcionar
  hasta que se actualice.
- El `media-user-token` caduca (unos seis meses): hay que repetir la importación.
- El modo nativo puede no funcionar en todos los sistemas; para eso existe el modo compatible.
 
## Solución de problemas
 
1. Activa el registro de depuración en Kodi (**Ajustes → Sistema → Registro**).
2. Reproduce una sola canción y cierra Kodi.
3. Mira los mensajes del complemento en el log (en Linux: `~/.kodi/temp/kodi.log`):
 
```
grep -a "\[applemusic\]" ~/.kodi/temp/kodi.log
```
 
| Síntoma | Qué mirar |
|---|---|
| Una emisora de radio no suena | Activa «Radio: usar el certificado de Widevine» y prueba de nuevo; mira las líneas `radio` del log. |
| No suena nada en LibreELEC | Revisa la salida de audio en Ajustes → Sistema → Audio: por defecto puede estar en otra. |
| Tras instalar el repositorio no se puede entrar en su contenido | Espera unos segundos y vuelve a entrar; si no, actualiza el repositorio (menú contextual → Actualizar) o reinicia Kodi. |
| Salta de canción sin sonar | Desactiva el reproductor nativo (modo compatible) y reinicia Kodi si crea la regla. |
| "No se encontró el developer token" | Pega el token de desarrollador a mano en los ajustes. |
| "Apple no acepta las sesiones" | El token está caducado: vuelve a entrar en music.apple.com y repite la importación. |
| Pide instalar Widevine otra vez | Mira los mensajes de `inputstreamhelper` en el log. |
| No importa desde el navegador | Usa «Pegar el token» o «Leer el token de un archivo». En Flatpak/Snap es lo esperado. Línea útil del log: `sesiones encontradas en navegadores`. |
 
## Seguridad y privacidad
 
- Tus tokens se guardan en la carpeta de datos del complemento (`userdata/addon_data/plugin.audio.applemusicunoficial/`).
  **No subas ni compartas esa carpeta** ni pegues tus tokens en foros o incidencias.
- El complemento solo se comunica con servidores de Apple, y con `127.0.0.1` para su propio proxy.
- Al leer la cookie del navegador, solo toca `media-user-token` de apple.com. No guarda nada más.
 
## Estructura
 
```
plugin.audio.applemusicunoficial/
├── addon.xml              # metadatos y dependencias
├── main.py                # navegación, reproducción, inicio de sesión, regla de reproductor
├── service.py             # servicio de fondo: proxy local y seguimiento para informar a Apple
├── icon.png, fanart.jpg
└── resources/
    ├── settings.xml
    ├── language/resource.language.en_gb/strings.po
    └── lib/
        ├── api.py         # tokens, API de Apple, manifiestos, reporte de reproducciones
        └── browsers.py    # importación del token desde los navegadores
```
 
## Créditos
 
Idea, pruebas y publicación: **aperricio**. Código escrito con la ayuda de **Claude** (Anthropic).
 
