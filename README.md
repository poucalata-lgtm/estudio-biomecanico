# Estudio biomecánico · ficha, informe, análisis de vídeo y base de datos

Herramienta web para estudios biomecánicos de ciclismo: ficha (completa y simplificada), cámara y
medición de ángulos, tracking de vídeo (MediaPipe y pegatinas), informe en PDF y Excel anonimizado
para investigación.

**Toda la aplicación es un único archivo: `index.html`.** No hay servidor, ni base de datos externa,
ni nada que compilar. Con ese archivo y esta guía se puede volver a poner en marcha en cualquier sitio.

- Los datos **no** están en este repositorio. Cada estudio se guarda como un `.json` (con sus fotos
  dentro) en una carpeta de Google Drive compartida entre los técnicos.
- Se accede con Google. Solo pueden autorizar la aplicación las cuentas añadidas como usuarios de
  prueba en el proyecto de Google Cloud.
- Permiso solicitado: `drive.file` (la herramienta solo ve lo que ella crea o lo que se elige con el
  selector de Google).

---

## Si algo falla: qué hacer

### A) No funciona Claude (o la IA que uses)
La web sigue funcionando igual: no depende de ninguna IA. Para seguir modificándola con otra IA
(ChatGPT, Gemini, Copilot…) o con un programador, pásale `index.html` y este `README.md` y dile:

> Esta es mi herramienta web, un único index.html sin compilación. Lee el README. Quiero cambiar [X].
> No cambies el formato de los datos guardados ni rompas lo que ya funciona. Devuélveme el archivo
> completo o los cambios exactos.

El archivo ocupa cerca de 1,5 MB porque lleva librerías dentro. Si no cabe en el chat, usa una
herramienta que trabaje con archivos o repositorios.

### B) No funciona GitHub
1. Coge `index.html` de la copia de Drive (carpeta «Copia de seguridad de la web»).
2. Súbelo a otro alojamiento de páginas estáticas con HTTPS: Netlify, Cloudflare Pages, GitLab Pages,
   Vercel o un hosting propio. Suele bastar con arrastrar la carpeta. El archivo se tiene que llamar
   `index.html`.
3. Autoriza la dirección nueva en Google (ver «Google Cloud»). Sin este paso la web abre, pero no
   conecta con Drive.

### C) Urgencia: usarla ya, sin alojamiento
Abre `index.html` con doble clic en Chrome o Edge. Funcionan la ficha, el informe y el PDF, y los
estudios se guardan en ese navegador. No hay conexión con Drive. Exporta cada estudio en `.json`
para no perderlo e impórtalo después en la web.

---

## Google Cloud
La configuración está en la constante `GCONF` de `index.html`: `clientId`, `apiKey`, `appId` y `scope`.
No son contraseñas: solo funcionan desde las direcciones autorizadas.

**Si solo cambia la dirección de la web** (mismo proyecto de Google), en console.cloud.google.com:
1. *Google Auth Platform → Clientes → cliente web*: añade la dirección nueva en «Orígenes autorizados
   de JavaScript» (solo el dominio, por ejemplo `https://mi-web.netlify.app`).
2. *APIs y servicios → Credenciales → clave de API*: añade `https://mi-web.netlify.app/*` en las
   restricciones de sitios web.

**Si hay que crear un proyecto nuevo:**
1. Activa **Google Drive API** y **Google Picker API**.
2. Configura la pantalla de consentimiento: externa, en modo prueba, con las cuentas de los técnicos
   como usuarios de prueba y el permiso `.../auth/drive.file`.
3. Crea un ID de cliente OAuth de tipo «Aplicación web» y una clave de API, los dos restringidos a la
   dirección de la web. La clave de API, solo para Google Picker API.
4. Pon los valores nuevos en `GCONF`. `appId` es el número del proyecto.

> Con un proyecto nuevo, Google trata la herramienta como otra aplicación: los estudios siguen en
> Drive, pero hay que volver a elegir la carpeta y traerlos con «＋ Traer estudios de la carpeta»,
> incluido `ajustes.json`. Por eso conviene conservar el proyecto actual siempre que se pueda.

## Dónde están los datos
| Qué | Dónde |
|---|---|
| Estudios | Un `.json` por estudio en la carpeta compartida de Drive, con las fotos dentro |
| Textos, logo, técnicos y biblioteca de vídeos de ejercicios | `ajustes.json`, en la misma carpeta |
| Vídeos de Tracking y sus análisis | Subcarpeta «Vídeos» (`<vídeo>_tracking.json`) |
| Copia del código | Subcarpeta «Copia de seguridad de la web» |
| Copia local de trabajo | IndexedDB del navegador (`bikefit_db`) |

La copia del código **no** incluye los datos de los ciclistas. Son datos de salud: no los subas a un
repositorio ni se los pases a una IA.

## Servicios externos que usa
Todo lo demás va dentro de `index.html`.
- Google: inicio de sesión (`accounts.google.com/gsi/client`), selector (`apis.google.com/js/api.js`)
  y Drive API v3.
- MediaPipe Tasks Vision 1.2.3 desde jsDelivr (paquete de npm `@mediapipe/tasks-vision`) y modelo
  `pose_landmarker_heavy` desde `storage.googleapis.com/mediapipe-models`. Solo para la detección
  automática de Tracking. Direcciones en `MP_BASE` y `MP_MODELS`.
- Google Fonts (Roboto). Si falla, se usa otra letra.

## Mapa del código
| Parte | Dónde mirar en `index.html` |
|---|---|
| Campos de la ficha | `SECTIONS` (completa) y las secciones de la simplificada |
| Ajustes | `SETTINGS_DEF`, `SET_FIELDS` |
| Informe y PDF | `renderReport`, `downloadPDF` |
| WhatsApp, calendario, recomendaciones | `sendWhatsApp`, `calEv`, `REC_RULES` |
| Drive | objeto `GD`, funciones `drive…` |
| Cámara y nivel | objeto `CAM`, funciones `cam…` y `lvl…` |
| Ángulos y modelo de la bici | objeto `ANG`, `bikeMeasures`, `BIKE_SETS` |
| Tracking y pegatinas | objeto `TRK`, funciones `trk…` y `mk…` |
| Vídeos MJPEG de Kinovea | objeto `MJ` |
| Copia de seguridad del código | funciones `bk…` |
| Traducción al inglés | `W(es,en)`, `T()`, diccionario `I18N` |

## Publicar un cambio
En GitHub: *Add file → Upload files*, sube el `index.html` nuevo y confirma en `main`. GitHub Pages lo
publica en un par de minutos (conserva el archivo vacío `.nojekyll`). Recarga con Ctrl+F5. Para volver
atrás, sube una versión anterior desde el historial de GitHub o desde la copia de Drive.

© Todos los derechos reservados. Ver `LICENSE`.
