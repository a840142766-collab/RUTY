# Ruta Incluyente

* **Nombre del equipo:** [PENDIENTE]
* **Campus:** [PENDIENTE]
* **Nombre de la app:** Ruta Incluyente
* **Repositorio oficial:** https://github.com/a840142766-collab/RUTY
* **Servidor en producción:** http://rutaincluyenteapp.ct.ws/index.html

---

## 1. Resumen ejecutivo

**Ruta Incluyente** es una aplicación móvil Android diseñada para mapear, reportar y validar en tiempo real barreras de accesibilidad urbana, como rampas obstruidas, banquetas dañadas u obstáculos en la vía pública. Ayuda a personas con discapacidad motriz o visual, adultos mayores y personas con movilidad reducida a desplazarse con mayor seguridad y autonomía. Es innovadora porque integra geolocalización GPS, evidencia fotográfica comprimida, validación comunitaria conectada a una base de datos MySQL en la nube y herramientas de accesibilidad nativas (alto contraste AAA, texto ampliado y lectura en voz alta).

---

## 2. Boceto y concepto

### El problema
En los entornos urbanos existen múltiples barreras físicas —vehículos estacionados sobre rampas peatonales, banquetas fracturadas por raíces, obras sin señalización o guías podotáctiles interrumpidas— que impiden el libre tránsito de personas con discapacidad. La falta de información actualizada obliga a las personas usuarias a exponerse a riesgos viales o a regresar por rutas inaccesibles.

### Propuesta de solución
**Ruta Incluyente** funciona como una plataforma colaborativa en tiempo real donde cualquier ciudadano puede registrar incidencias urbanas con fotografía y coordenadas GPS, consultar su nivel de gravedad en un mapa interactivo y validar de forma comunitaria si el obstáculo persiste o ya fue resuelto.

### Alineación con los Objetivos de Desarrollo Sostenible (ODS)
* **ODS 10 — Reducción de las desigualdades:** Promueve la igualdad de oportunidades y la autonomía de las personas con discapacidad mediante tecnología accesible que visibiliza las barreras que enfrentan diariamente en el espacio público.
* **ODS 11 — Ciudades y comunidades sostenibles:** Contribuye directamente a la creación de entornos urbanos y sistemas de movilidad seguros, inclusivos y accesibles para todas las personas.

---

## 3. Documentación funcional

1. **Mapa interactivo y filtrado por severidad (`Explorar`):** Visualiza las incidencias registradas mediante pines diferenciados por color y estado (*Bloqueo total*, *Paso con dificultad* y *Resuelto*), permitiendo filtrar los reportes en tiempo real.
2. **Registro de reportes con evidencia fotográfica y GPS (`+`):** Permite capturar una fotografía desde la cámara o galería, elegir categoría (*Rampas y cruces*, *Banquetas y superficie*, *Obstáculos en vía*, *Guía sensorial*), indicar el nivel de severidad, capturar coordenadas GPS automáticamente y guardar el reporte en la nube.
3. **Validación comunitaria (`Validar`):** Permite a otros usuarios confirmar que una barrera sigue presente (`Sigue aquí +1`, actualizando su estado de *Reportado* a *Confirmado*) o marcarla como `Resuelto` cuando el paso ha sido liberado.
4. **Tablero de impacto comunitario (`Impacto`):** Contabiliza en tiempo real el total de barreras activas frente a los pasos liberados gracias a la participación ciudadana.
5. **Herramientas de accesibilidad integradas (`Ajustes` y detalle de reporte):** Incorpora modo de Alto Contraste (AAA), escalado de texto grande (`A+`) y lectura en voz alta de los reportes en español.

---

## 4. Documentación técnica

### Arquitectura general
La solución opera bajo una arquitectura cliente-servidor dividida en tres capas:

1. **Cliente móvil Android (WebView nativo):** Aplicación Android desarrollada en Java (`com.example.ruty`) que encapsula la interfaz web, solicita permisos nativos del sistema operativo (cámara, almacenamiento y GPS) y gestiona las cookies de sesión requeridas por el servidor.
2. **Interfaz web adaptativa:** Aplicación de una sola página desarrollada en HTML5, CSS3 y JavaScript que realiza peticiones asíncronas (`fetch`) en formato JSON, comprime fotografías mediante HTML5 Canvas antes de subirlas y emplea la API nativa `SpeechSynthesis` para lectura en voz alta.
3. **Backend API REST y Base de Datos en la nube:** Servicios escritos en PHP alojados en InfinityFree (`rutaincluyenteapp.ct.ws`) conectados mediante PDO a una base de datos MySQL (`if0_43545630_rutaincluyente`):
   * `conexion.php`: Establece la conexión con MySQL, configura cabeceras CORS y crea automáticamente la tabla `reportes` si no existe.
   * `obtener_reportes.php`: Consulta y devuelve en JSON todos los reportes ordenados cronológicamente.
   * `crear_reporte.php`: Recibe los datos del reporte, decodifica la imagen Base64, la almacena en el directorio `/uploads` e inserta el registro en MySQL.
   * `validar_reporte.php`: Incrementa el contador de confirmaciones o cambia el estado del reporte a `Resuelto`.

