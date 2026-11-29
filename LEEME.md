# Gestión de resultados y acuerdos · CEIA INAPEWMA Coronel

- `index.html`: la plataforma (un solo archivo; se puede abrir directo o publicar en GitHub Pages).
- `apps-script/Code.gs`: el código para guardar los datos en una Hoja de cálculo de Google.

Los datos siempre quedan guardados en el navegador. Hay dos destinos más, y los dos son opcionales:

| Destino | Para qué sirve | Cuándo guarda |
| --- | --- | --- |
| Google Apps Script (Hoja de cálculo) | Que todos los equipos (dirección y docentes) vean y modifiquen los mismos datos | Después de cada cambio, automáticamente |
| GitHub | Historial de versiones del archivo de datos, un commit por cada guardado | Con el botón, o cada 20 segundos si activa la opción automática |

## 1. Conectar Google Apps Script

1. Cree una Hoja de cálculo nueva en Google Drive (por ejemplo, «Reuniones CEIA INAPEWMA»).
2. Abra **Extensiones › Apps Script**, borre el contenido de `Code.gs` y pegue el contenido de `apps-script/Code.gs`. Guarde.
3. En la barra superior elija la función **inicializar** y pulse **Ejecutar**. Autorice los permisos que pide Google.
   Si creó el script directamente en script.google.com (sin una hoja), también funciona: el script crea en su Drive la hoja «Reuniones CEIA INAPEWMA Coronel (datos)» y la usa siempre.
4. Abra **Ver › Registros de ejecución**: allí aparecen la dirección de la hoja con los datos y la línea `Clave para la plataforma: …`. Copie esa clave.
5. Pulse **Implementar › Nueva implementación**, tipo **Aplicación web**:
   - Ejecutar como: **Yo**
   - Quién tiene acceso: **Cualquier persona**
6. Copie la **URL de la aplicación web** (termina en `/exec`).
7. En la plataforma, ingrese como administrador, pulse **Guardado** en la barra superior, pegue la URL y la clave, y pulse **Probar conexión** y luego **Guardar ahora**.

La Hoja tendrá una pestaña oculta `_estado` (los datos completos; no la edite) y cuatro pestañas legibles que se regeneran en cada guardado: **Integrantes**, **Reuniones**, **Tareas** y **Firmas**. Las claves de acceso no se copian a esas pestañas.

### Para que los docentes vean los mismos datos

La configuración de la ventana «Guardado» queda solo en el navegador del administrador. Para que cualquier equipo use la misma Hoja, escriba la URL y la clave dentro de `index.html`, al comienzo del script:

```js
const DEFAULT_SYNC_CONFIG = {
    appsScriptUrl: 'https://script.google.com/macros/s/…/exec',
    appsScriptKey: 'la-clave-del-registro',
    ...
```

Desde ese momento cada equipo carga la versión de la Hoja al abrir la página, cada 60 segundos y al volver a la pestaña. Si dos personas guardan al mismo tiempo, la plataforma descarga la versión más reciente y vuelve a aplicar sus cambios, así que ninguno se pierde.

Si cambia el código del script, use **Implementar › Gestionar implementaciones › Editar › Nueva versión** para que la misma URL tome los cambios.

### Correos institucionales y recuperación de clave

El script envía, desde la cuenta de Google que lo implementó, tres correos con el logo de la institución:

- **Bienvenida**, al agregar un integrante: su nombre en la lista de ingreso y la clave provisoria.
- **Acta oficial**, al finalizar una reunión: tabla de acuerdos, tareas, responsables y plazos, con el **PDF del acta adjunto**.
- **Clave provisoria**, cuando alguien pulsa «¿Olvidó su clave?» en el ingreso. El script genera la clave, la guarda y obliga a cambiarla al entrar.

Por seguridad, el script solo envía a correos que estén en la nómina guardada. Revise que cada integrante (incluidos los administradores) tenga su correo real: se edita directamente en la tabla de **Nómina de equipo**.

Para activar los correos después de actualizar `Code.gs`:

1. Pegue el nuevo `Code.gs` y guarde.
2. Ejecute la función **probarCorreo** y autorice el permiso de enviar correos. Le llegará un correo de prueba.
3. **Implementar › Gestionar implementaciones › ✏️ Editar › Versión: Nueva versión › Implementar.** La URL `/exec` no cambia.

Una cuenta Gmail gratuita puede enviar hasta 100 destinatarios por día; una cuenta de Google Workspace, 1.500.

## 2. Conectar GitHub

1. Cree un repositorio **privado** (por ejemplo `reuniones-datos`). El archivo de datos incluye las claves de la nómina, así que no lo guarde en un repositorio público.
2. En GitHub vaya a **Settings › Developer settings › Personal access tokens › Fine-grained tokens › Generate new token**:
   - Repository access: solo ese repositorio
   - Permissions › Repository › **Contents: Read and write**
3. En la plataforma, ventana **Guardado**, complete usuario u organización, repositorio, rama (`main`), ruta (`datos/estado-reuniones.json`) y el token.
4. Use **Guardar datos en GitHub**, **Cargar desde GitHub** o **Subir copia HTML** (deja una copia completa de la página en `respaldos/`).

El token queda guardado solo en ese navegador; nunca lo escriba dentro de `index.html`.

## 3. Publicar la página e instalarla como app

Para instalarla en celulares y computadores, la página debe estar publicada en una dirección **https://**. Abierta como archivo (`file://`) funciona, pero no se puede instalar.

Suba **toda la carpeta** (no solo `index.html`):

```
index.html
manifest.webmanifest
sw.js
icons/
```

Con GitHub Pages: suba esos archivos a un repositorio y active **Settings › Pages › Deploy from a branch › main / (root)**. La dirección queda como `https://<usuario>.github.io/<repositorio>/`.

**Cuidado:** `index.html` lleva escritas la URL y la clave de Apps Script. En un repositorio público cualquiera podría leerlas y modificar los datos. GitHub Pages en un repositorio privado requiere un plan pagado (GitHub Pro o una organización con Team). Otra opción es un hosting estático con dirección no listada (Netlify, Cloudflare Pages), compartiendo el enlace solo con el equipo.

### Instalar

- **Android (Chrome) y computador (Chrome o Edge):** al abrir la página aparece el botón **Instalar** (en el inicio de sesión y en la barra superior). También sirve el menú ⋮ › **Instalar aplicación**.
- **iPhone y iPad:** abrir en **Safari**, tocar **Compartir** › **Agregar a pantalla de inicio**. El botón **Instalar** de la página muestra estos pasos.

Queda el ícono **«Reuniones CEIA»** con el logo institucional. La app abre sin barra del navegador y, sin conexión, muestra la última versión guardada (los cambios se envían a la hoja cuando vuelve la conexión).

### Al publicar una versión nueva

Cambie `VERSION` al comienzo de `sw.js` (por ejemplo `reuniones-v2`) para que los equipos con la app instalada reciban la página nueva.

## Advertencia sobre seguridad

El inicio de sesión se verifica en el navegador y las claves se guardan sin cifrar. Sirve para ordenar el trabajo interno, no para proteger información sensible. Si la plataforma va a manejar datos personales de estudiantes, conviene mover el inicio de sesión al Apps Script (por ejemplo, con cuentas de Google del establecimiento).
