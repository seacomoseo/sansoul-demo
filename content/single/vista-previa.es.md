---
slug: vista-previa
title: Vista previa visual de SanSoul
sum: Edita este título, resumen e imagen en Sveltia. El iframe actualiza la página real sin guardar.
img: /u/base/poster.png
seo:
  noindex: true
tpl:
  sections:
    - id: hero
      name: Presentación vinculada a los campos de página
      color: main-light
      boxes:
        - get:
            - to: title
            - from: sum
              to: md
            - to: img
          hn: h1
    - id: preview-story
      boxes:
        - img: /u/base/poster.png
          ratio: 16/9
          get:
            - from: preview_story.title
              to: title
            - from: preview_story.md
              to: md
            - from: preview_story.alt
              to: alt
    - id: preview-card
      boxes:
        - img: /u/base/icon.png
          ratio: 16/9
          get:
            - from: preview_card.title
              to: title
            - from: preview_card.md
              to: md
            - from: preview_card.alt
              to: alt
preview_story:
  title: Una sección editable
  md: Este texto se actualiza al escribir. La vista previa aproxima el Markdown de SanSoul y admite iconos, tablas y medios remotos.
  alt: Imagen de muestra
preview_card:
  title: Una segunda sección
  md: Los campos enlazados se actualizan sin guardar. Añadir, quitar o reordenar secciones y cambiar condiciones requiere recompilar con Hugo.
  alt: Icono de ejemplo
---