### Stack tecnológico
* **Móvil:** Android SDK (Java), `WebView`, `CookieManager`, `ActivityResultContracts`.
* **Frontend:** HTML5, CSS3 (variables dinámicas para temas de accesibilidad), JavaScript (ES6+).
* **Backend:** PHP 8 (PDO) bajo arquitectura REST JSON.
* **Base de datos y hosting:** MySQL en InfinityFree (`sql308.infinityfree.com`).
* **Control de versiones y distribución:** GitHub y GitHub Releases (`.apk`).

### Cómo se integra Gemini en el flujo de la app
* **En el ciclo de desarrollo y despliegue:** Gemini se integró como asistente técnico para estructurar la arquitectura cliente-servidor, migrar el entorno local (XAMPP) a producción en InfinityFree, configurar permisos nativos y cookies en `MainActivity.java`, depurar la compilación del APK y generar la documentación técnica del proyecto.
* **En tiempo de ejecución dentro de la app:** `[PENDIENTE — actualmente la aplicación utiliza PHP/MySQL y Web Speech API para lectura de voz sin realizar llamadas directas a la API de Gemini en tiempo real]`.

---

## 5. Manual de usuario

### Paso 1: Descargar e instalar la aplicación
1. Ingresa al repositorio oficial en GitHub: `https://github.com/a840142766-collab/RUTY`.
2. Dirígete a la sección **Releases** (en el panel derecho) y descarga el archivo **`app-debug.apk`** de la versión `v1.0.0`.
3. Abre el archivo descargado en tu teléfono Android. Si el sistema muestra un aviso de seguridad, selecciona **Configuración**, activa **Permitir desde esta fuente** y toca **Instalar**.

### Paso 2: Primer inicio y permisos
1. Abre **Ruta Incluyente** desde el menú de aplicaciones de tu teléfono.
2. Cuando la aplicación lo solicite, toca **Permitir** para otorgar acceso a tu ubicación (GPS) y a la cámara.
3. Verifica que en la esquina superior derecha aparezca la etiqueta verde **`MySQL Activo`**, lo que confirma la conexión con la base de datos en la nube.

### Paso 3: Consultar reportes en el mapa
1. En la pestaña inferior **Explorar**, utiliza los botones superiores (*Todos*, *Bloqueo total*, *Paso difícil*, *Resueltos*) para filtrar las barreras registradas.
2. Toca cualquier pin en el mapa o el botón **Ver detalle y validar** en una tarjeta para revisar la ubicación exacta, ver la fotografía o escuchar la descripción en voz alta.

### Paso 4: Publicar un nuevo reporte
1. Toca el botón circular **`+`** en el centro de la barra inferior.
2. Toma una fotografía del obstáculo o selecciónala desde tu galería.
3. Escribe un título breve, elige la categoría y selecciona el nivel de impacto (*Bloqueo total* o *Paso con dificultad*).
4. Toca el botón **📍 GPS** para capturar tus coordenadas actuales y escribe la calle o referencia cercana.
5. Presiona **Publicar reporte**; la incidencia quedará publicada al instante para toda la comunidad.

### Paso 5: Validar o marcar como resuelto
1. Entra a la pestaña **Validar** en la barra inferior.
2. Si pasas por el lugar y el obstáculo continúa ahí, toca **`Sigue aquí`**. Si la rampa o banqueta ya fue liberada, toca **`Resuelto`**.

---

## 6. Accesibilidad e impacto

### Características de inclusión en el diseño
* **Modo Alto Contraste (AAA):** Disponible en la pestaña **Ajustes**, cambia la paleta visual a fondo negro puro con texto blanco y acentos amarillo brillante para personas con baja visión o sensibilidad a la luz.
* **Escalado de Texto Grande (`A+`):** Incrementa proporcionalmente el tamaño de toda la tipografía de la interfaz manteniendo la legibilidad de tarjetas y controles.
* **Lectura en voz alta:** Integración de síntesis de voz en español (`es-MX`) dentro de cada reporte para facilitar la consulta auditiva a personas con discapacidad visual.
* **Controles táctiles amplios:** Todos los botones y campos de formulario mantienen una altura mínima de `46px` para facilitar la interacción a personas con movilidad motriz fina limitada.

### Impacto esperado
**Ruta Incluyente** busca reducir la incertidumbre en los traslados diarios de personas con discapacidad y movilidad reducida, fomentar la corresponsabilidad ciudadana mediante la validación comunitaria y generar evidencia georreferenciada útil para que instituciones y autoridades locales prioricen la rehabilitación de infraestructura urbana accesible.