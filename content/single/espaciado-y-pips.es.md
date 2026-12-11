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
      url: '#hero'
    boxes:
    - color: light
      get:
      - from: buttons.boxes.0.title
        to: title
      - from: buttons.boxes.0.md
        to: md
    - color: light
      btn_full: false
      btn_mt: 0
      get:
      - from: buttons.boxes.1.title
        to: title
      - from: buttons.boxes.1.md
        to: md
    - btn_full: true
      btn_mt: 1
      btn_mt_vl: 2
      get:
      - from: buttons.boxes.2.title
        to: title
      - from: buttons.boxes.2.md
        to: md
    - color: light
      box:
        btn_full: true
      boxes:
      - url: '#hero'
        get:
        - from: buttons.inherit.boxes.0.title
          to: title
        - from: buttons.inherit.boxes.0.label
          to: label
      - url: '#hero'
        btn_full: false
        btn_mt_vl: 2
        get:
        - from: buttons.inherit.boxes.1.title
          to: title
        - from: buttons.inherit.boxes.1.label
          to: label
      get:
      - from: buttons.inherit.title
        to: title
    get:
    - from: buttons.title
      to: title
    - from: buttons.label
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
      - from: margins.zero.title
        to: title
      - from: margins.zero.md
        to: md
      - from: margins.zero.steps
        to: steps
    - custom: indicadores
      remap:
      - from: custom
        to: target
      url: '#{{ set target }}'
      faq:
        mt: 1
        mt_vl: 3
      get:
      - from: margins.fluid.title
        to: title
      - from: margins.fluid.label
        to: label
      - from: margins.fluid.md
        to: md
      - from: margins.fluid.faqs
        to: faqs
    get:
    - from: margins.title
      to: title
  - id: indicadores
    box:
      cols: 2
      cols_vs: 1
      slider: true
      time: 0
      pips: pill
    get:
    - from: pips.title
      to: title
    - from: pips.boxes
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
      - from: block_defaults.dots
        to: dots
      - from: block_defaults.whens
        to: whens
    get:
    - from: block_defaults.title
      to: title
buttons:
  title: Ancho y separación del botón de caja
  label: Acción de muestra
  boxes:
  - title: Fondo y ancho predeterminado
    md: El botón ocupa todo el ancho cuando su propia caja tiene fondo.
  - title: Fondo con ancho automático
    md: btn_full false conserva el ancho del contenido y btn_mt 0 elimina el margen automático.
  - title: Ancho completo sin fondo
    md: El ancho completo también puede activarse sin fondo. El margen crece de uno a dos em.
  inherit:
    title: Herencia y anulación explícita
    boxes:
    - title: Botón heredado
      label: Ancho completo
    - title: Botón con anulación
      label: Ancho automático
margins:
  title: Márgenes de caja y de bloques
  zero:
    title: Separación explícita cero
    md: El bloque siguiente conserva margen cero en todos los tamaños.
    steps:
    - title: Primer paso
      md: Texto de muestra.
    - title: Segundo paso
      md: Otro texto de muestra.
  fluid:
    title: Separación adaptable
    label: Ver indicadores
    md: El enlace toma su destino de una clave hermana después de remap.
    faqs:
    - title: ¿Qué cambia con el tamaño?
      md: El margen superior se interpola entre uno y tres em.
pips:
  title: Indicadores pill
  boxes:
  - title: Uno
    md: Primer elemento del slider.
  - title: Dos
    md: Segundo elemento del slider.
  - title: Tres
    md: Tercer elemento del slider.
block_defaults:
  title: Acciones circulares y horarios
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
