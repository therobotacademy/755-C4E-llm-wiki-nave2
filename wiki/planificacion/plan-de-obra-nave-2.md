---
title: Plan de obra – Nave 2
topic: planificacion
tags: [planificacion]
sources: [Plan de obra nave 2 Rev0, s.f.]
raw: [../../raw/planificacion/plan-de-obra-nave-2-rev0.md]
updated: 2026-12-16
---

# Plan de obra – Nave 2

## Summary
Plan del montaje de la estructura metálica de la nave 2. Tiene **16 tareas (T01–T16)**, desde el replanteo hasta la recepción. Revisión vigente: **Rev0**. Calculado con [PL-03](../contrato/reglas-de-planificacion-pl-03.md), el **fin de obra es el día 43**, y el camino crítico va por cimentación → estructura principal → cubierta (ver [Holgura y camino crítico](holgura-y-camino-critico.md)).

## Revisiones

| Rev | Fuente | Estado | Fin de obra | Cambios |
|---|---|---|---|---|
| Rev0 | [raw](../../raw/planificacion/plan-de-obra-nave-2-rev0.md) | **vigente** | día 43 | primera versión |
| Rev1 | — | pendiente de ingerir | — | la sustituirá |

## Tareas y calendario (Rev0)

Leyenda: ES/EF = inicio y fin más tempranos; LS/LF = inicio y fin más tardíos; días laborables según PL-03. Calculado aplicando PL-03; el plan no trae fechas.

| Tarea | Descripción | Dur | Pred | ES | EF | LS | LF | Holgura |
|---|---|---|---|---|---|---|---|---|
| T01 | Replanteo y topografía | 2 | — | 1 | 2 | 1 | 2 | **0** |
| T02 | Excavación de zapatas | 5 | T01 | 3 | 7 | 3 | 7 | **0** |
| T03 | Hormigonado de zapatas | 4 | T02 | 8 | 11 | 8 | 11 | **0** |
| T04 | Curado de zapatas | 7 | T03 | 12 | 18 | 12 | 18 | **0** |
| T05 | Fabricación en taller y suministro del acero | 10 | T01 | 3 | 12 | 9 | 18 | 6 |
| T06 | Montaje de pilares | 6 | T04, T05 | 19 | 24 | 19 | 24 | **0** |
| T07 | Montaje de vigas de pórtico | 5 | T06 | 25 | 29 | 25 | 29 | **0** |
| T08 | Arriostramientos | 3 | T07 | 30 | 32 | 30 | 32 | **0** |
| T09 | Montaje de vigas de entreplanta | 4 | T07 | 30 | 33 | 34 | 37 | 4 |
| T10 | Chapa colaborante de entreplanta | 3 | T09 | 34 | 36 | 38 | 40 | 4 |
| T11 | Hormigonado del forjado de entreplanta | 2 | T10 | 37 | 38 | 41 | 42 | 4 |
| T12 | Correas de cubierta | 4 | T08 | 33 | 36 | 33 | 36 | **0** |
| T13 | Panel de cubierta | 6 | T12 | 37 | 42 | 37 | 42 | **0** |
| T14 | Cerramiento de fachada | 8 | T08 | 33 | 40 | 35 | 42 | 2 |
| T15 | Pintura intumescente | 5 | T08, T09 | 34 | 38 | 38 | 42 | 4 |
| T16 | Recepción de la estructura | 1 | T11, T13, T14, T15 | 43 | 43 | 43 | 43 | **0** |

**Fin de obra (Rev0): día 43.**

## Estructura de la red
- **Arranque:** T01, de la que salen dos ramas en paralelo: cimentación (T02 → T03 → T04) y acero (T05).
- **Unión 1:** T06 (pilares) espera a que terminen **T04 y T05**. La cimentación necesita 18 días y el acero 12, así que el acero tiene **6 días de margen**.
- **Tronco:** T06 → T07. Después de T07 la red se abre:
  - **Cubierta:** T08 → T12 → T13 (crítica)
  - **Fachada:** T08 → T14 (holgura 2)
  - **Entreplanta:** T09 → T10 → T11 (holgura 4)
  - **Pintura:** T15 depende de T08 y T09 (holgura 4)
- **Cierre:** T16 (recepción) necesita T11, T13, T14 y T15.

## Puntos sensibles (Rev0)
- **Curado de zapatas (T04, 7 días)** es el tramo crítico más largo de la cimentación. Cualquier retraso en excavación u hormigonado mueve el fin de obra día por día.
- **Suministro de acero (T05)**: con 6 días de margen, un retraso de más de 6 días lo vuelve crítico y desplaza T06.
- **Cerramiento de fachada (T14)**: solo 2 días de margen. Es la primera rama no crítica que pasaría a crítica.

## See Also
- [Holgura y camino crítico](holgura-y-camino-critico.md)
- [Reglas de planificación (PL-03)](../contrato/reglas-de-planificacion-pl-03.md)
