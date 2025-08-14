# Curso de Portugués — Niveles A1 a B2 (Portugal)

Autor: **Rubén Muñoz Valadés**

Este paquete contiene un sitio web estático listo para publicar en **GitHub Pages**. Incluye estructura por niveles (A1→B2), frases, diálogos, diseño moderno y reproductor para pistas **MP3**.

## Publicación en GitHub Pages (paso a paso)

1. Crea un repositorio nuevo en GitHub llamado `curso-portugues-b2`.
2. Sube **todo el contenido** de esta carpeta al repositorio (mantén las rutas).
3. En **Settings → Pages**, selecciona la rama `main` y carpeta `/root` (o `/docs` si prefieres mover los archivos).
4. Guarda. En 1–2 minutos tendrás tu web pública en GitHub Pages.

## Estructura

```
assets/
  img/ (iconos e imágenes)
  audio/ (pistas MP3)
data/
  A1.json, A2.json, B1.json, B2.json
index.html
README.md
```

## Audios MP3

- Por motivos de **licencias** y tamaño del repositorio, este paquete incluye **espacios reservados** (placeholders) para MP3 en `assets/audio/`.
- Cuando dispongas de las pistas (voz limpia, 10–15 min), guárdalas en `assets/audio/` y actualiza los `src` en los archivos JSON del nivel correspondiente. El reproductor las mostrará automáticamente.
- Si ya tienes URLs directas a MP3 libres de derechos, también puedes ponerlas como `src` (URL absoluta).

> **Sugerencia**: Si quieres, puedo prepararte una versión con pistas integradas que cumplan licencia libre (CC0/CC-BY) y duración solicitada.

## Editar contenido

- Todas las frases y diálogos viven en `data/NIVEL.json`.
- Modifica las listas para añadir/quitar elementos. No necesitas tocar el HTML ni el JS.

## Descarga de material

- El sitio no requiere backend. Funciona 100 % en GitHub Pages.
- Puedes añadir PDFs de práctica, hojas de ejercicios, etc., en `assets/` y enlazarlos desde `index.html`.

---

**Créditos**: Diseño estático con CSS ligero y JS vanilla. Iconos SVG incluidos en `assets/img`.