# Implementación Android

## Objetivo: Open WebUI como una app Android

El objetivo general de Sakura OI Web (antes SakuraWebApp) es ofrecer Open WebUI como una aplicación Android completa y cómoda de usar, manteniendo la página dentro de un WebView propio en vez de abrirla como una pestaña de Chrome. Así, mientras Android mantenga vivo el proceso de la app, al volver a la app se conserva la página ya abierta y no se depende del ciclo de vida de una pestaña del navegador. Chrome puede descartar pestañas en segundo plano para liberar memoria y recargarlas al regresar.

La app habilita cookies y DOM storage, guarda/restaura el estado de navegación cuando Android recrea la actividad y recuerda la última dirección de Open WebUI. Desde la versión 0.2.6, al pasar a otra app inicia un servicio en primer plano con una notificación silenciosa; esto aumenta la prioridad del proceso para ayudar a conservar el WebView y la conexión. No reserva memoria ni garantiza que Android mantenga la página cargada: el sistema aún puede cerrar procesos si necesita recursos. Si eso ocurre, Sakura OI Web vuelve a mostrar su pantalla de carga y abre la última dirección guardada; la sesión y los datos del servidor son independientes de que la página siga cargada.

Sakura OI Web es la capa Android y Open WebUI sigue siendo el servidor que contiene la interfaz, cuenta, chats y configuración. La app no copia ni sustituye el perfil del servidor. Al iniciar una actividad nueva, abre directamente la última página de Open WebUI. Si la conexión falla de verdad, muestra un mensaje de error y ofrece reintentar.

## Compilar la app Android

Esta tabla distingue la versión de Android que puede instalar la app del SDK usado para compilarla:

| Configuración | Valor del proyecto | Significado |
|---|---:|---|
| Android mínimo (minSdk) | API 23 / Android 6.0 | Versión mínima admitida por el APK |
| Android objetivo (targetSdk) | API 36 / Android 16 | Comportamientos del sistema para los que se configura |
| SDK de compilación (compileSdk) | API 37 / Android 17 | SDK que debe instalarse para compilar; el teléfono no requiere Android 17 |
| Sakura Hanami Open WebUI | 1.0 Beta 009 (versionCode 78) | Versión actual del proyecto |
| Android Gradle Plugin | 9.4.1 | Plugin de compilación Android |
| Gradle Wrapper | 9.6.0 | Versión incluida y usada por el proyecto |
| Kotlin | 2.2.10 | Versión configurada del plugin de Kotlin |
| JDK para ejecutar Gradle | 17 | JVM usada por Android Studio/Gradle |
| Compatibilidad del código Java | 11 | Nivel de lenguaje configurado |

Instala Android Studio compatible con **Android Gradle Plugin 9.4.1**, JDK 17 y **Android SDK Platform API 37.0** desde **Tools → SDK Manager → SDK Platforms**. El proyecto declara `compileSdk { version = release(37) }`, que usa la plataforma base API 37.0. No hace falta instalar todas las plataformas de la lista: la entrada API 37.1 que aparece en tu captura es opcional y el proyecto no la fija. No necesitas instalar Gradle por separado; el wrapper usa Gradle 9.6.0. El teléfono Android 16 de referencia corresponde a API 36 y la app también tiene `targetSdk = 36`; Android SDK 37 se necesita en la computadora para compilar, no en el teléfono.

Abre en Android Studio la carpeta raíz del proyecto. En la pestaña **Terminal**, desde esa carpeta, ejecuta:

```powershell
.\gradlew.bat assembleDebug -PSAKURA_WEBUI_URL="https://<IP-o-host-del-PC>:8081/"
```

Reemplaza el marcador por la dirección HTTPS que el teléfono pueda alcanzar y quita los signos `< >`. No publiques una IP privada. La sección siguiente explica qué valores de host deben coincidir.

El APK se genera en `app/build/outputs/apk/debug/` (normalmente `app-debug.apk`). Si Android SDK Platform API 37.0 no aparece instalado, Gradle informará el error; instálalo en SDK Manager y ejecuta de nuevo el comando. API 37.1 y las plataformas API 36, 35 o anteriores no son requisitos de compilación para esta configuración. Si el servidor usa una CA local, sigue primero la guía [HTTPS y certificados](HTTPS.md) y agrega su certificado público al build local.

Desde la versión 0.6.0 la URL es opcional: si compilas sin ella (también con **Build → Build APK(s)**), la app abre su asistente de configuración la primera vez y guarda las direcciones en el teléfono. Las propiedades solo sirven para que vengan ya escritas.

Para no escribir la URL en cada compilación, guárdala en el archivo de propiedades de Gradle de tu usuario, `%USERPROFILE%\.gradle\gradle.properties` en Windows. Está fuera del repositorio, así que tu dirección no acaba en Git, y Android Studio la usa también con **Build → Build APK(s)** y el botón **Run**:

```properties
SAKURA_WEBUI_URL=https://<IP-o-host-del-PC>:8081/
# Opcionales:
SAKURA_WEBUI_LAN_URL=https://<IP-local>:8081/
SAKURA_VERSION_SUFFIX=c
```

