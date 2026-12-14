# Transparencia técnica, privacidad y seguridad — DriveSync PRO v2026.2.3

**Última revisión documental:** 14 de diciembre de 2026  
**Distribución descrita:** Windows x64, ZIP ligero de la release  
**Alcance:** revisión estática de los archivos de código fuente disponibles en `JeanDev09/DRIVESYNC-PRO`, rama `master`, y de la documentación pública de la release. Para esta revisión se tomó como referencia el commit fuente `4140334e88f78cd96a82197d625210116c536e0f` (rama `master`).

Este documento describe el comportamiento que se puede verificar en el código fuente revisado. No sustituye una auditoría independiente del ejecutable ni garantiza que cada archivo binario de una release corresponda a un commit concreto mientras no se publique una relación verificable entre ambos.

## 1. Cookies, sesiones de navegador y resolución de perfiles TikTok

La revisión del código de **v2026.2.3** cambia una parte importante de lo documentado para v2026.2.2: en el módulo actualizado `sync/tiktok.py` ya no se encontró el argumento `--cookies-from-browser`, ni una rutina que lea las bases de datos de cookies del navegador o las entregue a yt-dlp. Por tanto, no corresponde mantener la afirmación anterior de que la extracción del catálogo activa automáticamente `--cookies-from-browser`.

### Microsoft Edge mediante CDP

Cuando la extracción directa no consigue resolver un perfil, DriveSync PRO puede recurrir a Microsoft Edge y al protocolo local Chrome DevTools Protocol (CDP):

1. Busca el ejecutable de Microsoft Edge en ubicaciones habituales de Windows.
2. Comprueba si ya existe una instancia Edge CDP utilizable en `127.0.0.1:9222`.
3. Si no encuentra una instancia válida, inicia Edge con un perfil separado de la aplicación en `%LOCALAPPDATA%\\DriveSyncPro\\TikTokEdgeCDP` y un puerto local disponible.
4. Abre o reutiliza una pestaña del perfil solicitado y consulta el HTML de la página para obtener `secUid` y `uniqueId`.
5. Valida que el WebSocket CDP use una dirección local (`127.0.0.1` o `localhost`). Si DriveSync inició el proceso Edge, intenta cerrarlo al terminar.

El código no consulta ni exporta archivos de cookies. Sin embargo, si se reutiliza una instancia Edge CDP que ya estaba abierta, la página puede reflejar la sesión que el usuario tenga iniciada en ese navegador. Si DriveSync inicia su propia instancia, utiliza el perfil aislado indicado arriba; no configura explícitamente la importación de las cookies del perfil personal.

**Qué significa para el usuario:**

- La resolución CDP se utiliza como alternativa cuando la extracción directa no logra resolver el perfil.
- La información que el código extrae de la página es `secUid` y `uniqueId`; no se encontró extracción de contraseñas ni lectura de bases de datos de cookies en el módulo revisado.
- El endpoint CDP se limita a direcciones locales y valida el destino WebSocket antes de conectarse.
- El perfil aislado de Edge se almacena localmente en `%LOCALAPPDATA%\\DriveSyncPro\\TikTokEdgeCDP`. Puede conservar datos del navegador entre ejecuciones; esta revisión no acredita que ese directorio se elimine automáticamente.
- Esta revisión se refiere al código fuente de v2026.2.3 y no constituye una auditoría dinámica de todas las interacciones de Edge o TikTok.

## 2. Conexiones externas

DriveSync PRO realiza conexiones a servicios externos para las funciones que dependen de licencias, cuotas, extracción de TikTok y preparación de dependencias.

| Servicio / destino | Finalidad identificada en el código revisado |
|---|---|
| `drivesync-api.streamifyplus.dev` | Validación de licencias DriveSync PRO y TikTok, consulta de suscripciones y sincronización de cuotas. |
| `www.tiktok.com` | Consulta de perfiles, descubrimiento de vídeos y solicitudes de extracción. |
| `127.0.0.1` / `localhost` | Comunicación HTTP y WebSocket local con Microsoft Edge mediante CDP para resolver perfiles TikTok; no es un servicio remoto. |
| `api.github.com` | Consulta de la última release de yt-dlp. |
| `github.com` | Descarga del ejecutable de yt-dlp desde sus releases oficiales y acceso a actualizaciones/repositorios cuando corresponda. |
| `www.python.org` | Descarga del paquete embebible de CPython 3.14.8 durante la preparación inicial del runtime. |
| `bootstrap.pypa.io` | Descarga de `get-pip.py` para instalar pip en el runtime. |
| PyPI | Instalación de los paquetes declarados en `requirements.txt`. |
| `www.gyan.dev` | Descarga del paquete ZIP de FFmpeg para Windows cuando se necesita y no hay una instalación utilizable. |
| `www.google.com` y `www.cloudflare.com` | Solicitudes HTTP HEAD para obtener la cabecera de fecha y calcular el día de las cuotas; Google también se usa en una comprobación de resolución/conectividad DNS. |

