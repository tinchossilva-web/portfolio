# Silva Martín — Portfolio 2026

Portfolio de diseño industrial (FADU-UBA). Es una página estática: HTML, CSS y JS en `index.html`, sin dependencias ni build.

## Verlo en local

```sh
python3 -m http.server 8000
# y abrí http://localhost:8000
```

Abrirlo con doble clic (`file://`) también funciona, pero el botón del CV no aparece porque necesita un servidor.

## Carpetas

- `img/`: renders, retrato, láminas (`case/`), fotos de Late Call (`fotos/`) y piezas de la marca (`lc/`).
- `video/`: portada (horizontal y vertical) y giros de producto. Exportados a 1280 px o menos, sin audio y con `+faststart`.
- `cv/silva-martin-cv.pdf`: si existe, los botones "Descargar CV" aparecen solos.

## Antes de publicar

En el `<head>`, reemplazá `https://tinchossilva-web.github.io/portfolio/` por la URL real (aparece en canonical, og:url, og:image, twitter:image y JSON-LD).
