# AGENTS.md — Dramatiza2

Guía de arquitectura y convenciones para agentes AI que trabajen en este proyecto.

## Tipo de proyecto

Sitio estático de una sola página (landing page). Sin framework, sin bundler, sin dependencias npm. Todo el código vive en `index.html`.

## Directorios y archivos

| Archivo | Propósito |
|---|---|
| `index.html` | Toda la landing page: HTML + CSS inline + JS inline |
| `politica-privacidad.txt` | Documento descargable — se sirve con `Content-Disposition: attachment` via `netlify.toml` |
| `propiedad-autoria.txt` | Documento descargable — ídem |
| `netlify.toml` | Config de Netlify: publish dir, headers de seguridad y descarga de .txt |

## CSS: Variables de marca

Todas las variables de color están en `:root` al inicio del `<style>`:

```css
--bg, --bg2, --bg3        /* fondos oscuros (negro / azul petróleo) */
--card, --card2           /* fondos de tarjetas */
--red, --red2             /* rojo teatral profundo y brillante */
--gold, --gold2, --gold3  /* dorado cálido, dorado claro, dorado pálido */
--cream, --cream2         /* blanco cálido y crema oscuro */
--muted, --dim            /* texto secundario y terciario */
--border, --border2       /* bordes con transparencia dorada */
--glow, --rglow           /* resplandores de fondo sutiles */
```

**No cambiar la paleta** sin autorización — es identidad de marca. Evitar gradientes morados/tecnológicos.

## CSS: Clases de animación de scroll

- `.sr` — fade up reveal
- `.sr-l` — slide from left
- `.sr-r` — slide from right
- `.sr-d2`, `.sr-d3`, `.sr-d4` — transition-delay (0.15s, 0.25s, 0.35s)
- Clase `.vis` agregada por JS via IntersectionObserver

## Tipografía

| Uso | Fuente |
|---|---|
| Títulos de marca / hero | Cinzel Decorative (serif teatral) |
| Headings de sección | Playfair Display (serif elegante) |
| Cuerpo / navegación / botones | Raleway (sans-serif moderno) |

## JavaScript

Todo el JS está al final de `index.html` en un único `<script>`, separado en IIFEs:

1. **Cursor** — cursor personalizado con `requestAnimationFrame` y lerp
2. **Stars** — generación de partículas en hero
3. **Scroll Reveal** — IntersectionObserver para `.sr*`
4. **Nav** — sticky scroll + hamburger mobile
5. **Sound** — Web Audio API, amb chord en Cm, muted por defecto

## Convenciones

- Sin comentarios inline obvios; solo los headers de sección con `/* === NOMBRE === */`
- Clases utilitarias cortas (`.sr`, `.st`, `.sub`, `.sep`, etc.) — no BEM complejo
- SVGs de mascota y arte de cards son inline, sin archivos externos
- No agregar dependencias npm ni bundler — es un HTML estático
- Para añadir páginas nuevas: crear archivos `.html` en raíz, no subdirectorios
- Los `.txt` se descargan automáticamente gracias al header `Content-Disposition: attachment` en `netlify.toml`

## Redes sociales y contacto (datos de marca)

- Facebook: @Dramatiza2 → `https://www.facebook.com/Dramatiza2`
- TikTok: @Dramatiza2 → `https://www.tiktok.com/@Dramatiza2`
- Email: `Dramatizados@Outlook.com`

## Paleta: no hacer

- No usar `#000000` puro — usar `--bg` (`#07090d`)
- No gradientes morados/azules tecnológicos
- No fuentes Inter, Roboto, Arial
- No emojis en texto UI o alt text (solo como arte SVG decorativo en cards)
