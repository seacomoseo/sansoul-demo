---
slug: espaciado-y-pips
title: Márgenes, valores hermanos e indicadores
seo:
  noindex: true
tpl:
  sections:
    - id: hero
      box:
        cols: 2
        cols_vs: 1
        url: "#hero"
      boxes:
        - color: light
          get:
            - from: espaciado_and_pips_hero.box1.title
              to: title
            - from: espaciado_and_pips_hero.box1.md
              to: md
        - color: light
          btn_full: false
          btn_mt: 0
          get:
            - from: espaciado_and_pips_hero.box2.title
              to: title
            - from: espaciado_and_pips_hero.box2.md
              to: md
        - btn_full: true
          btn_mt: 1
          btn_mt_vl: 2
          get:
            - from: espaciado_and_pips_hero.box3.title
              to: title
            - from: espaciado_and_pips_hero.box3.md
              to: md
        - color: light
          box:
            btn_full: true
          boxes:
            - url: "#hero"
              get:
                - from: espaciado_and_pips_hero.box4.box1.title
                  to: title
                - from: espaciado_and_pips_hero.box4.box1.label
                  to: label
            - url: "#hero"
              btn_full: false
              btn_mt_vl: 2
              get:
                - from: espaciado_and_pips_hero.box4.box2.title
                  to: title
                - from: espaciado_and_pips_hero.box4.box2.label
                  to: label
          get:
            - from: espaciado_and_pips_hero.box4.title
              to: title
      get:
        - from: espaciado_and_pips_hero.title
          to: title
        - from: espaciado_and_pips_hero.box.label
          to: box.label
    - id: margenes
      box:
        cols: 2
        cols_vs: 1
      boxes:
        - mt: 0
          mt_vl: 2
          step:
            mt: 0
            mt_vl: 0
          get:
            - from: margenes.box1.title
              to: title
            - from: margenes.box1.md
              to: md
            - from: margenes.box1.steps
              to: steps
        - custom: indicadores
          remap:
            - from: custom
              to: target
          url: "#{{ set target }}"
          faq:
            mt: 1
            mt_vl: 3
          get:
            - from: margenes.box2.title
              to: title
            - from: margenes.box2.label
              to: label
            - from: margenes.box2.md
              to: md
            - from: margenes.box2.faqs
              to: faqs
      get:
        - from: margenes.title
          to: title
    - id: indicadores
      box:
        cols: 2
        cols_vs: 1
        slider: true
        time: 0
        pips: pill
      get:
        - from: indicadores.title
          to: title
        - from: indicadores.boxes
          to: boxes
    - id: defaults-de-bloques
      boxes:
        - dot:
            align_x: flex-start
            mt: 0
            mt_vl: 2
            btn: cta
            ga4: none
          when:
            align_x: flex-start
            mt: 0
            mt_vl: 2
          gss:
            id: null
            sheet: 0
            mt: 0
            mt_vl: 2
          get:
            - from: defaults_bloques.box1.dots
              to: dots
            - from: defaults_bloques.box1.whens
              to: whens
      get:
        - from: defaults_bloques.title
          to: title
espaciado_and_pips_hero:
  title: Ancho y separación del botón de caja
  box:
    label: Acción de muestra
  box1:
    title: Fondo y ancho predeterminado
    md: El botón ocupa todo el ancho cuando su propia caja tiene fondo.
  box2:
    title: Fondo con ancho automático
    md: btn_full false conserva el ancho del contenido y btn_mt 0 elimina el margen automático.
  box3:
    title: Ancho completo sin fondo
    md: El ancho completo también puede activarse sin fondo. El margen crece de uno a dos em.
  box4:
    title: Herencia y anulación explícita
    box1:
      title: Botón heredado
      label: Ancho completo
    box2:
      title: Botón con anulación
      label: Ancho automático
margenes:
  title: Márgenes de caja y de bloques
  box1:
    title: Separación explícita cero
    md: El bloque siguiente conserva margen cero en todos los tamaños.
    steps:
      - title: Primer paso
        md: Texto de muestra.
      - title: Segundo paso
        md: Otro texto de muestra.
  box2:
    title: Separación adaptable
    label: Ver indicadores
    md: El enlace toma su destino de una clave hermana después de remap.
    faqs:
      - title: ¿Qué cambia con el tamaño?
        md: El margen superior se interpola entre uno y tres em.
indicadores:
  title: Indicadores pill
  boxes:
    - title: Uno
      md: Primer elemento del slider.
    - title: Dos
      md: Segundo elemento del slider.
    - title: Tres
      md: Tercer elemento del slider.
defaults_bloques:
  title: Acciones circulares y horarios
  box1:
    dots:
      - url: /componentes/
        label: Componentes
        il: construction
      - url: /divisores/
        label: Divisores
        il: cut
    whens:
      - days: Lunes a viernes
        hours: 9–17 h
      - days: Sábados
        hours: 10–13 h
---
