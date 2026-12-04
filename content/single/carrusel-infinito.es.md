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
            - from: carrusel_infinito_hero.box1.title
              to: title
            - from: carrusel_infinito_hero.box1.md
              to: md
            - from: carrusel_infinito_hero.box1.label
              to: label
        - id: tarjeta-dos
          get:
            - from: carrusel_infinito_hero.box2.title
              to: title
            - from: carrusel_infinito_hero.box2.md
              to: md
        - id: tarjeta-tres
          get:
            - from: carrusel_infinito_hero.box3.title
              to: title
            - from: carrusel_infinito_hero.box3.md
              to: md
        - id: tarjeta-cuatro
          get:
            - from: carrusel_infinito_hero.box4.title
              to: title
            - from: carrusel_infinito_hero.box4.md
              to: md
        - id: tarjeta-cinco
          get:
            - from: carrusel_infinito_hero.box5.title
              to: title
            - from: carrusel_infinito_hero.box5.md
              to: md
        - id: tarjeta-seis
          get:
            - from: carrusel_infinito_hero.box6.title
              to: title
            - from: carrusel_infinito_hero.box6.md
              to: md
        - id: tarjeta-siete
          get:
            - from: carrusel_infinito_hero.box7.title
              to: title
            - from: carrusel_infinito_hero.box7.md
              to: md
        - id: tarjeta-ocho
          get:
            - from: carrusel_infinito_hero.box8.title
              to: title
            - from: carrusel_infinito_hero.box8.md
              to: md
      get:
        - from: carrusel_infinito_hero.title
          to: title
        - from: carrusel_infinito_hero.md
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
        - from: section2.title
          to: title
        - from: section2.md
          to: md
        - from: section2.boxes
          to: boxes
carrusel_infinito_hero:
  title: Continuidad con elementos originales
  md: Arrastra horizontalmente o usa las flechas para pasar del ocho al uno en ambos sentidos. Los indicadores conservan el número original y los enlaces mantienen su foco. El movimiento automático está desactivado en este ejemplo.
  box1:
    title: Uno
    md: Primer elemento, que vuelve después del ocho.
    label: Ver componentes
  box2:
    title: Dos
    md: Segunda tarjeta del recorrido.
  box3:
    title: Tres
    md: Tercera tarjeta del recorrido.
  box4:
    title: Cuatro
    md: Cuarta tarjeta del recorrido.
  box5:
    title: Cinco
    md: Quinta tarjeta del recorrido.
  box6:
    title: Seis
    md: Sexta tarjeta del recorrido.
  box7:
    title: Siete
    md: Séptima tarjeta del recorrido.
  box8:
    title: Ocho
    md: Última tarjeta, seguida de nuevo por la primera.
section2:
  title: Sin contenido suficiente
  md: Este carrusel conserva sus extremos cuando no hay suficientes tarjetas fuera de la vista para mantener una vuelta continua.
  boxes:
    - title: Uno
      md: Un elemento.
    - title: Dos
      md: Otro elemento.
---
