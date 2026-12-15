# Sin Espacio · web

Web de Sin Espacio Design Studio. Sitio estático sin pasos de build: `index.html` con las vistas (#inicio, #estudio, #servicios, #casos, #quien-soy, #contacto), más estos archivos:

- `img/` imágenes en WebP con carga diferida.
- `fonts/` las fuentes servidas desde el propio dominio (`fonts/fonts.css`), sin llamadas a Google.
- `privacidad.html`, `terminos.html` borradores legales (completar los campos `[RELLENAR]`).
- `404.html` página de error propia (Cloudflare Pages la usa sola).
- `robots.txt`, `sitemap.xml`, `llms.txt`, `og-image.jpg` (imagen al compartir), favicons y `site.webmanifest`.
- `_headers` cabeceras de seguridad y caché.
- `wrangler.jsonc` + `.assetsignore` configuración del Worker de Cloudflare (sirve la carpeta como sitio estático y usa `404.html`).

## Publicar en Cloudflare Pages
1. Cloudflare › Workers & Pages › Create › Pages › Connect to Git › elegir este repositorio.
2. Framework preset: **None**. Build command: *(vacío)*. Build output directory: **/**.
3. Save and Deploy. Cada push a `main` vuelve a publicar la web.
4. Custom domains › Set up a custom domain › escribir el dominio.
5. En el dominio: SSL/TLS › Edge Certificates › activar **Always Use HTTPS**.
6. Analítica gratis y sin cookies: Workers & Pages › el proyecto › Metrics › **Web Analytics** › Enable.

## Probar en local
`python3 -m http.server` en esta carpeta y abrir http://localhost:8000 (las rutas `/fonts` e `/img` necesitan servidor).
