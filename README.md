# Flipbook de AI PILLS

Libro 3D interactivo hecho con Three.js: un libro de tapa dura que flota sobre una mesa, cae al tocarlo, se abre y se lee página a página. Funciona en escritorio y en móvil, y siempre ofrece «Solo texto» para leerlo sin 3D.

Es un sitio estático: no hay que instalar nada ni compilar. **Para hacer tu propio libro solo cambias imágenes y un archivo de texto.**

## Qué se edita y dónde

| Quiero cambiar | Archivo |
| --- | --- |
| Título del libro | `book.config.json` → `title` |
| Portada | `assets/cover.webp` (o la ruta que pongas en `book.config.json`) |
| Contraportada | `assets/back.webp` |
| Lomo | `assets/spine.webp` |
| La mesa del fondo | `assets/table.jpg` |
| El texto y las páginas | `content/guia.md` |
| Ilustraciones de las páginas | `assets/ilustraciones/` (y se citan desde el Markdown) |

No hace falta tocar `index.html`: es el visor.

### Medidas de las imágenes

- **Portada y contraportada:** proporción 2,1 : 3,13 (casi A4 vertical). Por ejemplo 1342 × 2000 px. Formatos: `.webp`, `.jpg` o `.png`.
- **Lomo:** imagen vertical y alta (por ejemplo 316 × 2000 px). El visor mide el grosor real del libro y recorta los lados del arte a esa proporción **sin deformarlo**, así que deja el diseño centrado y con margen negro (o del color del lomo) a los lados. Si cambias el número de páginas, el grosor cambia solo.
- **Mesa:** una foto cenital en horizontal (16 : 9). Deja el centro libre: ahí cae el libro. Si tiene objetos, que estén a escala de un libro de 21 × 31 cm. Cuanta más resolución, más nítida.
- **Ilustraciones:** cualquier tamaño. Los márgenes en blanco de los lados se recortan solos. Mejor sobre fondo blanco o casi blanco, porque se mezclan con el papel.

Si falta la portada, la contraportada o el lomo, se dibuja uno de relleno; el libro no se rompe.

## Escribir el contenido (`content/guia.md`)

Es Markdown normal con unas pocas reglas para las páginas:

| Escribes | Resultado |
| --- | --- |
| una línea `---` sola | **salto de página** |
| `{solo}` sola, al inicio de la página | página sin número (por ejemplo, una ilustración) |
| `# Título` | título grande |
| `## Subtítulo` | subtítulo |
| `### Sección` | encabezado pequeño |
| un párrafo | texto |
| `*texto*` (toda la línea en cursiva) | línea de firma o autor |
| `**texto**` (toda la línea en negrita) | línea destacada |
| `- elemento` | lista con viñetas |
| `1. elemento` | lista numerada (puede empezar en otro número: `4. …`) |
| `> texto` | nota «a mano», centrada, tras el texto |
| `>> texto` | nota «a mano» abajo de la página |
| `![descripción](assets/ilustraciones/foto.jpg)` | ilustración a lo ancho |
| `![descripción](ruta){fit=page}` | ilustración grande, sola en la página |
| `![descripción](ruta){fit=center}` | ilustración centrada y de tamaño moderado |
| `![descripción](ruta){fit=rest}` | ilustración que ocupa el hueco que queda en la página |
| `^ [↑ Índice](#indice)` | enlace «volver» (solo aparece en «Solo texto») |

Dentro de un texto: `**negrita**`, `*cursiva*`, `` `código` `` y `[texto](https://…)`. Los enlaces externos se abren en otra pestaña y se pueden pulsar en el libro.

### Enlaces internos (índice)

Pon un ancla al final de un título, párrafo o elemento de lista con `{#nombre}` y enlázala desde cualquier sitio con `[texto](#nombre)`. En el libro, al pulsar, pasa solo hasta esa página.

```md
## Parte 1 · Vocabulario {#parte-1}

- **Markdown**: lenguaje de texto plano. {#markdown}

Mira el [índice](#parte-1).
```

### Que quepa en la página

