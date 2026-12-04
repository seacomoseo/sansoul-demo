---
slug: calendario
title: Calendario y agenda
seo:
  noindex: true
tpl:
  sections:
    - id: calendario
      size: lg
      boxes:
        - list:
            type: event
            view: calendar
            date: 2024-02-01 00:00:00
            end: 2024-03-31 23:59:59
            max: 100
            mt: 1
          get:
            - from: calendar_hero.title
              to: title
            - from: calendar_hero.md
              to: md
    - id: articulos
      boxes:
        - list:
            type: blog
            max: 3
          get:
            - from: articulos.title
              to: title
            - from: articulos.md
              to: md
calendar_hero:
  title: Eventos por fecha
  md: Elige mes, año o agenda. En la vista anual se ven los doce meses y se marcan todos los días de cada evento. En móvil, el mes usa un calendario compacto; toca una fecha marcada para consultar sus eventos. En pantallas amplias, las barras mensuales abarcan todos los días del evento y los solapamientos ocupan filas distintas.
articulos:
  title: Artículos en su lista habitual
  md: Para noticias y artículos conservamos la lista cronológica de tarjetas como vista predeterminada.
---
