# Todo lo que callé · libro 3D

Libro 3D interactivo hecho con Three.js: un libro de tapa dura que flota sobre una mesa de cuero, cae al tocarlo, se abre y se lee página a página. Funciona en escritorio y en móvil.

Es un sitio estático: no hay que instalar nada ni compilar. **Para hacer otro libro solo cambias imágenes y `book.config.json`.**

## Qué se edita y dónde

| Quiero cambiar | Archivo |
| --- | --- |
| Título, medidas, grosor de la hoja y lista de páginas | `book.config.json` |
| Portada | `assets/libro/portada.webp` |
| Contraportada | `assets/libro/contraportada.webp` |
| Lomo | `assets/libro/lomo.webp` |
| Páginas (una imagen por página, en orden) | `assets/libro/paginas/01.png … 13.png` |
| La mesa del fondo | `assets/table.jpg` |

No hace falta tocar `index.html`: es el visor.

## Medidas (todo sale de los píxeles)

El visor calcula el libro entero a partir de los píxeles de las imágenes (`dims` en `book.config.json`, a 300 ppp), así que se ve con sus proporciones reales sin deformar nada:

| Pieza | Píxeles | Medida real (300 ppp) |
| --- | --- | --- |
| Portada y contraportada | 1721 × 2621 | 145,7 × 221,9 mm |
| Lomo | 249 × 2621 | 21,1 mm de grosor |
| Página | 1749 × 2481 | A5, 148 × 210 mm |

- **Tapa:** se muestra entera. La hoja A5 queda ~6 mm más baja que la tapa por arriba y por abajo, como en una tapa dura.
- **Recorte de las hojas:** la portada es 2,3 mm más estrecha que la página, así que cada imagen de página se recorta unos 3 mm por cada lado (siempre dentro del margen en blanco; no se pierde texto).
- **Grosor:** lo fija el lomo. `paperThickness` (grosor de cada hoja) está ajustado para que la cara del lomo mida 249/2621 = 0,095 del alto del libro; si cambias el número de páginas o el lomo, vuelve a ajustarlo (el valor sale de `window.__dbg.spineRatio` abriendo la página con `#debug`).
- **Páginas en blanco:** una imagen toda blanca se sustituye por una hoja blanca ligera. El libro se completa con hojas en blanco hasta un múltiplo de 4 caras.
- **Mesa:** foto cenital en horizontal (16 : 9), con el centro libre.

Si falta la portada, la contraportada o el lomo, se pone una tapa negra de relleno; el libro no se rompe.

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

Sirve igual en Vercel, GitHub Pages, Cloudflare Pages o cualquier hosting estático.

## Cómo se comporta

- **Libro cerrado:** se balancea muy poco; se puede arrastrar para verlo por la portada, el lomo y la contraportada. Con la rueda o pellizcando se acerca y se aleja.
- **Pulsar el libro:** cae sobre la mesa, se abre y hace zoom.
- **Pasar página:** pulsa la esquina inferior de la página, arrastra la hoja o usa las flechas del teclado.
- **Volver al inicio:** pulsa fuera del libro.
- **Sonido:** grabaciones reales (dominio público CC0, con créditos en `assets/sonidos/CREDITS.md`), a volumen bajo. El enlace «Sonido» de la esquina inferior izquierda lo activa o lo silencia. Se pueden sustituir los MP3 de `assets/sonidos/` o apuntarlos en `book.config.json` con `"sounds": { "drop": "…", "open": "…", "close": "…", "turn": ["…", "…"] }`. En móvil, además, vibra un instante al caer y al pasar hoja.

## En el móvil

- **En vertical** se enfoca **una página a la vez**, a ancho completo. Toca el borde derecho de la pantalla para ir adelante y el izquierdo para volver; también sirve la esquina inferior de la página, y el pellizco acerca y aleja.
- Una pista breve aparece una sola vez por dispositivo.

## Cómo está hecho

- `index.html`: el visor completo (escena, luces, sombras, páginas, interacción y sonido).
- Librería de libro: [`@objectifthunes/three-book`](https://www.npmjs.com/package/@objectifthunes/three-book) sobre Three.js, cargadas desde unpkg.
- Tipografía de la interfaz: Darker Grotesque, desde Google Fonts.
