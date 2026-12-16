---
title: Plan de obra – Nave 2
topic: planificacion
tags: [planificacion]
sources: [Plan de obra nave 2 Rev0, s.f.; Plan de obra nave 2 Rev1, s.f.; Acta 1 nave 2, s.f.; Acta 2 nave 2, s.f.; Acta 3 nave 2, s.f.]
raw: [../../raw/planificacion/plan-de-obra-nave-2-rev0.md, ../../raw/planificacion/plan-de-obra-nave-2-rev1.md, ../../raw/seguimiento/acta-1-reunion-semanal-nave-2.md, ../../raw/seguimiento/acta-2-reunion-semanal-nave-2.md, ../../raw/seguimiento/acta-3-reunion-semanal-nave-2.md]
updated: 2026-12-16
---

# Plan de obra – Nave 2

## Summary
Plan del montaje de la estructura metálica de la nave 2: **17 tareas (T01–T17)**, desde el replanteo hasta la recepción. Plan vigente: **Rev1**, que recoge las Actas 1–3 y sustituye a Rev0. Se comprobó tarea a tarea que coincide exactamente con Rev0 + Actas 1–3. Calculado con [PL-03](../contrato/reglas-de-planificacion-pl-03.md), el **fin de obra es el día 46** (Rev0: 43). El camino crítico empieza en **T06**, por la restricción de grúa, y sigue por estructura principal → cubierta (ver [Holgura y camino crítico](holgura-y-camino-critico.md)).

## Revisiones

| Estado del plan | Fuente | Fin de obra | Cambios |
|---|---|---|---|
| Rev0 | [raw](../../raw/planificacion/plan-de-obra-nave-2-rev0.md) | 43 | versión inicial, 16 tareas |
| Rev0 + Acta 1 | [Cambios C1](../seguimiento/cambios-al-plan-de-obra.md) | 43 | T05: 10 → 14 días |
| Rev0 + Actas 1–2 | [Cambios C2, C3](../seguimiento/cambios-al-plan-de-obra.md) | 46 | T06 no antes del día 22 (propuesta T13 pendiente) |
| Rev0 + Actas 1–3 | [Cambios C3, C4](../seguimiento/cambios-al-plan-de-obra.md) | 46 | alta de T17, T10 ← T17; propuesta T13 rechazada |
| **Rev1 (vigente)** | [raw](../../raw/planificacion/plan-de-obra-nave-2-rev1.md) | **46** | consolida C1, C2 y C4. **Sin diferencias** con Rev0 + Actas 1–3 (17/17 tareas, restricción idéntica) |

## Tareas y calendario vigente (Rev1)

Leyenda: ES/EF = inicio y fin más tempranos; LS/LF = inicio y fin más tardíos; días laborables según PL-03. Las celdas en **negrita** en Dur/Pred/Restricción marcan cambios respecto a Rev0.

| Tarea | Descripción | Dur | Pred | Restricción | ES | EF | LS | LF | Holgura |
|---|---|---|---|---|---|---|---|---|---|
| T01 | Replanteo y topografía | 2 | — | | 1 | 2 | 4 | 5 | 3 |
| T02 | Excavación de zapatas | 5 | T01 | | 3 | 7 | 6 | 10 | 3 |
| T03 | Hormigonado de zapatas | 4 | T02 | | 8 | 11 | 11 | 14 | 3 |
| T04 | Curado de zapatas | 7 | T03 | | 12 | 18 | 15 | 21 | 3 |
| T05 | Fabricación en taller y suministro del acero | **14** | T01 | | 3 | 16 | 8 | 21 | 5 |
| T06 | Montaje de pilares | 6 | T04, T05 | **≥ día 22** | 22 | 27 | 22 | 27 | **0** |
| T07 | Montaje de vigas de pórtico | 5 | T06 | | 28 | 32 | 28 | 32 | **0** |
| T08 | Arriostramientos | 3 | T07 | | 33 | 35 | 33 | 35 | **0** |
| T09 | Montaje de vigas de entreplanta | 4 | T07 | | 33 | 36 | 35 | 38 | 2 |
| T17 | **Inspección OCA de soldaduras** | **2** | **T09** | | 37 | 38 | 39 | 40 | 2 |
| T10 | Chapa colaborante de entreplanta | 3 | **T17** | | 39 | 41 | 41 | 43 | 2 |
| T11 | Hormigonado del forjado de entreplanta | 2 | T10 | | 42 | 43 | 44 | 45 | 2 |
| T12 | Correas de cubierta | 4 | T08 | | 36 | 39 | 36 | 39 | **0** |
| T13 | Panel de cubierta | 6 | T12 | | 40 | 45 | 40 | 45 | **0** |
| T14 | Cerramiento de fachada | 8 | T08 | | 36 | 43 | 38 | 45 | 2 |
| T15 | Pintura intumescente | 5 | T08, T09 | | 37 | 41 | 41 | 45 | 4 |
| T16 | Recepción de la estructura | 1 | T11, T13, T14, T15 | | 46 | 46 | 46 | 46 | **0** |