La tabla recoge los destinos identificados en los módulos revisados; no debe interpretarse como una lista exhaustiva de todo el tráfico que puedan generar Windows, Google Drive para escritorio, bibliotecas de terceros u otros componentes del equipo.

### Google Drive

Las funciones que trabajan con Google Drive requieren Google Drive para escritorio, según los requisitos publicados. El tráfico propio del cliente de Google Drive debe distinguirse de las conexiones de licencias y cuotas de DriveSync PRO. Este documento no atribuye a la API de DriveSync PRO el contenido sincronizado por el cliente de Google.

## 3. Datos enviados al servicio de DriveSync PRO

Los módulos de licenciamiento y cuotas revisados muestran los siguientes datos de aplicación:

### Validación de licencia DriveSync PRO

La solicitud de validación online incluye:

- Clave de licencia, normalizada a mayúsculas y sin espacios exteriores.
- HWID normalizado del equipo.

Las licencias históricas con formato V3 pueden validarse localmente mediante firma ECC, sin esa consulta online para la validación V3.

### Licencias de TikTok

Las operaciones de validación o activación de licencias TikTok incluyen:

- Clave de licencia TikTok.
- HWID normalizado.

La consulta de recuperación de una licencia asociada al equipo puede enviar únicamente el HWID.

### Sincronización de cuotas

La solicitud de sincronización incluye:

- HWID.
- Incremento de bytes contabilizados (`add_bytes`).
- Incremento de operaciones/descargas TikTok (`add_tiktok`).
- Incremento de operaciones FFmpeg (`add_ffmpeg`).

Estos contadores permiten mantener las cuotas gratuitas sincronizadas con el servicio remoto. El código también conserva información de uso en un archivo JSON local.

**Importante:** no sería preciso afirmar que DriveSync PRO no transmite ningún dato operativo. La sincronización de cuotas transmite los contadores anteriores junto con el HWID. En los payloads de esos módulos no se observaron nombres de archivos, rutas locales, vídeos ni el contenido de carpetas.

La ausencia de esos campos en los módulos revisados no constituye una garantía sobre todos los componentes externos o sobre el tráfico de Google Drive/TikTok.

## 4. Runtime y dependencias

La distribución ligera no incorpora el entorno Python completo. Durante la preparación inicial, `install_runtime.ps1`:

1. Descarga CPython embebible **3.14.8** desde python.org.
2. Descarga `get-pip.py` desde bootstrap.pypa.io.
3. Instala pip y los paquetes declarados en `requirements.txt`.
4. Prepara el entorno en `%LOCALAPPDATA%\DriveSyncPro\Python`.

El archivo `requirements.txt` revisado declara:

- `rich>=13.0,<15`
- `pywin32>=300` (solo Windows)
- `cryptography>=42.0`
- `packaging>=23.0`
- `websocket-client>=1.9.2`

Los rangos permiten que pip resuelva versiones compatibles disponibles al instalar; por tanto, la resolución de dependencias puede variar entre instalaciones. En v2026.2.3 se añadió `websocket-client>=1.9.2` a la lista declarada. El flujo CDP revisado en `sync/tiktok.py` implementa su cliente WebSocket local con la biblioteca estándar de Python; no se atribuye a `websocket-client` esa implementación.

### Componentes descargados bajo demanda

- **yt-dlp:** consulta GitHub Releases y descarga el ejecutable oficial cuando hace falta. El código comprueba que el archivo sea un ejecutable Windows y que su versión coincida con la release consultada.
- **FFmpeg para Windows:** descarga el ZIP `ffmpeg-release-essentials.zip` desde `gyan.dev` cuando no encuentra una instalación utilizable.

La preparación del runtime y los descargadores revisados no fijan ni comparan un SHA-256 esperado para el archivo de CPython, `get-pip.py` o el ZIP de FFmpeg. No debe afirmarse que esos archivos tienen verificación criptográfica de hash si no se incorpora y publica esa comprobación.

