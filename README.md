# Kinly

Kinly es un prototipo de red familiar instalable y diseñado primero para el teléfono. Guarda el nombre, las publicaciones, reacciones, comentarios, fotos y eventos del calendario en el almacenamiento del navegador del dispositivo actual.

## Usarla en un teléfono

Para instalar la PWA necesitas abrirla desde un servidor web (abrir `index.html` directamente no activará la instalación ni la caché sin conexión).

1. Sube esta carpeta a un alojamiento estático como GitHub Pages, Netlify o Cloudflare Pages y abre su enlace HTTPS en el teléfono.
2. Pulsa el icono de descarga de la parte superior o usa **Instalar app** / **Añadir a pantalla de inicio** desde el menú del navegador.
3. Abre Kinly desde la pantalla de inicio.

Para una prueba local rápida con la misma red Wi‑Fi, inicia un servidor HTTP estático desde esta carpeta y abre la IP local del ordenador en el teléfono. Para instalarla desde un alojamiento público se necesita HTTPS.

## Límite importante

Esta versión guarda los datos en cada teléfono para funcionar sin cuentas ni servidor. Por eso las publicaciones y eventos todavía no se comparten automáticamente entre teléfonos. Para convertirla en una red familiar realmente compartida, añade inicio de sesión y un backend (por ejemplo, Supabase o Firebase) y sustituye la persistencia con `localStorage` de `index.html` por llamadas a datos compartidos.
