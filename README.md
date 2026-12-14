# Cory AI

Primera versión web de Cory AI, construida con HTML, CSS y JavaScript sin dependencias ni proceso de compilación.

## Incluye
- Chat conectado al Worker de Cory AI.
- Historial guardado localmente en este dispositivo.
- Tema oscuro y claro.
- Lectura de respuestas con la voz disponible en el navegador.
- Notificaciones del navegador durante una sesión de 15 minutos (la página debe seguir abierta para recibirlas).
- Diseño adaptable a teléfonos y computadoras.
- Caché básica para cargar la interfaz cuando no hay conexión.

## Agregar la ilustración original de Cory
1. Abrí la carpeta `assets` del repositorio.
2. Subí la imagen que compartiste.
3. Poné exactamente este nombre: `cory-background.jpg`.
4. La ruta final debe ser `assets/cory-background.jpg`.

La imagen se usa como fondo completo. Si la subís en PNG o WEBP, convertí el archivo a JPG o avisame para cambiar la ruta en el código.

## API
La interfaz usa el Worker:
`https://cory-ai-api.gio09062009.workers.dev`

La clave de Gemini permanece en Cloudflare y no está incluida en los archivos del sitio.

## Publicar con GitHub Pages
Después de revisar y fusionar la rama `build/cory-v1` en `main`:
1. Abrí Settings → Pages.
2. En Build and deployment, elegí Deploy from a branch.
3. Elegí `main` y la carpeta `/ (root)`.
4. Guardá y esperá a que GitHub publique la página.

## Límites conocidos de esta primera versión
El modo flotante está reservado para una futura versión. Las notificaciones se apagan a los 15 minutos, pero no prometen funcionar si el navegador o el sistema cierra la página. La voz depende de las voces que ofrezca el dispositivo.
