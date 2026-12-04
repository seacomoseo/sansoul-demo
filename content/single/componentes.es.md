---
slug: componentes
title: Componentes de SanSoul
sum: Muestrario funcional de secciones, cajas y bloques con recursos locales.
icon: construction
seo:
  noindex: true
tpl:
  sections:
    - file: example
example:
  title: Componentes disponibles
  box1:
    title: Cajas y acciones
    sub: Texto, imagen, botones y fondos
    box1:
      title: Una caja con imagen
      sub: Recursos locales
      alt: Imagen local de muestra
      md: Las cajas combinan texto, medios y enlaces internos.
      label: Ver ficha
    box2:
      title: Abrir un modal
      md: Los modales permiten añadir contenido complementario.
      label: Ver detalle
  box2:
    title: Pasos, galería y preguntas
    sub: Bloques que se pueden combinar en una misma sección
    steps:
      - title: Primer paso
        sub: Estructura
        icon: looks_one
        md: Un bloque de pasos presenta una secuencia breve.
      - title: Segundo paso
        sub: Contenido
        icon: looks_two
        md: Cada paso admite título, icono, subtítulo y Markdown.
    imgs:
      - /u/base/poster.png
      - /u/base/icon.png
      - /u/base/poster.svg
    faqs:
      - title: ¿Se pueden combinar varios bloques?
        md: Sí. La composición de esta sección reúne pasos, galería y preguntas frecuentes.
      - title: ¿Hace falta contenido remoto?
        md: No. Las imágenes usan recursos incluidos en el proyecto.
  box3:
    title: Reseñas de muestra
    sub: Datos ficticios para visualizar tarjetas y slider
    reviews:
      - title: Visitante de prueba
        sub: Opinión ficticia
        img: /u/base/icon.png
        rating: 4
        md: Una tarjeta de reseña admite imagen, valoración, texto y datos breves.
      - title: Otra persona de prueba
        sub: Opinión ficticia
        img: /u/base/icon.svg
        rating: 5
        md: Este contenido no representa una reseña real.
  box4:
    title: Formulario sin envío
    sub: Solo para revisar el componente en local
    form:
      label: Enviar prueba
      consent: Acepto el uso ficticio de estos datos para la demostración.
    inputs:
      - type: text
        name: Nombre de prueba
        req: true
      - type: mail
        name: Email de prueba
        req: true
      - type: select
        name: Tema
        items:
          - label: Componentes
            key: componentes
          - label: Colecciones
            key: colecciones
      - type: area
        name: Mensaje de prueba
        req: true
  box5:
    title: Mapa de muestra
    sub: Punto neutro; no representa una dirección
    geos:
      - type: point
        label: Punto de demostración
        geo: '{"type":"Point","coordinates":[0,0]}'
  modal1:
    title: Detalle complementario
    sub: Contenido dentro de un modal
    md: Este modal demuestra cómo añadir una capa de detalle sin sacar al visitante de la página.
---
Esta página reúne ejemplos visuales de cajas, acciones, pasos, galería, preguntas frecuentes, reseñas, formulario, mapa y modal.

El formulario es solo una muestra local. No envíes datos personales.
