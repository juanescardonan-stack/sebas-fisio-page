# Sebastián Rengifo · Fisioterapia — sitio web

Sitio web del consultorio de fisioterapia de Sebastián Rengifo Mora en Medellín y de su curso FISIO 2.0.

**Sitio publicado:** https://www.fisiosebastianrengifo.com

**Repositorio:** https://github.com/juanescardonan-stack/sebas-fisio-page

## Qué es

Sitio estático: HTML, CSS y JavaScript puro. No hay nada que instalar ni compilar. Tiene dos páginas: la principal y la de formación FISIO 2.0.

- Responsive: escritorio, tablet y móvil (menú hamburguesa).
- Botón ES / EN que traduce toda la página y recuerda la elección del visitante.
- Animaciones en JavaScript: aparición al hacer scroll, contadores, carrusel de reseñas con autoplay y gestos táctiles, acordeón de contraindicaciones, parallax suave en el hero, botón flotante de WhatsApp.
- Respeta `prefers-reduced-motion`.

## Estructura

| Carpeta o archivo | Contenido |
|---|---|
| `index.html` | Página principal: servicios, recuperación muscular, sobre mí, opiniones, contacto |
| `cursos.html` | Página Formación FISIO 2.0 (copia del brochure + formulario de reserva con pago por QR) |
| `css/styles.css` | Estilos (paleta clínica azul/teal + blanco, responsive) |
| `js/config.js` | Datos de contacto: aquí se editan WhatsApp, dirección, Instagram y agenda |
| `js/i18n.js` | Traducciones al inglés (el español vive en el HTML) |
| `js/main.js` | Animaciones, menú, carrusel, traducción, formulario → WhatsApp |
| `js/columna3d.js` | Columna vertebral 3D de fondo en el hero (Three.js desde CDN; sin WebGL simplemente no aparece) |
| `js/cursos.js` | Página de formación: tarjetas de próximas fechas (desde `config.js`) y envío del formulario |
| `backend/formulario-apps-script.gs` | Receptor del formulario para publicar en Google Apps Script (opcional, recomendado) |
| `marketing/` | Plan de pauta Google Ads + Meta Ads (`plan-ads.md`: palabras clave, anuncios, segmentación, presupuesto) y guía de publicidad en Word |
| `assets/img/` | Fotos optimizadas para web |
| `assets/video/` | Video de recuperación muscular (comprimido, 5 MB) + poster |
| `assets/favicon.svg` | Ícono de pestaña |
| `sitemap.xml`, `robots.txt` | Archivos para buscadores |
| `CNAME`, `.nojekyll` | Configuración de GitHub Pages (no borrar) |
| `Claude outputs/` | Imágenes de trabajo (logos y capturas); el sitio no las usa |

## Datos de contacto

Están en `js/config.js`. WhatsApp, dirección e Instagram ya están configurados; los demás valores marcados con `<-- CAMBIAR` (agenda en línea, correo, enlace de reseñas, horario, fechas del curso) se pueden completar cuando los tengas:

| Campo | Qué poner |
|---|---|
| `whatsapp` | Número con indicativo, solo dígitos. Ej: `573001234567` |
| `whatsappDisplay` | Texto visible. Ej: `+57 300 123 4567` |
| `address` / `mapsUrl` | Dirección del consultorio y enlace de Google Maps |
| `calendarUrl` | Enlace de agenda en línea (Calendly, etc.). Si se deja vacío, el ítem se oculta |
| `instagram` / `instagramHandle` | Enlace y usuario de Instagram |
| `email` | Correo de contacto |
| `googleReviewsUrl` | Enlace al perfil de Google (reseñas) |
| `schedule` | Horario de atención (ES y EN); se muestra en Contacto |
| Sedes | Las direcciones, teléfonos y mapas de Medellín y Palmira están en la sección `#sedes` de `index.html` (los mapas son `<iframe>` de Google Maps con la dirección en el parámetro `q`; cámbiala ahí si se muda una sede) |
| `course.upcoming` | Tarjetas "Próximas formaciones" de `cursos.html`: lista de `{ city, date }` (agrega o quita ciudades) |
| `course.price` | Valor de la reserva que se muestra junto al QR (vacío = "Te lo confirmamos por WhatsApp") |
| `course.seats` | Cupos por formación (se muestra en el botón "Reservar mi cupo") |
| `tracking` | `gtmId` (Google Tag Manager, ya configurado GTM-TB24TX26), IDs de Google Ads (`googleTagId` + etiquetas de `conversions`), GA4 y píxel de Meta. Vacíos = no se carga nada. El sitio registra solo las conversiones: clic en WhatsApp, clic en teléfono y formulario FISIO 2.0 enviado (ver `marketing/plan-ads.md` §0) |

Todos los botones de WhatsApp del sitio abren un chat con un mensaje precargado según el servicio.

## Editar contenido

