# Dramatiza2

Landing page oficial del canal de entretenimiento digital **Dramatiza2** — "Mini Historias, Mega Dramas".

## Sobre el proyecto

Sitio de una sola página que presenta la identidad de marca de Dramatiza2: un canal de mini historias creadas con IA, con estética teatral y tono melodramático.

## Tecnologías

- HTML5, CSS3 puro, JavaScript vanilla
- Google Fonts: Cinzel Decorative, Playfair Display, Raleway
- Font Awesome 6.5 (CDN)
- Web Audio API (sonido ambiente)
- Intersection Observer API (animaciones de scroll)
- Netlify (deploy estático)

## Estructura

```
/
├── index.html              # Página principal (todo-en-uno)
├── politica-privacidad.txt # Documento descargable — Política de Privacidad
├── propiedad-autoria.txt   # Documento descargable — Propiedad y Autoría
├── netlify.toml            # Configuración de Netlify
└── README.md
```

## Secciones

1. **Hero** — Presentación con mascota SVG animada y fondo teatral
2. **Qué es Dramatiza2** — Cards descriptivas con hover effects
3. **Universo Visual** — Galería editorial con arte SVG inline
4. **Slogan** — Banda de declaración de marca
5. **Redes Sociales** — Facebook y TikTok (@Dramatiza2)
6. **Legal** — Documentos descargables
7. **Contacto** — Email directo (Dramatizados@Outlook.com)

## Características

- Cursor personalizado con brillo dorado
- Animaciones de scroll reveal (Intersection Observer)
- Sonido ambiente teatral opcional (Web Audio API, desactivado por defecto)
- Navegación sticky con smooth scroll
- Botón de regreso al inicio
- Responsive mobile-first
- Accesible (HTML semántico, alt text, focus states, prefers-reduced-motion)

## Ejecución local

Sirve la carpeta raíz con cualquier servidor estático:

```bash
npx serve .
# o con Python
python3 -m http.server 8080
```
