---
slug: carrusel-infinito
title: Carrusel infinito opcional
seo:
  noindex: true
tpl:
  sections:
  - id: continuidad-con-elementos-originales
    box:
      cols: 2
      cols_vs: 1
      slider: true
      infinite: true
      time: 0
      pips: pill
      arrows: main
    boxes:
    - id: tarjeta-uno
      url: /componentes/
      get:
      - from: carousel_loop.boxes.0.title
        to: title
      - from: carousel_loop.boxes.0.md
        to: md
      - from: carousel_loop.boxes.0.label
        to: label
    - id: tarjeta-dos
      get:
      - from: carousel_loop.boxes.1.title
        to: title
      - from: carousel_loop.boxes.1.md
        to: md
    - id: tarjeta-tres
      get:
      - from: carousel_loop.boxes.2.title
        to: title
      - from: carousel_loop.boxes.2.md
        to: md
    - id: tarjeta-cuatro
      get:
      - from: carousel_loop.boxes.3.title
        to: title
      - from: carousel_loop.boxes.3.md
        to: md
    - id: tarjeta-cinco
      get:
      - from: carousel_loop.boxes.4.title
        to: title
      - from: carousel_loop.boxes.4.md
        to: md
    - id: tarjeta-seis
      get:
      - from: carousel_loop.boxes.5.title
        to: title
      - from: carousel_loop.boxes.5.md
        to: md
    - id: tarjeta-siete
      get:
      - from: carousel_loop.boxes.6.title
        to: title
      - from: carousel_loop.boxes.6.md
        to: md
    - id: tarjeta-ocho
      get:
      - from: carousel_loop.boxes.7.title
        to: title
      - from: carousel_loop.boxes.7.md
        to: md
    get:
    - from: carousel_loop.title
      to: title
    - from: carousel_loop.md
      to: md
  - id: sin-contenido-suficiente
    box:
      cols: 2
      cols_vs: 1
      slider: true
      infinite: true
      time: 0
      pips: dot
    get:
    - from: carousel_ends.title
      to: title
    - from: carousel_ends.md
      to: md
    - from: carousel_ends.boxes
      to: boxes
carousel_loop:
  title: Continuidad con elementos originales
  md: Arrastra horizontalmente o usa las flechas para pasar del ocho al uno en ambos sentidos. Los indicadores conservan el número original y los enlaces mantienen su foco. El movimiento automático está desactivado en este ejemplo.
  boxes:
  - title: Uno
    label: Ver componentes
    md: Primer elemento, que vuelve después del ocho.
  - title: Dos
    md: Segunda tarjeta del recorrido.
  - title: Tres
    md: Tercera tarjeta del recorrido.
  - title: Cuatro
    md: Cuarta tarjeta del recorrido.
  - title: Cinco
    md: Quinta tarjeta del recorrido.
  - title: Seis
    md: Sexta tarjeta del recorrido.
  - title: Siete
    md: Séptima tarjeta del recorrido.
  - title: Ocho
    md: Última tarjeta, seguida de nuevo por la primera.
carousel_ends:
  title: Sin contenido suficiente
  md: Este carrusel conserva sus extremos cuando no hay suficientes tarjetas fuera de la vista para mantener una vuelta continua.
  boxes:
  - title: Uno
    md: Un elemento.
  - title: Dos
    md: Otro elemento.
---