- **Textos en español**: directamente en `index.html` / `cursos.html`.
- **Textos en inglés**: en `js/i18n.js`. Cada texto del HTML tiene un atributo `data-i18n="clave"`; esa misma clave en `i18n.js` contiene la traducción.
- **Precios**: están en las tarjetas de `index.html` (sección `#servicios`) y en la sección de recuperación muscular.
- **Fotos**: reemplaza los archivos de `assets/img/` manteniendo el nombre, o cambia la ruta en el `src` de la imagen. Recomendado: JPG de máx. 1200 px de ancho.
- **Columna 3D de fondo del hero**: gira sola detrás del texto y la foto. En `js/columna3d.js`, el bloque `CONFIG` controla velocidad, sentido del giro, colores (hueso, discos, luces) y etiquetas C1…L5. Su posición, tamaño y desvanecido se ajustan en `css/styles.css` (bloque "Columna vertebral 3D de fondo": variables `--x3d`, `--y3d`, `--alto3d`, `opacity` y la máscara degradada; hay valores distintos para móvil). Para quitarla, borra el `<div id="columna3d">` del `index.html`.
- **Video**: `assets/video/recuperacion.mp4` (vertical 9:16). Para cambiarlo, usa un MP4 H.264 de menos de ~10 MB.

## Formularios

**Contacto (`index.html`).** Abre WhatsApp con el mensaje armado; no requiere servidor.

**Reserva de FISIO 2.0 (`cursos.html`).** Envía los datos (y el comprobante adjunto) a **destinyrehabilitacion@gmail.com**. El servicio que los recibe se elige en `js/config.js` (`formEndpoint`). Si ese servicio no responde, el visitante **no ve un error**: aparece un aviso con botones para mandar sus datos, ya redactados, por WhatsApp o por correo.

### Opción recomendada: Google Apps Script (propio, gratis y estable)

Corre en la cuenta de Google de destino, sin depender de terceros. Una sola vez:

1. Abre `backend/formulario-apps-script.gs` y sigue las instrucciones del encabezado (pegar en https://script.google.com → Implementar como aplicación web → "Ejecutar como: Yo", "Acceso: Cualquier usuario").
2. Pega la URL que termina en `/exec` en `js/config.js` → `formEndpoint`.
3. Listo: cada envío llega como correo con tabla de datos y el comprobante adjunto; "Responder" contesta directamente al inscrito.

### Opción por defecto: FormSubmit (sin cuenta)

`formEndpoint: "https://formsubmit.co/ajax/destinyrehabilitacion@gmail.com"`. Tras el primer envío real desde el sitio publicado, FormSubmit manda un correo con el botón **"Activate form"**; hay que hacer clic una vez (revisar spam). Es un servicio gratuito de terceros y a veces se cae (error 521 de Cloudflare): mientras esté caído, los visitantes verán el respaldo por WhatsApp/correo.

### Otros datos del formulario de reserva

- Destinatario para el respaldo por correo: `formEmail` en `js/config.js`.
- El QR de pago es `assets/img/cursos/qr-pago.jpg` (Bre-B / Nequi, llave 315 515 9416). Si cambia la llave, reemplaza la imagen y el dato en la tarjeta de pago de `cursos.html`.
- El texto de términos/cancelaciones está en `cursos.html` (bloque `.f2-terms`) y su traducción en `js/i18n.js` (`f2.form.terms1/2`).

## Publicar un cambio

El sitio se publica con GitHub Pages desde la rama `master` (carpeta raíz). Para subir un cambio:

```bash
git add .
git commit -m "Describe el cambio"
git push origin master
```

Normalmente el sitio se actualiza uno o dos minutos después del `push`.

## Buscadores y vista previa al compartir

- Cada página tiene Open Graph + Twitter Card con su imagen 1200×630 (`assets/img/og-home.jpg` y `assets/img/cursos/og-fisio20.jpg`), datos estructurados JSON-LD (negocio local con sedes, horario, reseñas y precios; curso con fecha y valor), `robots.txt` y `sitemap.xml`.
- Si cambias fecha/valor del curso o precios, actualiza también el JSON-LD y la imagen OG de cursos.
- Para forzar que WhatsApp/Facebook refresquen la vista previa tras un cambio, usa https://developers.facebook.com/tools/debug/ (botón "Scrape again").
- Registra el sitio en Google Search Console (propiedad `www.fisiosebastianrengifo.com`) y envía el sitemap.

## Ver el sitio en el computador

Abre `index.html` con doble clic. La columna 3D del fondo no aparece al abrirlo así, porque el navegador bloquea ese script en archivos locales.

## Créditos

- Columna 3D: [Three.js](https://threejs.org) 0.160, licencia MIT, cargado desde cdnjs.
- Tipografías: Inter y Manrope, cargadas desde Google Fonts.
- Mapas de las sedes: Google Maps incrustado.
