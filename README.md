# Silva Martín — Portfolio 2026

Portfolio de diseño industrial (FADU-UBA). Es una página estática: HTML, CSS y JS en `index.html`, sin build.

## Verlo en local

```sh
python3 -m http.server 8000
# y abrí http://localhost:8000
```

Abrirlo con doble clic (`file://`) también funciona, pero no aparecen el botón del CV ni la película de la linterna, porque necesitan un servidor.

## Carpetas

- `img/`: renders, retrato, láminas (`case/`), fotos de Late Call (`fotos/`) y piezas de la marca (`lc/`).
- `video/`: portada (horizontal y vertical) y giros de producto. Exportados a 1280 px o menos, sin audio y con `+faststart`.
- `js/`: motor del scroll de la linterna (`cinematic-scroll.js`) y `mp4box`, código libre de terceros. Licencias en `js/LICENCIAS.txt`.
- `video/linterna/`: la película de la linterna que se mueve con el scroll, en 3 clips que se unen (horizontal y vertical) más sus imágenes fijas de respaldo. El guion (qué se ve en cada punto del scroll) está en `index.html`, en el script `PELÍCULA DE LA LINTERNA`.
- `js/photoswipe/`: visor con zoom de planos, láminas y fotos. Se carga recién al tocar una imagen.
- `modelos/`: objetos en 3D (`.glb`) y la luz de estudio (`estudio.hdr`). Para sumar otro, poné `data-model` y `data-model-alt` en su tarjeta. El visor es `js/model-viewer/` y se carga recién al tocar "Girar en 3D".
- `js/liquid-metal.js`: cromo líquido del logo de Late Call. Usa `img/lc/wordmark-liquido.webp`, que se genera a partir del logo.
- `fonts/`: las tres tipografías del sitio, guardadas acá. Licencias en `fonts/LICENCIAS.txt`.
- `linterna/`, `umbra/`, `jarra/`, `bob-esponja/`, `late-call/`, `blueprint-lab/`, `doblet/`: el link para compartir de cada proyecto (ej. `/jarra/`). Muestran su vista previa (`img/links/`) y abren el proyecto en el portfolio. Si sumás un proyecto, ponele `data-slug` a su tarjeta y copiá una de estas carpetas.
- `cv/silva-martin-cv.pdf`: si existe, los botones "Descargar CV" aparecen solos.

## Antes de publicar

En el `<head>`, reemplazá `https://tinchossilva-web.github.io/portfolio/` por la URL real (aparece en canonical, og:url, og:image, twitter:image y JSON-LD).
