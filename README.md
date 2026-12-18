# Anime Tops: listas completas

Cada carpeta es la lista de un video. La carpeta `assets` tiene la foto del canal, que comparten todas las páginas. La página lee el Excel `data.xlsx` de su carpeta y muestra las canciones en orden alfabético, con buscador y filtro por temporada.

## Publicar en GitHub Pages (una sola vez)

1. Crea un repositorio **público** en GitHub, por ejemplo `anime-tops`.
2. Sube el contenido de esta carpeta: **Add file → Upload files**, arrastras todo y le das **Commit changes**.
3. Ve a **Settings → Pages**. En *Source* elige **Deploy from a branch**, rama `main`, carpeta `/ (root)` y **Save**.
4. En uno o dos minutos la página queda en:
   `https://TU-USUARIO.github.io/anime-tops/2026-openings/`

Ese es el link que va en la descripción del video.

## Nuevo video

1. Copia la carpeta `2026-openings` con otro nombre, por ejemplo `2026-endings`.
2. Reemplaza `data.xlsx` por el Excel nuevo (con el mismo nombre).
3. En `index.html`, cambia el título dentro de `CONFIG` (al inicio del `<script>`). Ahí también están el nombre del canal, la foto y el link opcional a tu canal.
4. Sube la carpeta al repo. El link nuevo es `https://TU-USUARIO.github.io/anime-tops/2026-endings/`.

Si solo cambias el Excel de una carpeta existente, la página se actualiza sola.

## Formato del Excel

- **Hoja 1:** el top. Columnas: Anime | Canción (`"Título" by Artista`). Las demás columnas se ignoran.
- **Hojas 2 en adelante:** una por temporada, con el nombre de la temporada como nombre de hoja (Winter, Spring, Summer, Fall). Columnas: Anime | Song | Score.
- La temporada de cada canción se obtiene buscando la misma fila (anime + canción) en las hojas de temporada. El puntaje y el puesto nunca se muestran.

## Probar en tu PC antes de subir

Abrir `index.html` con doble clic no funciona, porque el navegador bloquea la lectura del Excel desde archivos locales. En la carpeta del proyecto ejecuta:

```
python -m http.server
```

y abre `http://localhost:8000/2026-openings/`.
