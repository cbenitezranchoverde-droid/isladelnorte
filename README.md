# Urbanización Isla del Norte — Simulador de preventa

Web app móvil (React + Tailwind) en un solo archivo: `index.html`.

## Publicar en GitHub Pages
1. Crea un repositorio nuevo en GitHub y sube todo el contenido de esta carpeta.
2. Ve a **Settings → Pages**.
3. En **Source** elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guarda.
4. En 1 o 2 minutos tu página estará en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Configuración
En `fuente/App.jsx`, al inicio:
- `WHATSAPP_NUMBER`: número de WhatsApp que recibe los clientes.
- `URL_APPS_SCRIPT`: enlace del Google Apps Script que guarda los leads en Google Sheets.
- `CATEGORIAS`: tarifario oficial (montos fijos).

## Archivos
- `index.html`: la app lista para usar (incluye el logo y los estilos).
- `fuente/`: código fuente React (`App.jsx`, `main.jsx`). Si lo editas, hay que volver a generar `index.html`.
- `assets/logo-original.png`: logo del proyecto.