**Fin de obra vigente: día 46.**

> Nota: T05 tiene holgura 5 aunque su margen frente a la cimentación sea de 2 (EF 16 frente a 18). La restricción de T06 (día 22) da 3 días más a las dos ramas.

## Calendario de referencia (Rev0 original)

| Tarea | Dur | Pred | ES | EF | Holgura |
|---|---|---|---|---|---|
| T01 | 2 | — | 1 | 2 | 0 |
| T02 | 5 | T01 | 3 | 7 | 0 |
| T03 | 4 | T02 | 8 | 11 | 0 |
| T04 | 7 | T03 | 12 | 18 | 0 |
| T05 | 10 | T01 | 3 | 12 | 6 |
| T06 | 6 | T04, T05 | 19 | 24 | 0 |
| T07 | 5 | T06 | 25 | 29 | 0 |
| T08 | 3 | T07 | 30 | 32 | 0 |
| T09 | 4 | T07 | 30 | 33 | 4 |
| T10 | 3 | T09 | 34 | 36 | 4 |
| T11 | 2 | T10 | 37 | 38 | 4 |
| T12 | 4 | T08 | 33 | 36 | 0 |
| T13 | 6 | T12 | 37 | 42 | 0 |
| T14 | 8 | T08 | 33 | 40 | 2 |
| T15 | 5 | T08, T09 | 34 | 38 | 4 |
| T16 | 1 | T11, T13, T14, T15 | 43 | 43 | 0 |

Fin Rev0: día 43. Camino crítico Rev0: T01-T02-T03-T04-T06-T07-T08-T12-T13-T16.

## Estructura de la red (vigente)
- **Arranque:** T01, de la que salen en paralelo la cimentación (T02 → T03 → T04) y el acero (T05).
- **Unión 1:** T06 (pilares) necesita T04 y T05, y además **no puede empezar antes del día 22** (grúa).
- **Tronco:** T06 → T07. Después de T07 la red se abre:
  - **Cubierta:** T08 → T12 → T13 (crítica)
  - **Fachada:** T08 → T14 (holgura 2)
  - **Entreplanta:** T09 → T17 (OCA) → T10 → T11 (holgura 2)
  - **Pintura:** T15 depende de T08 y T09 (holgura 4)
- **Cierre:** T16 (recepción) necesita T11, T13, T14 y T15.

## Puntos sensibles (vigente)
- **Grúa / T06:** es la restricción que marca el ritmo. Cada día que la grúa llegue después del 22 retrasa el fin de obra un día.
- **Cimentación y acero:** ya no son críticos (holguras 3 y 5) mientras la grúa siga fijada para el día 22.
- **Fachada (T14) y entreplanta (T09–T11, T17):** dos ramas con solo 2 días de margen. Una incidencia de más de 2 días en la OCA o en el cerramiento retrasa el fin.
- **Cubierta (T12–T13):** crítica. La reducción de T13 se rechazó en el Acta 3.

## See Also
- [Cambios al plan de obra](../seguimiento/cambios-al-plan-de-obra.md)
- [Holgura y camino crítico](holgura-y-camino-critico.md)
- [Reglas de planificación (PL-03)](../contrato/reglas-de-planificacion-pl-03.md)
