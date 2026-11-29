<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="What If Lab media"></p>

[English](README.md) · [Français](README.fr.md) · **Español** · [Deutsch](README.de.md)

# What If Lab media

Alojamiento de vídeos de los reels @whatiflab.science. El repositorio sirve 22 vídeos MP4 cortos de la carpeta `v/` mediante GitHub Pages, para poder obtenerlos por URL directa.

**Sitio publicado:** https://blgymtr.github.io/whatiflab-media/

## Por qué existe

Publicar un reel en Instagram mediante un flujo automatizado exige que el vídeo esté disponible en una URL directa pública. Un alojamiento estático gratuito lo resuelve: cada vídeo terminado se sube a este repositorio y lo sirve GitHub Pages. El repositorio es ese almacén para los reels de @whatiflab.science.

## Qué hace

- Sirve 22 vídeos MP4 verticales cortos desde la carpeta `v/`, cada uno accesible por una URL directa.
- Nombra los archivos con un número correlativo y un tema, por ejemplo `01_moon-disappears.mp4`, `02_black-hole.mp4` y `22_magnetic-field.mp4`.
- Incluye una página provisional de una línea (`index.html`) para que la raíz del sitio responda.

## Para qué sirve

- Pasar una URL de vídeo pública a un paso de publicación en Instagram.
- Mantener un archivo de los reels científicos «y si» terminados.
- Reutilizar los mismos archivos en otros sitios, ya que cada uno tiene una dirección estable.
- Comprobar rápido qué temas ya se publicaron gracias a los nombres numerados.

## Ideas para el futuro

- Añadir un archivo de manifiesto (por ejemplo JSON) que relacione cada archivo con su texto, tema y estado de publicación.
- Añadir imágenes de portada para previsualizar un vídeo sin descargarlo.
- Sustituir la página provisional por un índice que liste los vídeos.
- Añadir un pequeño script que compruebe que cada archivo de `v/` es un MP4 reproducible del tamaño esperado.
- Definir un esquema sencillo de versiones, por si un vídeo se vuelve a renderizar y la URL debe seguir igual.
- Documentar la regla de nombres y cómo se añaden vídeos nuevos.

## Cómo se ve

![Fotogramas de seis vídeos de What If Lab](docs/images/contact-sheet.png)

*Un fotograma de cada uno de seis vídeos (01_moon-disappears, 02_black-hole, 05_earth-stops, 12_hole-through-earth, 17_earth-rings, 22_magnetic-field): una pregunta «What if» como título con una ilustración sencilla debajo.*

## Contenido

- `index.html`: una página de marcador de una sola línea
- `v/`: los vídeos MP4 (22 archivos, numerados y nombrados por tema, unos 170 MB en total)

Este repositorio contiene solo archivos multimedia. No hay código, datos personales ni claves.
