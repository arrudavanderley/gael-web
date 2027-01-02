# gael-web

Repositorio oficial de la web de **Arruda Van der Ley**, autor de **Gael** y **Gael y los que se quedan**.

> Cada atardecer, el mundo pasa lista.

**Web en vivo:** https://arrudavanderley.com

---

### Sobre los libros

**Gael** es una novela de aventura introspectiva, realismo mágico y fantasía. Un joven condenado al olvido inicia una búsqueda a través de reinos donde la mentira brilla y el silencio es una sinfonía, para redescubrir quién es.

**Gael y los que se quedan** es una novela de realismo mágico y fantasía. Una historia sobre el hogar, la memoria y los lazos que nos salvan.

### Sobre este repositorio

Este repo contiene el código fuente de la web oficial. Es una web editorial, clara, accesible y centrada por completo en la lectura. La web entera es un día. La página principal es el atardecer, «Gael» es la noche y «Gael y los que se quedan» es la mañana. La página principal presenta los dos libros, el universo que comparten y al autor. Cada libro tiene su propia página, y las páginas secundarias amplían el universo, la transparencia y los recursos del proyecto.

### Páginas del sitio

- **`index.html`** — Página principal. Los dos libros, Universo Gael, frases y el autor.
- **`gael.html`** — «Gael», en [/gael](https://arrudavanderley.com/gael). Sinopsis, primeras páginas, reseñas, compra y edición impresa.
- **`gaelylosquesequedan.html`** — «Gael y los que se quedan», en [/gaelylosquesequedan](https://arrudavanderley.com/gaelylosquesequedan). Sinopsis, primeras páginas, compra y autor.
- **`universogael.html`** — Universo Gael. El viaje, los nueve temas con su mapa de estrellas y una pregunta para el lector en cada uno, la mirada del autor, cuatro tarjetas que se amontonan y llevan a los dos libros, a Aventuras Introspectivas y a Robot Literario, y las tarjetas de compra.
- **`aventurasintrospectivas.html`** — Aventuras Introspectivas. Una noche que baja y entra, con cuatro experiencias. En La Pregunta de la Tarde se deja la mano en el tronco de un roble y sus raíces dibujan una de 31 figuras, cada una con un texto de «Gael y los que se quedan». Se puede contestar también por otra persona. En El Cielo Nocturno, la luna se llena y las estrellas dibujan una de 31 figuras, cada una con un fragmento de «Gael». En El Pozo de los Tocafondos se deja un objeto en un pozo que comparten todas las visitas. En La Correspondencia se escribe una carta desde dentro de tres años, y vuelve en el momento en una hoja que se puede guardar.
- **`accesibilidad.html`** — Declaración de accesibilidad. La luz de un faro se abre y se convierte en la página, y cada dibujo enseña lo que dice su apartado.
- **`contacto.html`** — Formulario de contacto directo con el autor. Es una carta apoyada en la rama de un roble, a la hora en que se encienden las ventanas. Cuando el mensaje llega, un pájaro lo lleva al otro lado del mar y se enciende la ventana de la casa de la orilla.
- **`robot-literario.html`** — Robot Literario. Herramienta en el navegador para revisar un texto. Es un taller, de noche: el texto es una tela que cuelga de un telar y lo que encuentra sale en hilos de seis colores. Señala palabras repetidas, frases largas, muletillas, frases que empiezan igual, ritmo y puntuación. Sin servidor y sin cookies. Solo en español.
- **`privacidad.html`** — Privacidad. Qué guarda cada página, para qué y cómo pedir que se borre. Es una carta: se abre en el hueco de un roble y al final entra en su sobre.
- **`404.html`** — Lo que sale cuando una dirección no existe. Un cruce de caminos con niebla, y un poste con los enlaces.

Todas estas páginas, menos `404.html`, están incluidas en el `sitemap.xml`. Todas comparten el diseño de diciembre de 2026.

### Características

- Contenido editorial completo y organizado por secciones
- Soporte trilingüe ES / EN / PT con selector persistente, excepto `robot-literario.html`, que es solo en español. Las primeras páginas de los dos libros se leen solo en español
- En `index.html`, `gael.html`, `gaelylosquesequedan.html`, `universogael.html`, `accesibilidad.html`, `contacto.html`, `aventurasintrospectivas.html`, `privacidad.html` y `404.html` el español está escrito en la propia página, y el inglés y el portugués, en la lista `traducciones` del final. Cada texto se une con los suyos por su clave `data-i18n`
- Accesibilidad cuidada. Navegación por teclado, enlace de salto al contenido, textos alternativos, contraste, respeto a `prefers-reduced-motion`, zoom del navegador y selector de idioma con `aria-pressed`
- Pie de página con la marca de autor, año automático desde 2026 y línea de derechos reservados
- Optimizada para SEO y para compartir. Meta tags, Open Graph, `sitemap.xml`, `robots.txt` y URL canónica
- Performance ligera. Sin frameworks, sin dependencias, sin paso de compilación

### Añadir una tarjeta de compra

Las tarjetas están en `index.html` y en `universogael.html`, dentro de `<ul class="estante">`. Son las mismas, así que cada cambio se hace en las dos páginas. Todas son ventanas de un mismo paisaje: de noche para «Gael» y de día para «Gael y los que se quedan».

1. Copia el `<li class="edicion" ...>` de una edición del mismo libro y pégalo debajo.
2. En `style="--n: 0"` pon el número de la ventana siguiente. El paisaje de noche tiene siete, de la 0 a la 6, y el de día, ocho, de la 0 a la 7. Ya están todas en uso. Para otra edición, repite una que quede lejos en la fila.
3. Cambia el idioma, el formato y el enlace. Para un libro en papel usa `ejemplar papel`, y para un ebook, `ejemplar lector`.
4. Cambia `aria-label` y la clave de `data-i18n-aria`, y añade esa clave en inglés y portugués a la lista `traducciones`.

Las tarjetas dan la vuelta: después de la última viene otra vez la primera. Eso lo hace el script al abrir la página, así que en el HTML cada edición se escribe una sola vez.

Los ebooks están también en la página de cada libro, dentro de `<ul class="ebooks">`, con una ventana por idioma. El dibujo de cada una es `ebook-dia-*.webp` o `ebook-noche-*.webp`. En `gaelylosquesequedan.html`, cada ventana lleva además el título de esa edición, y `translate="no"` evita que se traduzca.

### El formulario de contacto

Los mensajes llegan por [Formspree](https://formspree.io), a la dirección que el formulario lleva en `action`.

- Los `name` de los campos (`name`, `email`, `motivo`, `message`) son los que salen en el correo. Los `value` de los cuatro motivos van siempre en español, aunque la página se vea en otro idioma.
- `_subject` es el asunto del correo. `_next` es la página a la que vuelve quien envía sin JavaScript. `_gotcha` es una trampa para robots: está fuera de la vista y tiene que quedarse vacía.
- Los avisos de enviando, recibido y error están en la lista `traducciones` del final.

### Aventuras Introspectivas

- Las 31 respuestas del roble están en la lista `respuestas` del script. En cada una, `raices` tiene los trazos de la figura, en una caja de 200 x 200, con el grosor de cada uno. Debajo están el nombre y el texto en los tres idiomas. `crecer` les pone raicillas y estrellas, y `dibujarRaices` las pinta en el lienzo.
- El nombre de la persona por la que se contesta no se envía ni se guarda. Vive en la lista `nombres` hasta que se cierra la página.
- `SE_QUEDA` dice cuánto hay que dejar la mano. Quien no pueda hacerlo tiene «Contestar con un solo toque».
- Las figuras del cielo están en la lista `figuras` del script. En cada una, `estrellas` dice dónde está cada estrella, en una caja de 100 x 100, y `trazos`, qué estrellas se unen. Debajo están el nombre, el fragmento y la reflexión en los tres idiomas.
- Las cincuenta reflexiones del pozo están en `reflexiones`: diez cosas que se dejan por cinco formas.
- Los objetos, las formas y los talismanes son dibujos SVG que están al principio del HTML, cada uno con su `id` (`dib-...`).
- Lo que se deja en el pozo y las frases de la gruta se guardan fuera del repositorio. Si el servicio no responde, la página lo dice y sigue funcionando con lo que haya en el dispositivo.
- **Las cartas no se envían ni se guardan.** Se quedan en el navegador de quien las escribe. La hoja se dibuja en `dibujarHojas`, y `hacerPdf` la convierte en un archivo. Sus dibujos son `dib-hoja`, `dib-franja`, `dib-orbita`, `dib-lacre` y las tres `dib-roca-...`.
- La luna de la hoja es la que habrá esa noche. La calcula `giroDeLaLuna` a partir de la fecha.
- Al dejar una frase, el servicio recibe los mismos campos que cuando se guardaba la carta entera. Los de la carta van vacíos o con un texto fijo, `SIN_CARTA`.

### Robot Literario

Todo ocurre en el navegador: el texto no se envía ni se guarda.

- Los sinónimos están en la lista `sinonimos` del script, y las muletillas, en `muletillas`. Para añadir una palabra se copia una línea.
- `vacias` son las palabras tan corrientes que no se cuentan como repetidas.
- `buscar` tiene las seis búsquedas. Cada una devuelve una lista de hallazgos, con su nombre y con los sitios del texto donde está.
- Los signos pegados a una palabra no cuentan: «—dijo», «dijo» y «dijo—» son la misma.
- En los flecos de la tela, cada frase es un hilo, y su largo es el número de palabras.

### Privacidad

`privacidad.html` cuenta qué guarda cada página, para qué y cómo pedir que se borre. **Si un formulario cambia lo que pide o a quién se lo manda, hay que cambiar también esa página**, y el aviso corto que va junto al formulario:

- En `contacto.html`, la clave `aviso-contacto`.
- En `aventurasintrospectivas.html`, `aviso-pozo` y `aviso-frase`.

Las letras (Belleza, EB Garamond y Cinzel) están en `assets/letras`. Así ninguna visita se las pide a otra empresa.

### Enlaces en inglés y en portugués

[arrudavanderley.com/en](https://arrudavanderley.com/en) abre la web en inglés y [arrudavanderley.com/pt](https://arrudavanderley.com/pt), en portugués. Cada página con tres idiomas tiene la suya, como [/pt/gael](https://arrudavanderley.com/pt/gael).

- Los archivos de las carpetas `en/` y `pt/` son puertas. Apuntan el idioma en el navegador y llevan a la página de siempre. También dan el título y la descripción que se ven al compartir el enlace.
- Los textos de la web no están en las puertas. Se cambian en cada página, en la lista `traducciones`.
- Si se añade una página con tres idiomas, hay que crear sus dos puertas: se copia una y se cambian la dirección, el título, la descripción y la imagen.
- El botón de compartir da la puerta del idioma en que se está leyendo.

### Dirección que no existe

GitHub Pages enseña `404.html` cuando alguien abre una dirección que no existe. Como puede salir en cualquier carpeta, sus enlaces y sus imágenes empiezan por `/`.

### Tecnologías

- HTML5 semántico
- CSS3 con variables y diseño responsive
- JavaScript vanilla para interacciones mínimas. Cambio de idioma, tarjetas que pasan de lado, Modo Velada, formulario de contacto y análisis de texto en el Robot Literario
- GitHub Pages para hosting
- Dominio personalizado configurado vía `CNAME`

### Estructura del proyecto

```
/
├── index.html                      # Principal
├── gael.html                       # Página de «Gael»
├── gaelylosquesequedan.html        # Página de «Gael y los que se quedan»
├── universogael.html               # Universo expandido
├── aventurasintrospectivas.html    # Temática introspectiva
├── accesibilidad.html              # Accesibilidad
├── contacto.html                   # Contacto
├── robot-literario.html            # Herramienta literaria
├── privacidad.html                 # Privacidad
├── 404.html                        # Lo que sale cuando una dirección no existe
├── en/, pt/                        # Las puertas para abrir la web en inglés y en portugués
├── assets/                         # Imágenes del sitio
│   ├── portada-*.webp              # Portadas de los dos libros
│   ├── logo-gael.webp              # Logotipo de «Gael»
│   ├── marca-autor.webp            # Marca de autor
│   ├── marca.webp                  # Marca de autor del diseño anterior. Ya no se usa
│   ├── *.avif                      # Roble, copa y raíces en AVIF, que pesa la mitad. El .webp queda para navegadores antiguos
│   ├── roble*.webp                 # Roble entero. Los archivos con número son para el teléfono
│   ├── copa*.webp, raices*.webp    # Copa y raíces del roble
│   ├── bosque-*.webp               # Bosque de «Gael»
│   ├── figura-gael.webp            # Gael de espaldas
│   ├── estrellas.webp, ballena.svg # Cielo
│   ├── libro-abierto.webp          # Libro abierto de «Gael»
│   ├── paisaje-*.webp              # Paisajes de las tarjetas de compra, de noche y de día
│   ├── ebook-*.webp                # Un lugar por idioma, en los ebooks de la página de cada libro
│   ├── noche*.webp, amanecer*.webp # El mismo lugar a dos horas, en Universo Gael
│   ├── luna.webp                   # Luna del eclipse, en Universo Gael
│   ├── puerta-*.webp               # Dibujos de las tarjetas que se amontonan, en Universo Gael
│   ├── faro*.webp, barco.webp      # La entrada de Accesibilidad
│   ├── pasarela*.webp              # La escena final de Accesibilidad
│   ├── pueblo.webp, brillos-mar.webp # El pueblo y el mar de Contacto
│   ├── rama*.webp                  # La rama de roble de Contacto
│   ├── mapa-estrellas.webp         # El aro del mapa, en Aventuras Introspectivas
│   ├── plaza*.webp, pozo*.webp     # La plaza, el pozo desde arriba y desde el fondo
│   ├── gruta*.webp                 # La gruta de La Correspondencia
│   ├── tarde*.webp                 # El roble junto al mar, la mano de luz y el círculo de la entrada
│   ├── taller*.webp               # El taller de Robot Literario, con el libro abierto
│   ├── nudo.webp, cordon.webp, lazada.webp, varilla.webp, lino.webp # La tela y de dónde cuelga
│   ├── carretes.webp               # Los seis carretes, con cuatro cantidades de hilo cada uno
│   ├── hueco*.webp                 # El hueco del roble, en Privacidad
│   ├── cruce*.webp                 # El cruce de caminos de 404.html
│   ├── letras/                     # Las letras de la web, con su licencia
│   ├── compartir-*.jpg             # Imágenes que salen al compartir cada libro, Universo Gael, Aventuras y Robot Literario
│   └── autor.jpg                   # Foto del autor
├── favicon.png                     # Icono del sitio
├── og-image.jpg                    # Imagen para compartir la página principal y las secundarias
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