## 5. Procesamiento local y almacenamiento de datos

El procesamiento multimedia se realiza mediante componentes locales y dependencias ejecutadas en el equipo. Además de las comunicaciones online descritas en las secciones anteriores, DriveSync PRO conserva datos localmente para mantener el estado de las tareas, las cuotas y las funciones de TikTok.

La carpeta de datos de la aplicación se construye a partir de `%APPDATA%\DriveSyncPro`. En Windows, las ubicaciones identificadas en el código revisado incluyen:

| Ruta | Contenido identificado |
|---|---|
| `%APPDATA%\DriveSyncPro\sync_cache.db` | Base de datos SQLite de persistencia. Incluye planes y sesiones de sincronización, inventarios y metadatos de fuentes, rutas, estados de archivos, caché de carpetas y registros de copias de vídeo. Algunas tablas almacenan rutas de origen/destino, identificadores de destinatarios y hashes SHA-256. |
| `%APPDATA%\DriveSyncPro\quota.json` | Fecha y contadores locales de uso: bytes transferidos, operaciones TikTok y operaciones FFmpeg. |
| `%APPDATA%\DriveSyncPro\tiktok\license.json` | Caché de la suscripción TikTok: clave TK, nivel/plan, vencimiento y fecha de última comprobación. Se escribe como JSON local; el código revisado no cifra explícitamente este archivo. |
| `%APPDATA%\DriveSyncPro\tiktok\profiles\` | Cachés de perfiles TikTok, con metadatos y entradas de publicaciones (por ejemplo, identificadores, URLs y datos asociados devueltos por el extractor). |
| `%APPDATA%\DriveSyncPro\tiktok\archives\` | Historiales locales de publicaciones descargadas y publicaciones omitidas por perfil. |
| `%APPDATA%\DriveSyncPro\bin\yt-dlp.exe` | Ejecutable de yt-dlp descargado/administrado por la aplicación. |
| `%APPDATA%\DriveSyncPro\bin\ffmpeg.exe` | Ejecutable de FFmpeg descargado/administrado por la aplicación en Windows. |

**Implicaciones de privacidad:** la base de datos puede contener nombres de carpetas, rutas locales y metadatos vinculados a las operaciones del usuario. La caché TikTok conserva información de perfiles y publicaciones. La clave de suscripción TikTok se guarda en el archivo JSON indicado, por lo que un usuario con acceso a su perfil de Windows podría acceder a ese archivo. No se afirma que esos datos estén cifrados en reposo.

Los archivos locales anteriores no deben confundirse con los datos enviados a la API. En los módulos de licencias y cuotas revisados, los payloads remotos contienen los campos descritos en la sección 3; no se observó que adjunten la base de datos SQLite, los archivos de caché, los inventarios ni los vídeos.

Esto no equivale a afirmar que ningún dato sale nunca del equipo: la extracción de TikTok realiza solicitudes a TikTok (y puede usar cookies de navegador según la sección 1), mientras que las funciones de Google Drive utilizan el servicio/cliente correspondiente.

## 6. Distribución ligera y alcance de esta revisión

La release pública ofrece un ZIP ligero. El runtime Python y algunas dependencias se preparan o descargan durante el primer uso o cuando una función los necesita. Por ello, un análisis antivirus del ZIP inicial no representa por sí solo un análisis de todos los componentes que pueden descargarse posteriormente.

La revisión documental de v2026.2.3 se realizó sobre los archivos disponibles en la rama `master` del repositorio de código fuente, con referencia al commit `4140334e88f78cd96a82197d625210116c536e0f`, y sobre el ZIP de distribución cuyo SHA-256 se indica en la sección 7. La coincidencia del hash identifica el archivo analizado en VirusTotal, pero por sí sola no demuestra que el binario sea reproducible ni que corresponda exactamente al commit citado. No se publica aquí una prueba de compilación reproducible ni un manifiesto firmado que vincule cada componente del ZIP con ese commit.

## 7. Análisis antivirus de VirusTotal

Se incluyen los reportes facilitados para esta release. Los enlaces permiten consultar los resultados actuales directamente en VirusTotal. El SHA-256 identifica el ZIP de distribución; los otros dos enlaces son informes de análisis de archivos y no se presentan como hashes SHA-256.

| Archivo / componente analizado | Identificador disponible | Reporte |
|---|---|---|
| ZIP de distribución oficial v2026.2.3 para Windows x64 | SHA-256: `144498ff680deee12a4b09040fc12d74834547fe4dc7525ff118c4e7a19ed3c6` | [Ver análisis en VirusTotal](https://www.virustotal.com/gui/file/144498ff680deee12a4b09040fc12d74834547fe4dc7525ff118c4e7a19ed3c6/detection) |
| Python embebido | Informe de análisis de archivo (ID de análisis de VirusTotal) | [Ver análisis en VirusTotal](https://www.virustotal.com/gui/file-analysis/NjY1NDY4YjA2OTk2ZmMzOWEwMTViNzI3NmZkY2ZkZDc6MTc5NzI2NTYzOQ==/detection) |
| Motor anti-duplicado / descarga en `%APPDATA%\\DriveSyncPro` | Informe de análisis de archivo (ID de análisis de VirusTotal) | [Ver análisis en VirusTotal](https://www.virustotal.com/gui/file-analysis/YzJjNDRmMWQzMDc1ZDg5MDM3YTFkMzBlYmRhOWM0ZjQ6MTc5NzI2NjE5MA==/detection) |

Los resultados y el número de motores que detectan un archivo pueden cambiar con el tiempo a medida que VirusTotal y sus proveedores actualizan sus firmas. No se publica un recuento de detecciones en este documento porque debe consultarse en cada informe en el momento de la lectura. Tampoco se clasifica ninguna detección como falso positivo confirmado sin analizar el archivo y el veredicto del motor correspondiente.

**Limitaciones importantes:**

- Un resultado de 0 detecciones no demuestra que un archivo sea completamente seguro.
- Un resultado con una o más detecciones no demuestra por sí solo que el archivo sea malicioso.
- El análisis del ZIP inicial no cubre automáticamente los componentes descargados después desde Python.org, PyPI, GitHub o gyan.dev.
- El reporte del ZIP corresponde al SHA-256 indicado. Si el archivo cambia, debe analizarse su nuevo SHA-256.
- Los informes de análisis de Python embebido y del motor anti-duplicado/descarga deben interpretarse según el archivo y el resultado que muestra cada enlace; no se deduce un hash a partir del identificador del informe.
- No se recomienda subir a servicios públicos de análisis archivos personales como `sync_cache.db`, archivos de licencia o cachés de usuario. Los reportes de esta sección corresponden a componentes de distribución, no a datos privados del usuario.

## 8. Resumen para compradores

- En v2026.2.3, el módulo TikTok revisado no utiliza `--cookies-from-browser` ni lee bases de datos de cookies.
- La resolución alternativa de perfiles puede utilizar Microsoft Edge mediante CDP local; si reutiliza una instancia Edge ya abierta, la página puede reflejar la sesión activa de ese navegador.
- La API de DriveSync PRO recibe datos de licencia (clave y HWID) y datos de cuotas (HWID y contadores de uso).
- El ZIP ligero no contiene todo el runtime; algunos componentes se descargan desde los proveedores indicados cuando son necesarios.
- Si DriveSync inicia Edge para la resolución CDP, utiliza el perfil separado `%LOCALAPPDATA%\\DriveSyncPro\\TikTokEdgeCDP`.
- El procesamiento multimedia se realiza localmente, pero las funciones online se comunican con sus respectivos servicios.
- Esta página documenta el código fuente revisado y no sustituye una auditoría independiente del binario de la release.

## 9. Archivos de referencia revisados

Repositorio de código fuente: [JeanDev09/DRIVESYNC-PRO](https://github.com/JeanDev09/DRIVESYNC-PRO)

- `sync/tiktok.py` — resolución alternativa de perfiles TikTok mediante Microsoft Edge/CDP local, validación de `secUid`/`uniqueId` y flujo de catálogo. En v2026.2.3 no se encontró uso de `--cookies-from-browser`.
- `tests/test_tiktok_cdp.py` — pruebas unitarias del cliente CDP, resolución de perfiles y validación de respuestas.
- `licensing/validator.py` — validación online de licencias DriveSync PRO.
- `licensing/tiktok_license.py` — validación y recuperación de licencias TikTok.
- `quota/daily_tracker.py` — sincronización de contadores de cuotas.
- `install_runtime.ps1` — preparación de CPython y pip.
- `requirements.txt` — dependencias Python.
- `utils/ytdlp_installer.py` — descarga y validación de yt-dlp.
- `utils/ffmpeg_installer.py` — descarga de FFmpeg.