Referencias oficiales: [compatibilidad de Android Gradle Plugin](https://developer.android.com/build/releases/about-agp), [JDK para builds Android](https://developer.android.com/build/jdks), [Android 16 / API 36](https://developer.android.com/tools/releases/platforms#android_16), [Android 17 / API 37](https://developer.android.com/about/versions/17/release-notes).

## Qué host/IP se configura

Se configura la dirección del equipo Windows donde corre Open WebUI, en HTTPS y puerto 8081; no la dirección del teléfono ni `127.0.0.1`. En la versión local se usaba una IP privada de LAN. El repositorio público la reemplaza por `https://open-webui.example:8081/` para no publicar la dirección doméstica.

Pasa tu host al compilar:

```powershell
.\gradlew.bat assembleDebug -PSAKURA_WEBUI_URL="https://<IP-o-host-del-PC>:8081/"
```

Gradle la incorpora en `BuildConfig.WEBUI_URL`; `MainActivity.kt` la usa para abrir Open WebUI y comprobar el origen del permiso del micrófono. Mantén esa dirección igual en `WEBUI_URL`, `CORS_ALLOW_ORIGIN`, el certificado TLS y el teléfono. Si cambias la dirección del PC, actualiza todos esos valores y vuelve a compilar.

## Ícono y logo de Sakura OI Web

Desde la versión 0.2.1 la app usa la identidad Sakura OI Web: una flor de cinco pétalos con el contorno en arcoíris y las letras **OI** en el centro. El arte original está en `assets/sakura-oi-web-original.png` y la versión recortada y cuadrada en `assets/sakura-oi-web-icon.png`. A partir de esa imagen se generaron:

- `app/src/main/res/drawable-nodpi/sakura_foreground.png`: primer plano del icono adaptable (Android 8 o posterior), con el logo dentro de la zona segura sobre fondo blanco.
- `app/src/main/res/mipmap-*/ic_launcher.webp` e `ic_launcher_round.webp`: iconos para versiones anteriores a Android 8, sobre un cuadrado redondeado y un círculo blancos.
- `app/src/main/res/drawable-nodpi/sakura_logo.png`: el logo que aparece en las pantallas de carga y de error de conexión.

El manifiesto selecciona `@mipmap/ic_launcher` y `@mipmap/ic_launcher_round`. La identidad anterior (la flor rosa) se conserva en `assets/sakura-original.png` y `assets/sakura-icon.png`.

<div align="center">
  <img src="images/launcher-preview.png" alt="Icono de Sakura OI Web en el cajón de apps de Android" width="160">
</div>

Para cambiarla desde Android Studio:

1. Clic derecho en `app/src/main/res` → **New → Image Asset**.
2. En **Icon Type**, selecciona **Launcher Icons (Adaptive and Legacy)**.
3. Elige tu PNG como imagen de primer plano y ajusta el recorte/tamaño.
4. Elige un color de fondo, revisa la vista previa y pulsa **Next → Finish**.
5. Revisa que el manifiesto siga apuntando a los recursos `ic_launcher`.

Para una imagen que se muestra en una pantalla, agrega el archivo a `app/src/main/res/drawable-nodpi/` (por ejemplo, `sakura_banner.png`) y cárgalo con `R.drawable.sakura_banner`. Mantén nombres de recursos en minúsculas, números y guion bajo. No uses la carpeta `mipmap` para imágenes normales.

## Micrófono: permiso Android y permiso WebView

Hay dos autorizaciones independientes: Android debe conceder `RECORD_AUDIO` a Sakura OI Web y el WebView debe aprobar la solicitud de origen web.

- `AndroidManifest.xml` declara `INTERNET`, `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS` y `POST_NOTIFICATIONS`. Para mantener Open WebUI activa al cambiar de app, también declara `FOREGROUND_SERVICE` y `FOREGROUND_SERVICE_SPECIAL_USE`, usados por `SakuraKeepAliveService` y su [aviso de conexión en segundo plano](#notificaciones-de-android).
- La app solicita `RECORD_AUDIO` en tiempo de ejecución mediante Activity Result API.
- `WebChromeClient.onPermissionRequest` valida que el origen coincide con el host HTTPS configurado y concede solo `RESOURCE_AUDIO_CAPTURE`. Las demás solicitudes se rechazan.
- `onPermissionRequestCanceled` limpia una solicitud pendiente.
- `mediaPlaybackRequiresUserGesture = false` permite que el audio generado por Open WebUI se reproduzca sin una segunda pulsación.
- Los errores TLS se cancelan; la app no acepta certificados inválidos a ciegas.

Concede también el permiso en Android: **Ajustes → Aplicaciones → Sakura OI Web → Permisos → Micrófono**. HTTPS con un certificado confiable es necesario para que el contenido web pueda acceder a dispositivos multimedia en WebView. Las reglas de origen seguro se describen en la [documentación de WebChromeClient](https://developer.android.com/reference/android/webkit/WebChromeClient).

## Selector de archivos e imágenes múltiples

Al tocar “Subir Archivos” en Open WebUI, la app abre el selector de documentos del sistema Android. No depende de un explorador incrustado en la página: la app conecta el WebView con el selector nativo mediante `WebChromeClient.onShowFileChooser`.

La app lanza `ACTION_OPEN_DOCUMENT` con `CATEGORY_OPENABLE`, tipo `*/*` y `EXTRA_ALLOW_MULTIPLE=true`. Al volver, procesa `ClipData` para varios elementos y `Intent.data` para un solo elemento, y entrega todos los URI al callback de la página. Android otorga acceso a los elementos que el usuario eligió, por lo que no se concede permiso general de almacenamiento. La elección del sistema admite seleccionar varias imágenes/archivos en una operación. Es el flujo recomendado de [ACTION_OPEN_DOCUMENT](https://developer.android.com/reference/android/content/Intent#ACTION_OPEN_DOCUMENT).

Para que la página pueda cerrar una vista previa de imagen a pantalla completa, el botón Atrás envía Escape a los diálogos web antes de navegar hacia atrás o cerrar la app.

## Notificaciones de Android

Cuando Sakura termina de responder y la app está en segundo plano, o estás en otro chat, aparece una notificación de Android con el título del chat y el inicio de la respuesta.

La captura siguiente es de la versión 0.2.6 y conserva el icono anterior. Desde 0.2.7, Android muestra el logo multicolor de Sakura OI Web como icono grande de la notificación.

<img src="images/notification.png" alt="Captura histórica 0.2.6 de la notificación Android; el icono se actualiza en 0.2.7" width="420">

Cómo funciona:

- Open WebUI ya avisa con la API de notificaciones del navegador (`new Notification(...)`), pero el WebView de Android no la implementa. `WebNotificationBridge.kt` inyecta un sustituto de `window.Notification` en la página que reenvía cada aviso a la app mediante una interfaz JavaScript, y la app lo publica en el canal **Mensajes de Sakura (sin sonido)**. El icono grande muestra `sakura_logo.png`; el icono pequeño de la barra de estado es monocromo por diseño de Android.
- El puente solo responde mientras el WebView muestra el origen HTTPS configurado en `SAKURA_WEBUI_URL`.
- Open WebUI guarda el ajuste de notificaciones en el servidor, por usuario. Si ya lo activaste en otro navegador, la página nunca pide permiso en el teléfono, así que la app solicita `POST_NOTIFICATIONS` por su cuenta la primera vez que carga Open WebUI (Android 13 o posterior).
- Al volver a Sakura, el servicio de conexión en segundo plano se detiene. Los avisos de respuesta no se borran automáticamente; puedes abrirlos o descartarlos desde Android.
- **El sonido es independiente:** el ajuste **Notificación Sonora** de Open WebUI controla la reproducción de audio de la página. No debe desactivar los avisos nativos de Android. El canal **Mensajes de Sakura (sin sonido)** es silencioso y visible; el interruptor **Notificaciones del Navegador** de Open WebUI debe permanecer activado.
- Desde 0.2.7, el canal de respuesta es nuevo porque Android fija el sonido al crear cada canal. Si tenías un canal anterior, los avisos nuevos usan **Mensajes de Sakura (sin sonido)** en Ajustes de Android → Aplicaciones → Sakura OI Web → Notificaciones.
- `SakuraKeepAliveService.kt` mantiene el proceso de la app en primer plano mientras el WebView queda detrás de otra app. Android exige una notificación visible para este servicio; el canal **Conexión en segundo plano** es silencioso y de prioridad baja.
- Tocar una notificación abre la app donde la dejaste. Open WebUI no indica en el aviso a qué chat corresponde, así que no se abre ese chat directamente.

Para activarlas:

1. Acepta el permiso de notificaciones cuando Android lo pida. Si lo rechazaste, actívalo en **Ajustes → Aplicaciones → Sakura OI Web → Notificaciones**.
2. En Open WebUI, activa **Ajustes → Interfaz → Notificaciones del Navegador**. **Notificación Sonora** es opcional y no afecta a los avisos de Android.

El servicio se inicia mientras la actividad aún está visible y se detiene al volver, conforme a las restricciones de Android para iniciar servicios en primer plano desde el fondo. Reduce la probabilidad de que el sistema mate el proceso y desconecte el WebView, pero no lo impide ni reserva RAM; cerrar la app desde recientes o aplicar restricciones agresivas de batería también puede interrumpir la sesión. Este aviso no usa sonido ni vibración y puede aumentar ligeramente el consumo mientras Sakura está fuera de pantalla. Para avisos garantizados incluso con la app cerrada harían falta notificaciones push desde el servidor; este proyecto no las implementa.

Si no aparecen, filtra Logcat por la etiqueta `SakuraWebApp`: el puente registra cuándo descarta un aviso y si fue por el origen o por el permiso.

## Teclado, tamaño y navegación

- Al cambiar de app y regresar no se reserva espacio para el teclado hasta que la ventana vuelve a tener el foco (`returningToScreen`): Android puede entregar todavía la altura del teclado de antes de salir. Al salir, el cuadro suelta el cursor y el teclado se cierra; cuando el teclado empieza a esconderse, la página ocupa su espacio de inmediato (`WindowInsetsAnimationCompat`), y el WebView se pausa 200 ms después para quedar dibujado a su tamaño. El fondo detrás de la página toma el color de la página.
- `onRenderProcessGone`: si Android cierra el proceso que dibuja la página (o falla), la app guarda el chat abierto, destruye el WebView y reconstruye la pantalla en ese chat, en lugar de cerrarse. El proceso de la página conserva prioridad alta en segundo plano (`setRendererPriorityPolicy(RENDERER_PRIORITY_IMPORTANT, false)`).

- El Activity usa `windowSoftInputMode="adjustResize|stateAlwaysHidden"`.
- El cuadro de mensaje solo toma el cursor cuando lo tocas. Open WebUI lo enfoca al cargar, al abrir o crear un chat, al terminar una respuesta y al volver a la app; `NO_AUTOFOCUS_JS` (en `MainActivity.kt`) ignora esas llamadas a `focus()` sobre el cuadro, para que el teclado no llegue a abrirse, y si el cuadro recibe el cursor de otra forma se lo quita y cierra el teclado (`SakuraApp.hideKeyboard`), salvo que el último toque o tecla haya sido en el cuadro o sus botones. Al cerrar el teclado el cuadro suelta el cursor. El Activity usa `stateAlwaysHidden`. Otros campos (editar un mensaje, notas, buscador) no se tocan, y no se aplica al compartir texto ni con `?q=`.
- Excepción: **Nuevo** del widget y el acceso directo **Chat nuevo** llevan `IncomingIntents.EXTRA_FOCUS`; cuando el chat nuevo está en pantalla, `FOCUS_COMPOSER_JS` pone el cursor en el cuadro, `SakuraApp.showKeyboard` abre el teclado y durante 3 segundos lo devuelve si Open WebUI vuelve a dibujar el cuadro (deja de hacerlo si tocas otra cosa).
- Los insets de Android se aplican al WebView y a las pantallas de carga para que el teclado no tape el compositor.
- `settings.textZoom = 120` y `setInitialScale(110)` mantienen el tamaño de lectura ampliado.

## Descargas

El WebView de Android no descarga archivos por sí mismo. Open WebUI guarda las imágenes y los archivos exportados con la librería file-saver, que crea un enlace `<a download>` con una URL `blob:` y le hace clic; en Chrome eso inicia la descarga, pero en un WebView no pasa nada si la app no lo maneja.

Desde la versión 0.2.9, `DownloadBridge.kt` instala en la página un script que detecta esos enlaces (con URL `blob:`, `data:` o del propio servidor), lee el archivo y lo pasa a la app como `window.SakuraDownloads`. La app lo guarda en **Descargas/Sakura OI Web** mediante MediaStore y muestra un aviso con el nombre del archivo. Las descargas http(s) que llegan al WebView por otra vía se envían al gestor de descargas de Android con las cookies de la sesión.

- En Android 10 o posterior no se necesita ningún permiso.
- En Android 9 o anterior la app pide `WRITE_EXTERNAL_STORAGE` la primera vez; después hay que volver a tocar **Descargar**.
- Solo la página del servidor configurado en `SAKURA_WEBUI_URL` puede guardar archivos.
- Desde la versión 0.3.0, cada archivo se guarda con un nombre único: la fecha (`yyyyMMdd`) más cuatro letras o números al azar, por ejemplo `20261108Bn21.png`. La extensión se toma del nombre que propone la página o, si no tiene, del tipo del archivo.
- El visor de imágenes de Open WebUI usa una librería de zoom con los dedos que cancela el inicio de cada toque, y Android no convierte ese toque en clic. Desde 0.3.0, si un toque corto sobre un botón de un diálogo se cancela así, la app hace el clic; el zoom con los dedos no cambia.

## Enlaces externos

Desde la versión 0.2.8, `shouldOverrideUrlLoading` en `MainActivity.kt` revisa cada navegación de la página principal. Si el destino no es el servidor configurado en `SAKURA_WEBUI_URL`, la app no lo carga en el WebView: lo envía a Android con `Intent.ACTION_VIEW`, que lo abre en el navegador predeterminado (por ejemplo, Chrome). Así, una fuente citada en una respuesta o cualquier enlace a otro sitio no reemplaza Open WebUI, y al volver la app sigue en la misma página. Los enlaces con `target="_blank"` reciben el mismo trato.

- Las páginas del propio servidor siguen dentro de la app.
- Las redirecciones del servidor no se desvían, para no interrumpir un inicio de sesión que pase por otro dominio.
- `mailto:` y `tel:` abren la app de correo o de teléfono. Las descargas `blob:` y `data:` las sigue manejando el WebView.
- Si ninguna app puede abrir el enlace, aparece el aviso "No hay ninguna app para abrir este enlace."

## Barras del sistema y tema oscuro

La app dibuja su contenido detrás de la barra de estado (arriba, donde están la hora y las notificaciones) y de la barra de navegación (abajo, donde Android muestra la línea de gestos). Antes de la versión 0.2.1 esas dos franjas eran siempre blancas, así que al cambiar Open WebUI al tema oscuro quedaban dos bandas blancas arriba y abajo.

Ahora `PageThemeBridge.kt` instala en la página un pequeño script que detecta el color de fondo que Open WebUI pinta arriba y abajo de la pantalla y se lo pasa a la app como `window.SakuraTheme`. La app colorea cada franja con ese color y elige iconos claros u oscuros según el contraste. El script vuelve a medir cuando cambia el tema en Open WebUI (**Ajustes → General → Tema**), cuando cambia el modo oscuro del sistema y una vez por segundo, por si la página cambia sin aviso. Solo la página de Open WebUI configurada en `SAKURA_WEBUI_URL` puede cambiar estos colores.

Desde 1.0 Beta 008 el script envía el color de los bordes (leído del CSS) en el mismo cuadro en que cambia, y mientras algo se desliza o se desvanece (`transitionrun`/`animationstart`) lo sigue cuadro a cuadro hasta 1,2 s: la barra cambia a la vez que la página. La app lee los píxeles reales con `PixelCopy` solo cuando la página lleva 180 ms quieta, y recuerda qué color de pantalla corresponde a cada color del CSS (`edgeLooks` en `MainActivity`) para acertar desde el primer cuadro la próxima vez.

Las pantallas de carga y de error, y la ventana que Android muestra mientras abre la app, siguen el modo claro u oscuro del teléfono.

<div align="center">
  <img src="images/dark-mode.png" alt="Open WebUI en tema claro y en tema oscuro, con las barras del sistema del mismo color que la página" width="480">
</div>
- Atrás cierra primero la vista de imagen/diálogo web y luego usa el historial del WebView.

## Carga y error de conexión

Desde la versión 0.3.2 la app no tiene pantalla de carga propia: al abrirla se muestra Open WebUI directamente, con el fondo del tema del teléfono mientras llega la página. El logo y el círculo que puedan verse al principio son la carga del propio Open WebUI; el instante con el icono de la flor es la pantalla de inicio que Android muestra en todas las apps desde Android 12.

La pantalla “No hay conexión con Sakura” aparece ante un error real del documento principal: sin red, servidor inalcanzable, error de DNS o de certificado, o una respuesta 5xx. Una conexión lenta no la provoca. Desde 1.0 Beta 008 también la muestra un vigilante de carga: 12 s después de empezar una página revisa (`PAGE_DRAWN_JS`) que Open WebUI haya dibujado algo usable; si no, pregunta a `/health` del servidor. Si no contesta, muestra esta pantalla; si contesta, espera otros 12 s. Si la página no responde a la revisión en 5 s, cuenta como colgada. El botón **Reintentar** (negro con la flecha blanca, o blanco con la flecha negra en modo oscuro) vuelve a cargar la página; la flecha gira hasta que carga o vuelve a fallar.

<img src="images/connection-error.png" alt="Pantalla de error de conexión y botón para reintentar" width="240">

### Tiempo de apertura

- Los archivos de Open WebUI en `/_app/immutable/` llevan un hash en el nombre y nunca cambian, pero el servidor los envía sin caché ni compresión. `ImmutableAssetCache.kt` los guarda en la caché de la app la primera vez y los sirve desde el teléfono en `shouldInterceptRequest`; los que no se usan en 30 días se borran. En las pruebas, cada arranque pasó de descargar 812 KB a 52 KB.
- Buena parte de la espera es del servidor: Open WebUI no muestra el chat hasta tener la lista de modelos, y por defecto la vuelve a pedir a todas las conexiones en cada carga. Activar **Panel de administración → Ajustes → Conexiones → Cachear lista de modelos** redujo esa petición de 2.6 s a 0.24 s y el arranque completo de unos 10 s a unos 7.5 s. Los modelos nuevos de un servidor no aparecerán hasta reiniciar Open WebUI o volver a guardar las conexiones.

El teléfono tiene que alcanzar el servidor: la IP local no funciona por datos móviles salvo que el servidor esté expuesto de forma segura o haya VPN/ruta. El texto de conexión no inicia el servidor.

## Configuración inicial y Ajustes del teléfono

Si la app no tiene ninguna dirección, `MainActivity` abre `ConnectionActivity` en modo asistente, con el diseño "Conexión inicial":

1. **Conexión:** dos tarjetas, **En casa** (IP local y puerto) y **Fuera de casa** (opcional). **Probar conexión** consulta `/health` de cada dirección y muestra *Probando…*, *Conectado* o el motivo (*No responde*, *Dirección no encontrada*, *Certificado no válido*…). **Guardar e iniciar** solo se activa cuando al menos una responde. Se asume HTTPS si no se escribe `http://`.
2. **Permisos (`PermissionsActivity`):** Notificaciones, Micrófono y Asistente del teléfono (opcional), cada uno con su botón y la marca *Concedido*. Si se rechazó un permiso, el botón abre la página de la app en los ajustes de Android.

Las direcciones se guardan en el teléfono (`ServerAddress`). Después se cambian en **Ajustes del teléfono** (`SettingsActivity`), que también reúne permisos, asistente y “Oye, Sakura”. Se llega desde:

- el menú de tu usuario en Open WebUI: la app añade **Ajustes del teléfono** encima de *Settings*;
- el acceso directo **Ajustes** del icono;
- la información de la app en Android (**Ajustes adicionales en la app**);
- el enlace **Configurar conexión** de la pantalla de error.

Los textos están en español y en inglés (`values-en`) y siguen el idioma del teléfono.

## Red de casa y exterior

Con las dos direcciones configuradas, en Wi-Fi la app prueba primero la de casa (`/health`, 1,2 s como máximo) y, si no responde, usa la exterior. Al cambiar de red (Wi-Fi ↔ datos) vuelve a decidir y recarga la misma página en la otra dirección. Como el navegador guarda la sesión por separado para cada dirección, `SessionSync` copia el token de Open WebUI de una a otra para no tener que iniciar sesión dos veces; si cierras sesión donde se guardó, la copia se borra. La dirección de casa solo se usa cuando ya existe una sesión que copiar.

La dirección de casa necesita HTTPS con un certificado en el que confíe el teléfono (ver [HTTPS y certificados](HTTPS.md)), y debe figurar en `CORS_ALLOW_ORIGIN` de Open WebUI junto a la exterior.

## Integración con Android

- **Compartir con Sakura:** la app recibe `SEND`/`SEND_MULTIPLE` de texto, imágenes y documentos. El texto se escribe en un chat nuevo (`/?q=`) y los archivos (hasta 20 MB cada uno) se pegan en el cuadro de mensaje, que Open WebUI sube como cualquier archivo pegado.
- **Preguntar a Sakura:** un alias de la actividad con `PROCESS_TEXT` aparece en el menú de selección de texto.
- **Accesos directos** (`res/xml/shortcuts.xml`): Chat nuevo, Modo de voz (`/?call=true`), Último chat y Ajustes. Al abrir el modo de voz, la app pulsa sola la confirmación “Start a voice call…” de Open WebUI en cada carga de la página (también si se recarga al cambiar a la dirección de casa), durante 30 s como máximo.
- **Asistente del teléfono** (`VoiceAssistant.kt`): Android solo lista como asistente digital las apps con `VoiceInteractionService`, una sesión y un reconocedor; la sesión abre Sakura en modo de voz. Se elige en **Apps predeterminadas → Asistente digital**.

## Aviso sin conexión

- Si una carga falla (sin red, DNS, TLS, el servidor tarda demasiado o responde 5xx), o si Open WebUI abre su página `/error` porque no alcanza su servidor, aparece la pantalla «No hay conexión con Sakura» con **Reintentar**. `/error` nunca se guarda como última página y, mientras hay un error, no se guarda el estado del WebView: así, si Android cierra la app en segundo plano, al volver se carga de nuevo en lugar de restaurar la página de error de Android.
- Mientras el teléfono no tiene red aparece la barra “Sin conexión. Reconectando…”. Al volver la red, si la página había fallado, se reintenta sola. Open WebUI muestra además su propio aviso de reconexión.
- Desde 0.8.2 deslizar hacia abajo solo desplaza el chat; la app ya no recarga la página con ese gesto.

## “Oye, Sakura”

- **Que no se apague con el tiempo:** al encenderlo se pide quitar la restricción de batería (diálogo de Android; si no se quita, la pantalla lo avisa con **Quitar restricción**). `WakeWordService` revisa cada 30 s que esté escuchando y que el reconocedor siga recibiendo sonido (lo reinicia si lleva 45 s callado), y tras oír la frase vuelve a escuchar a los 10 s si Sakura no llegó a abrirse. En la compilación de depuración, `adb shell am broadcast -a com.sakura.webapp.debug.WAKE --ez heard true -n com.sakura.webapp/.WakeActivationTestReceiver` simula oír la frase.
Opcional y desactivado por defecto. Tiene pantalla propia (`WakeWordSettingsActivity`), que se abre desde la tarjeta «Oye, Sakura» de **Ajustes del teléfono** o tocando su notificación. Al activarlo descarga el modelo español pequeño de Vosk (unos 39 MB, con el avance en MB) y arranca `WakeWordService`, un servicio en primer plano de micrófono con una notificación permanente que incluye el botón **Hablar**. Escucha solo con la app en segundo plano y se pausa al abrirla, para que el modo de voz de Open WebUI pueda usar el micrófono. El reconocimiento funciona en el teléfono y no envía audio a internet, pero mantiene el micrófono escuchando y consume batería.

- **Frase y sensibilidad** (`WakePhrase.kt`): “Oye, Sakura”, “Hola, Sakura”, “Sakura, escucha” o una propia. El modelo no conoce la palabra “Sakura”, así que la frase se compara por cómo suena (“sacura”, “sa cura”, “zakura”…). La sensibilidad Estricta, Normal o Relajada fija cuánto tiene que parecerse.
- **Entrenar tu voz** (`VoiceTrainingActivity.kt`): dices la frase 5 veces y las transcripciones se guardan como variantes aceptadas; **Prueba en vivo** muestra lo que escucha y si se activaría, sin abrir nada.
- **Activación (1.0 Beta 004):** `ActivationView` dibuja el cristal (base translúcida y cuatro manchas `RadialGradient` elípticas: «Aurora Sakura» o «Aurora nocturna») sobre `FLAG_BLUR_BEHIND`, el logo (`sakura_logo`, 36 % del ancho, con halo; fundido seno de entrada 300–1300 ms y de salida 800 ms, sin escalar), el bokeh (cuadrícula de 6 × 5 con el centro libre, cada luz con su `RadialGradient`, viento y vaivén; al salir una, la siguiente entra en la columna con menos) y la línea como neón vivo (borde rosa oscuro, brillo que respira y núcleo en 20 tramos cuyo color fluye). Al soltarla, el logo se va en 800 ms y lo demás de 300 a 800 ms.
- **Modo voz de borde a borde:** `MainActivity.underBar` mete la página 2 dp debajo de las barras (que ahora se dibujan encima con `bringToFront`), para que el borde fino que Open WebUI pone en el panel de voz no se vea.
- **Activación (1.0 Beta 003):** `WakeActivation.run` toca el tono, abre Sakura y pone la animación en el mismo instante. `ActivationView` dibuja un velo (niebla rosada o grafito) que entra en 500 ms junto con `FLAG_BLUR_BEHIND` y `blurBehindRadius` animado (Android 12+, si `isCrossWindowBlurEnabled`), 9 pétalos abstractos que caen girando y la línea de los bordes; espera a `appShown()` (Modo voz con micrófono, como mucho 16 s; un error de conexión lo llama enseguida) y se desvanece en 450 ms. Lo de abajo describe la versión anterior.
- **Activación** (`WakeActivation.kt`): con **Mostrar sobre otras apps** concedido suenan el tono «Marimba de madera» (`res/raw/oye_sakura_activacion.wav`, 0.6 s) y una vibración ligera, y una línea Rosa Sakura con borde rosa oscuro nace arriba al centro y recorre los dos bordes (0–800 ms, `cubic-bezier(.6,.05,.3,1)`), sin logo. El aro se queda completo hasta que Modo voz abre el micrófono (`MainActivity.waitForVoice` consulta `__sakuraMic.live()` cada 150 ms; como mucho 6.5 s) y se desvanece en 400 ms mientras `voice_grow.xml` hace crecer Modo voz (0.86 → 1). Con las animaciones del sistema apagadas solo brilla el borde. La app arranca desde el primer cuadro, debajo de la animación; la animación va en un hilo propio para no congelarse mientras arranca el WebView. Sin ese permiso aparece una notificación que hay que tocar.
- **Micrófono libre al salir:** `MIC_WATCH_JS` guarda los flujos de micrófono que abre la página. Cuando la app deja la pantalla (`onStop`), cuelga una llamada de modo voz con el botón «Finalizar llamada» de Open WebUI y detiene el micrófono, para que «Oye, Sakura» pueda oír la frase de inmediato.
- **Rapidez:** si Open WebUI ya está cargado, el modo de voz se abre dentro de la página (el enrutador de SvelteKit toma el enlace `/?call=true`), sin recargar. Atrás en la primera pantalla manda la app al fondo para conservar la página, y el servicio carga el motor web al arrancar.
- La app acepta sola el aviso de Open WebUI “¿Iniciar una llamada de voz con tu micrófono?” en cualquier página en cuanto aparece, y quita `?call` y `?models` de la dirección.

## Widget, ajuste rápido y audífonos

- **Widget, Hanami** (1.0 Beta 001): cristal `widget_glass` (blanco 72 % / grafito 70 %), micrófono `widget_mic` (grafito / blanco), la fila con los demás modelos (lugares de 48 dp; tocar uno manda `ACTION_SELECT` al propio `VoiceWidgetProvider`, que cambia el modelo sin abrir la app) y el aviso «Tu PC no responde» (`PcStatus` en `QuickVoice.kt`: `GET /health` en cada dirección, cada 30 min con `updatePeriodMillis`, con **Reintentar** (`ACTION_RETRY`) y cuando falla la carga de la página; `SessionSync` lo marca como respondiendo). Sakura, Lain y Yoko van siempre primero si el servidor las tiene (`ChatModels.fetchAll`). Lo de abajo describe la versión anterior y sigue valiendo para la elección de tamaños.
- **Widget** (`VoiceWidgetProvider` en `QuickVoice.kt`; diseño "Widgets · 1, 3 y 8 modelos, con Notas y Calendario"): nace en 4 × 2 y el tamaño real elige el diseño: en Android 12 o superior `VoiceWidgetProvider.update` entrega todos (`RemoteViews` con un mapa de tamaños: chico 140 × 110 dp, mediano de 150 a 300 × 50 dp según los botones, grande sin fila 250 × 140 dp y grande con fila 246 a 334 × 200 dp según los avatares) y el launcher muestra el más grande que cabe; en versiones anteriores decide con `OPTION_APPWIDGET_MIN_WIDTH` y `MAX_HEIGHT` (menos de 120 dp de alto, el mediano `widget_medium.xml`; menos de 250 dp de ancho, el chico `widget_small.xml`; si no, el grande `widget_large.xml`). El grande muestra la fila de avatares de los modelos (lugares de 42 dp, hasta 7, el último «+N» si no caben; se oculta con un solo modelo o con menos de 200 dp de alto) y la barra Nuevo · Calendario · Notas · Último; el mediano muestra los botones redondos que quepan. Los colores siguen el tema del teléfono (`values-night/widget_colors.xml`); el fondo tiene 80 % de opacidad y la barra y los botones 85 %, como los widgets del sistema; Android no permite desenfocar el fondo de un widget, así que detrás se ve nítido.
- **Modelos** (`ChatModels.kt`): los modelos fijados en Open WebUI (`ui.pinnedModels` de `/api/v1/users/user/settings`), en ese orden y entre los visibles de `/api/models`, con la sesión guardada; si no hay ninguno fijado, el widget muestra solo su propio modelo. La lista se guarda y se vuelve a leer cuando `SessionSync` ve la sesión (cada 30 min como máximo), al abrir el selector y cuando Android actualiza el widget; si cambió, los widgets se redibujan. Cada widget guarda su modelo. El nombre (▾) o «+N» abre `WidgetModelPickerActivity` («¿Con quién quieres hablar?», cuadrícula de cinco columnas); un avatar de la fila abre un chat nuevo con ese modelo (`?models=<id>`) y `MainActivity` lo guarda como modelo del widget. Calendario y Notas abren `/calendar` y `/notes`.
- **Ajuste rápido** (`VoiceTileService`): “Hablar con Sakura” en el panel de notificaciones; en Android 13 o superior la pantalla «Oye, Sakura» lo agrega con un toque.
- **Audífonos:** con Sakura como asistente digital, `VOICE_COMMAND` y `VOICE_SEARCH_HANDS_FREE` abren el modo de voz.
- **Prueba sin voz:** la compilación de depuración trae `WakeActivationTestReceiver`, que reproduce la activación con `adb shell am broadcast -a com.sakura.webapp.debug.WAKE -n com.sakura.webapp/.WakeActivationTestReceiver`. Solo responde a quien tiene el permiso `DUMP` (adb).

- **Widgets W1 a W10** (1.0 Beta 016): `VoiceWidgetProvider` entrega cuatro diseños por tamaño (`RemoteViews` con mapa de tamaños en Android 12+: 4 × 1 `widget_w1`, 4 × 2 `widget_w2`, 4 × 3 `widget_w3` y 4 × 4 `widget_w4` con lista desplazable `AgendaWidgetService`). Muestran la foto del modelo (de Open WebUI, `ChatModels.syncArt`), su descripción, el micrófono y la tarjeta **Pendientes** de la Agenda guardada en el teléfono (`AgendaWidget`): el círculo completa la tarea sin abrir la app (pasa por `AgendaWidgetActionActivity`, invisible, en vez de un *trampoline*), la fila abre la tarea y «+ Tarea» abre una hoja rápida. Sin conexión con el servidor (`PcStatus`) muestran «Sin conexión con tu PC» con **Reintentar**, la foto en gris y la Agenda, que sigue funcionando; las tareas sin enviar dicen «por enviar».

## Agenda con y sin conexión (1.0 Beta 016)

- **Cuál se abre:** `AgendaActivity` decide al abrirse. Si el servidor respondió en los últimos 2 minutos (`PcStatus.answeredRecently`) y hay red, abre la Agenda web dentro de la app (`ACTION_CALENDAR_WEB`, sobre la pantalla principal que ya existe). Si no, se muestra la Agenda del teléfono y, si su primera sincronización responde en 8 s y aún no la tocaste, pasa sola a la web. La pantalla de conexión ofrece **Abrir mi agenda**, que siempre abre la del teléfono. Así el diseño de la Agenda vive en la web y la vista del teléfono solo hace falta sin conexión.
- **Copia en el teléfono:** `AgendaStore` (SQLite) guarda tareas, etiquetas, calendarios y eventos completos y una cola de cambios sin enviar (varios cambios a una tarea se juntan). `AgendaSync` los manda en `POST /static/sakura-agenda/sync` (sesión de Open WebUI) al abrir, un momento después de cada cambio, cada 15 minutos con red (`JobScheduler`) y al volver la red. Gana el cambio más reciente; nada se borra de verdad (`borrada`). Los eventos editados o eliminados sin red van en `eventos_cambios` y el servidor los aplica antes de responder. La tarea que se repite crea la siguiente con el mismo id que le daría el servidor, así no se duplica.
- **Diseño** (lienzo «AGE · Agenda 1 y 2 de 2»): una sola pieza por estado: barra del color del calendario (punteada sin calendario), círculo negro (rojo si está vencida, verde con ✓ si está hecha), etiqueta **Pendiente / Vencida / Ahora / Hecha**, ☆ y «···». Mi día agrupa **Vencidas** (la más antigua primero), **Hoy**, **Próximos** por día y **Completadas**; Todas se divide por etiqueta con «Sin clasificar» al final. Calendario **Día / Semana (tres días) / Mes**. Los colores y estados están en `AgendaEstilo`, con las mismas reglas que la web.
- **Etiquetas:** la etiqueta es un calendario (`seccion_id` = `cal-<id del calendario>`); crear una etiqueta crea el calendario con `POST /api/v1/calendars/create`, por eso necesita conexión.
- **Recordatorios:** `AgendaAlarms` programa los avisos de tareas y eventos de los próximos 35 días con alarma exacta (`USE_EXACT_ALARM`, se reprograman al reiniciar el teléfono), con **Completar**, **En 10 min** y **Abrir**. El aviso `calendar.alert` que llega por UnifiedPush se reconoce y no suena dos veces.

- **1.0 Beta 017** (lienzo «AGE 2 de 2», AGE-24 a AGE-29, y PRP-24, 26 y 27):
  - **«Tu día»** (`tarjetaTuDia`): cuenta como la web (`detalleDia`): hoy, las tareas de Mi día (no las vencidas aún abiertas) y las hechas hoy, más los eventos del día con su círculo de hecho. Comprimida (barra fina) o abierta (`Medidor` de media luna y `Aro` por cada uno de los últimos 7 días); se recuerda cuál.
  - **Historial en el Mes:** cada día desde la primera tarea creada o completada (`inicioDatos`) lleva su `Aro`; bajo el mes, `filaResumenDia` abre `hojaDia` (hecho, no se hizo, comentario).
  - **Eventos nuevos sin red:** `AgendaStore.nuevoEvento` guarda una copia con id `tmp-…` y manda `op: crear` con `id_local` en `eventos_cambios`; cuando el servidor responde `eventos_ids_nuevos`, la copia temporal se quita y llega el evento real. Editar o eliminar un evento aún no enviado cambia o quita su `crear`.
  - **Etiquetas:** editar usa `POST /api/v1/calendars/{id}/update` y eliminar `DELETE /api/v1/calendars/{id}/delete` (con conexión); ocultar del calendario se guarda en el teléfono (`AgendaStore.ocultarCalendario`) y saca sus eventos y tareas de Día, Semana y Mes.
  - **Selectores:** `calendarioPicker` y `horaPicker` son hojas propias (grafito); `horaEscrita` acomoda lo escrito y redondea a 5 minutos.

## Batería en segundo plano (1.0 Beta 016)

- **1.0 Beta 020:** `MainActivity.recheckPage` corre la revisión del vigilante (`checkLoad` con `PAGE_DRAWN_JS`) sobre la página ya cargada, 2,5 s después de `onResume` y de perder la red (`setOnline(false)`): antes solo se armaba al empezar una carga. Si no hay nada dibujado y el servidor no responde, `handleMainFrameFailure` muestra la pantalla de conexión. Esa pantalla suma la píldora **Ajustes de la app** (`SettingsActivity`) bajo **Abrir mi agenda** (`connection_open_agenda`, `connection_app_settings`).
- **1.0 Beta 019:** `DownloadBridge.fileNameFor` respeta el nombre pedido cuando sigue el formato de Sakura (`SAKURA_NAME`: `Imagen|Video|Canción NNNN - Título - AAAA-MM-DD.ext`); el tema lo arma con el consecutivo de `/static/sakura-descargas.json`. Cualquier otro nombre sigue siendo `downloadKey()`.
- **1.0 Beta 018:** `WakeWordService` descansa (`resting`, aparte de `paused`) con la pantalla apagada salvo **Escuchar con la pantalla apagada** (`WakeWordModel.listensWithScreenOff`), con el ahorro de energía o con menos del 15 % sin cargar; sigue `SCREEN_ON/OFF`, `POWER_SAVE_MODE_CHANGED` y la batería, suelta el micrófono al descansar y la notificación lo dice. `AgendaSync` usa el trabajo 4203 cada 30 min con `setRequiresBatteryNotLow` (cancela el 4201 de 15 min) y espera 8 s / 15 s. Widget: tamaños 50 / 110 / 175 / 250 / 340 dp con `widget_w3c` y `widget_w4c` (fila de escribir y hablar, lista de Pendientes que llena el resto, acciones); los aros son `widget_w_check_ink` y `widget_w_check_vencida` (teñir un aro con `setColorFilter` lo rellenaba).

- `PageSleep`: 10 minutos después de salir de la app, `MainActivity` pausa los temporizadores del WebView (`pauseTimers`) y detiene el servicio de primer plano; si un modelo está respondiendo espera más (revisa el chat). Al volver, `onStart` los reanuda.
- `WakeGate`: «Oye, Sakura» lee el micrófono y solo pasa el audio al reconocedor de Vosk cuando el nivel indica que puede haber voz.

## Canal privado de compilaciones «c» (1.0 Beta 016)

- Una compilación personal (sufijo «c») también revisa `/static/sakura-app/personal.json` en el servidor de Open WebUI, con la sesión guardada. Si hay una «c» más nueva, `UpdatePrompt` la ofrece; `Updates.installPersonal` la descarga, compara su SHA-256 con el de `personal.json` y la instala con `FileProvider`. El servidor solo la entrega con sesión.

## Bloqueo con huella

`AppLock.kt`, desactivado por defecto, en la tarjeta **Bloqueo con huella** de *Ajustes del teléfono*. Usa `BiometricPrompt` con huella, rostro o el bloqueo de pantalla (Android 10+) y la pantalla de PIN del sistema en Android 6 a 9; necesita un bloqueo de pantalla configurado. Cuenta las pantallas visibles de la app (`ActivityLifecycleCallbacks`): al cerrarse la última empieza el tiempo, y al volver después del retraso elegido (al instante, 1 o 5 minutos) `MainActivity` muestra “Sakura está bloqueada” y pide desbloquear. Activarlo o desactivarlo pide autenticarse. Mientras está bloqueada, un modo de voz pedido espera al desbloqueo, Ajustes también lo pide y la vista de recientes no muestra el chat (`setRecentsScreenshotEnabled`, Android 13+). Volver del selector de archivos propio no cuenta como salir.

## Avisos con la app cerrada

`PushNotices.kt` usa el protocolo de UnifiedPush por difusiones (`org.unifiedpush.android.distributor.REGISTER` y `org.unifiedpush.android.connector.*`), sin librerías. Una app distribuidora como **ntfy** mantiene una sola conexión para todas las apps y despierta a Sakura cuando llega un mensaje. Al activar **Avisar con la app cerrada**:

1. Sakura se registra con un token aleatorio y ntfy devuelve una dirección pública (por ejemplo, `https://ntfy.sh/up…`).
2. Con la sesión guardada, activa `ENABLE_USER_WEBHOOKS` en la configuración de administrador de Open WebUI (hace falta ser administrador).
3. Crea o actualiza el destino de notificación `sakura-oi-web` (`/api/v1/notifications/targets`) para `chat.finished` y `chat.failed` con entrega `away`, es decir, solo cuando no estás conectado.

`PushReceiver` descarta los mensajes cuyo token no coincide, muestra el título del chat y el inicio de la respuesta en el canal silencioso de la app y abre `/c/<id>` al tocarlo. Open WebUI no acepta direcciones privadas para los webhooks, por eso el distribuidor debe ser público; el texto de la respuesta pasa por ese servidor (ntfy.sh si no se cambia en ntfy). Al desactivarlo se borra el destino y se cancela el registro.

## Actualizaciones y firma

- `Updates.kt` consulta `releases/latest` de este repositorio una vez al día (si **Revisar cada día** está activo) y con **Buscar actualizaciones**. Compara el número de versión sin sufijo, así una compilación personal “0.8.0c” también recibe el aviso de 0.8.1, y desde 1.0 Beta 009 también el de la “0.8.0” publicada, la terminada (`Updates.isUpdate`); desde la 1.0 entiende las betas (“1.0 Beta 001” < “1.0 Beta 002” < “1.0”, etiquetas `v1.0-Beta-001`). `UpdatePrompt.kt` muestra “Hay una actualización”; **Actualizar** descarga el APK del Release con `DownloadManager` y abre el instalador (permiso `REQUEST_INSTALL_PACKAGES`; Android pide permitir instalar desde Sakura la primera vez).
- El build `release` usa R8 con reducción de recursos; `app/proguard-rules.pro` conserva los métodos `@JavascriptInterface` y las clases de Vosk/JNA, que se buscan por nombre. La librería de voz va comprimida (`useLegacyPackaging`) y el APK publicado solo trae `arm64-v8a` y `armeabi-v7a` (unos 6.6 MB); `assembleDebug` agrega `x86_64` para el emulador.
- El APK publicado se compila con `assembleRelease` y se firma con la llave indicada en `~/.gradle/gradle.properties` (`SAKURA_KEYSTORE_FILE`, `SAKURA_KEYSTORE_PASSWORD`, `SAKURA_KEY_ALIAS`, `SAKURA_KEY_PASSWORD`). Con esas propiedades, `assembleDebug` firma con la misma llave, así la versión personal y la publicada se instalan una sobre otra. Sin ellas, la depuración usa la llave de depuración de Android Studio y el release queda sin firmar. Guarda una copia de la llave: sin ella no se pueden publicar actualizaciones que se instalen encima.
- `network_security_config.xml` confía en los certificados del sistema y en los que el usuario instala en Android, así un servidor de casa con certificado propio funciona con el APK publicado.

## Recursos importantes del código

- `app/src/main/java/com/sakura/webapp/MainActivity.kt`: WebView, carga, archivos, micrófono y navegación.
- `app/src/main/java/com/sakura/webapp/WebNotificationBridge.kt`: notificaciones de Android para los avisos de Open WebUI.
- `app/src/main/java/com/sakura/webapp/SakuraKeepAliveService.kt`: mantiene el proceso con mayor prioridad y muestra el aviso silencioso mientras la app está en segundo plano.
- `app/src/main/java/com/sakura/webapp/WebShareBridge.kt`: `navigator.share` y `navigator.canShare` para la página (el WebView no los trae); guarda los archivos en la caché (`res/xml/shared_files.xml`, `FileProvider` con autoridad `<applicationId>.files`) y abre el menú de compartir de Android.
- `app/src/main/java/com/sakura/webapp/PageThemeBridge.kt`: color de las barras del sistema: el tema de Open WebUI como base y, cuando cambia algo en la página, el color leído de la pantalla junto a cada barra (`MainActivity.sampleEdgeColors`).
- `app/src/main/java/com/sakura/webapp/ImmutableAssetCache.kt`: guarda en el teléfono los archivos de Open WebUI que no cambian.
- `app/src/main/java/com/sakura/webapp/DownloadBridge.kt`: guarda en Descargas los archivos que Open WebUI descarga.
- `app/src/main/java/com/sakura/webapp/ServerAddress.kt` y `SessionSync.kt`: direcciones de casa y exterior y sesión compartida.
- `app/src/main/java/com/sakura/webapp/ConnectionActivity.kt`, `PermissionsActivity.kt`, `SettingsActivity.kt` y `SetupUi.kt`: asistente inicial y Ajustes del teléfono.
- `app/src/main/java/com/sakura/webapp/IncomingIntents.kt` y `ShareBridge.kt`: compartir, seleccionar texto y accesos directos.
- `app/src/main/java/com/sakura/webapp/VoiceAssistant.kt`: Sakura como asistente digital.
- `app/src/main/java/com/sakura/webapp/WakeWord.kt`, `WakePhrase.kt`, `WakeWordSettingsActivity.kt`, `VoiceTrainingActivity.kt` y `WakeActivation.kt`: “Oye, Sakura”.
- `app/src/main/java/com/sakura/webapp/QuickVoice.kt`, `ChatModels.kt` y `WidgetModelPickerActivity.kt`: widget, ajuste rápido y modelos.
- `app/src/main/java/com/sakura/webapp/SetupParts.kt`: piezas de diseño de las pantallas de «Oye, Sakura».
- `app/src/main/java/com/sakura/webapp/AppLock.kt`: bloqueo con huella.
- `app/src/main/java/com/sakura/webapp/PushNotices.kt`: avisos con la app cerrada (UnifiedPush).
- `app/src/main/java/com/sakura/webapp/AgendaActivity.kt`, `AgendaStore.kt`, `AgendaSync.kt`, `AgendaAlarms.kt`, `AgendaEstilo.kt` y `AgendaWidget.kt`: Agenda sin conexión, sincronización, recordatorios y la tarjeta Pendientes de los widgets.
- `app/src/main/java/com/sakura/webapp/PageSleep.kt` y `WakeGate.kt`: batería en segundo plano.
- `app/src/main/java/com/sakura/webapp/Updates.kt` y `UpdatePrompt.kt`: actualizaciones desde GitHub Releases.
- `app/src/main/AndroidManifest.xml`: permisos y Activity.
- `app/src/main/res/xml/network_security_config.xml`: CA aceptadas (sistema y las instaladas por el usuario).
- `app/build.gradle.kts`: versiones Android y URL de build.

## Teclado sin espacio blanco (1.0 Beta 002)

- `MainActivity` deja de saltar al tamaño final cuando aparece el teclado: con `WindowInsetsAnimationCompat` el margen de abajo de la página sigue la altura del teclado en cada cuadro de su animación (`followKeyboard`). Mientras dura, el listener de insets no toca ese margen (`keyboardAnimating`).
- Al cerrarse el teclado, la página toma su altura completa en `onStart` (`keyboardHiding`), detrás del teclado, porque el WebView tarda uno o dos cuadros en dibujar su nuevo borde.
- Lo que aún no está dibujado muestra `restBottomColor`: el color leído en el borde de abajo de la página con el teclado cerrado (lo que el teclado destapa). Ese color también va al fondo del WebView, a `contentRoot` y, con `applyBackdrop`, al fondo base de la página (`html, body`), que Open WebUI pinta blanco debajo del fondo de pantalla del tema.
- `FOCUS_COMPOSER_JS` deja de devolver el cursor al cuadro de mensaje si el usuario cerró el teclado (el `visualViewport` vuelve a crecer).
- Prueba: [`tools/keyboard-gap-test`](../tools/keyboard-gap-test/README.md) graba el emulador con `screenrecord` en cinco casos y busca franjas blancas planas a todo lo ancho en cada cuadro (OpenCV).

## Barra lateral en el teléfono (1.0 Beta 005)

- `PHONE_BUTTON_JS` (en `MainActivity`) agrega **Teléfono** a la fila de abajo del tema (`.sk-barra-fila`): copia en vivo el recuadro de `.sk-barra-buscar-arriba` (fondo, anillo, esquinas, letra y alto; desde 1.0 Beta 008) y el color de tinta de `#sidebar-calendar-button`, y se ordena con `order` (foto, Teléfono, Buscar) porque el tema vuelve a poner Buscar tras la foto. Al tocarlo llama a `SakuraApp.openSettings()`. En 1.0 Beta 007 centraba el contenido de **Buscar**; desde 1.0 Beta 008 ya no, porque el diseño nuevo del tema lo dibuja como campo alineado a la izquierda. Un `MutationObserver` lo repone cuando el tema redibuja la barra.
- En 1.0 Beta 005 el mismo script abría **Buscar** al deslizar hacia arriba en el panel de abajo; se quitó en 1.0 Beta 006 porque estorbaba al moverse entre los chats.