El tamaño de letra es fijo y grande (para que se lea bien), así que cada página admite unas 25 líneas de texto. Si algo no cabe, se corta por abajo. Para comprobarlo, abre el libro con `#check` al final de la dirección (`…/#check`): un aviso en rojo lista las páginas que se pasan. Se arregla con un `---` más para repartir el texto. Las mismas páginas se avisan siempre en la consola del navegador.

## Verlo en tu ordenador

No funciona con doble clic en `index.html` (el navegador bloquea la lectura de archivos). Abre una terminal en esta carpeta y ejecuta:

```bash
python3 -m http.server 8000
```

Luego entra en http://localhost:8000.

## Publicarlo (Netlify)

1. Sube este repositorio a GitHub.
2. En app.netlify.com → **Add new project → Import an existing project**, elige GitHub y este repositorio.
3. Deja **Build command** vacío y **Publish directory** en `.` (ya viene en `netlify.toml`). Pulsa **Deploy**.
4. Cada cambio que subas a `main` se publica solo. En **Project configuration → Change project name** eliges la dirección `nombre.netlify.app`.

Sirve igual en Vercel, GitHub Pages, Cloudflare Pages o cualquier hosting estático.

## Crear otro libro con esta base

1. En GitHub, pulsa **Use this template** (o haz un fork).
2. Cambia el título en `book.config.json`.
3. Sustituye `cover`, `back`, `spine` y `table` en `assets/`.
4. Reescribe `content/guia.md` (o crea otro `.md` y apúntalo en `book.config.json` → `content`).
5. Prueba en local y publica.

Para editar sin instalar nada, puedes hacerlo directamente en GitHub (icono del lápiz en cada archivo) y subir las imágenes con **Add file → Upload files**.

## Cómo se comporta

- **Libro cerrado:** se balancea muy poco; se puede arrastrar para verlo por la portada, el lomo y la contraportada. Con la rueda o pellizcando se acerca y se aleja.
- **Pulsar el libro:** cae sobre la mesa, se abre y hace zoom.
- **Pasar página:** pulsa la esquina inferior de la página, arrastra la hoja o usa las flechas del teclado.
- **Volver al inicio:** pulsa fuera del libro.
- **Sonido:** grabaciones reales (dominio público CC0, con créditos en `assets/sonidos/CREDITS.md`), a volumen bajo y sutil: caída del libro, tapa al abrir y cerrar, y hojas que se pasan (hay tres variantes que se alternan). El enlace «Sonido» de la esquina inferior izquierda lo activa o lo silencia. Para cambiarlos, sustituye los MP3 de `assets/sonidos/` o apúntalos en `book.config.json` con `"sounds": { "drop": "…", "open": "…", "close": "…", "turn": ["…", "…"] }`. En móvil, además, vibra un instante al caer y al pasar hoja.
- **Solo texto:** el enlace de la esquina inferior derecha abre el contenido como texto normal, con tamaño y fondo ajustables, para quien no pueda o no quiera usar el 3D.

## En el móvil

- **En vertical** se enfoca **una página a la vez**, a ancho completo y con letra legible. Se navega como en un lector de libros: toca el borde derecho de la pantalla para ir adelante (de la página izquierda a la derecha, y luego a la hoja siguiente) y el izquierdo para volver. También sirve la esquina inferior de la página, y el pellizco sigue acercando y alejando.
- Una pista breve ("Toca el libro para abrirlo", "Toca el borde…") aparece una sola vez por dispositivo.
- Los enlaces tienen una zona de toque más grande en pantallas táctiles.
- En horizontal en un teléfono la página sigue siendo pequeña: ahí conviene el pellizco o «Solo texto».

## Cómo está hecho

- `index.html`: el visor completo (escena, luces, sombras, páginas, interacción y sonido).
- Librería de libro: [`@objectifthunes/three-book`](https://www.npmjs.com/package/@objectifthunes/three-book) sobre Three.js, cargadas desde unpkg.
- Tipografías: Darker Grotesque (texto) y Caveat (notas a mano), desde Google Fonts. Para cambiarlas, edita el enlace `fonts.googleapis.com` en `index.html` y los nombres en la función de dibujo de páginas.
