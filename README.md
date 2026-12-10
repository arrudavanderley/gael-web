# gael-web

Repositorio oficial de la web del libro **Gael**, de **Arruda Van der Ley**.

> Una historia profunda y conmovedora sobre la identidad, el poder de los vínculos y la valentía que requiere ser tierno en un mundo envenenado por la ignorancia.

**Web en vivo:** https://arrudavanderley.com

---

### Sobre el libro

Gael es una novela de aventura introspectiva, realismo mágico y fantasía. Un joven condenado al olvido inicia una búsqueda a través de reinos donde la mentira brilla y el silencio es una sinfonía, para redescubrir quién es.

### Sobre este repositorio

Este repo contiene el código fuente de la web oficial. Es una web editorial, clara, accesible y centrada por completo en la lectura. La página principal presenta la sinopsis, un fragmento, reseñas, información sobre el autor y los enlaces de compra, y se apoya en páginas secundarias que amplían el universo, la transparencia y los recursos del proyecto.

### Páginas del sitio

- **`index.html`** — Página principal. Sinopsis, primeras páginas, reseñas, sobre el autor y compra.
- **`universogael.html`** — Expansión del universo de Gael. Contexto, conceptos y material complementario de la historia.
- **`aventurasintrospectivas.html`** — Espacio temático sobre la aventura introspectiva que propone el libro.
- **`accesibilidad.html`** — Declaración de accesibilidad.
- **`contacto.html`** — Formulario de contacto directo con el autor.
- **`robot-literario.html`** — Herramienta en el navegador para revisar tu texto. Señala repeticiones, ritmo, muletillas, frases largas y puntuación. Sin servidor y sin cookies. Solo en español.

Todas estas páginas están incluidas en el `sitemap.xml` y comparten la misma identidad visual y el mismo pie de página.

### Características

- Contenido editorial completo y organizado por secciones
- Soporte trilingüe ES / EN / PT con selector persistente, excepto `robot-literario.html`, que es solo en español
- Accesibilidad cuidada. Navegación por teclado, enlace de salto al contenido, textos alternativos, contraste, respeto a `prefers-reduced-motion`, zoom del navegador y selector de idioma con `aria-pressed`
- Pie de página común. Marca desde `assets/marca.webp`, año automático desde 2026 y línea de derechos reservados en ES / EN / PT
- Optimizada para SEO y para compartir. Meta tags, Open Graph, `sitemap.xml`, `robots.txt` y URL canónica
- Performance ligera. Sin frameworks, sin dependencias, sin paso de compilación

### Tecnologías

- HTML5 semántico
- CSS3 con variables y diseño responsive
- JavaScript vanilla para interacciones mínimas. Animaciones de entrada, progreso de lectura, cambio de idioma, formulario de contacto y análisis de texto en el Robot Literario
- GitHub Pages para hosting
- Dominio personalizado configurado vía `CNAME`

### Estructura del proyecto

```
/
├── index.html                      # Principal
├── universogael.html               # Universo expandido
├── aventurasintrospectivas.html    # Temática introspectiva
├── accesibilidad.html              # Accesibilidad
├── contacto.html                   # Contacto
├── robot-literario.html            # Herramienta literaria
├── assets/                         # Imágenes del sitio
│   ├── marca.webp                  # Marca de autor, usada en el pie
│   ├── logo.webp                   # Logo
│   ├── portada.jpg                 # Portada del libro
│   ├── interior.webp               # Imagen interior
│   └── autor.jpg                   # Foto del autor
├── favicon.png                     # Icono del sitio
├── og-image.jpg                    # Imagen para compartir
├── CNAME                           # Dominio personalizado
├── robots.txt                      # Reglas para buscadores
├── sitemap.xml                     # Mapa del sitio
├── LICENSE                         # Licencia dual
└── README.md                       # Este archivo
```

### Uso local

No necesitas instalar nada:

```bash
git clone https://github.com/arrudavanderley/gael-web.git
cd gael-web
```

Abre `index.html` en tu navegador. Si prefieres un servidor:

```bash
npx serve .
# o
python -m http.server 8000
```

Mantén la carpeta `assets/` junto a los HTML, porque las páginas cargan las imágenes con rutas relativas.

### Despliegue

Despliegue automático con GitHub Pages desde la rama `main`. Cada push actualiza:

- https://arrudavanderley.com
- https://arrudavanderley.github.io/gael-web

### Autor

**Arruda Van der Ley** (Brasil, 1990) — Escritor, graduado en Educación Social y desarrollador junior en formación.

- Amazon Author: https://amazon.com/author/arrudavanderley
- ISNI: 0000 0005 3060 7185

### Contacto y licencia

Este proyecto usa licencia dual, coherente con el Universo Gael:

- **Código (HTML/CSS/JS):** MIT License — puedes reutilizar la estructura citando el origen.
- **Contenido literario y visual:** © Arruda Van der Ley. Todos los derechos reservados. Textos, fragmentos, portada, fotos y universo expandido no pueden ser reutilizados sin permiso.

Ver archivo `LICENSE` para el texto legal completo.

