---
title: Plan de obra – Nave 2
topic: planificacion
tags: [planificacion]
sources: [Plan de obra nave 2 Rev0, s.f.; Plan de obra nave 2 Rev1, s.f.; Actas 1–6 nave 2, s.f.]
raw: [../../raw/planificacion/plan-de-obra-nave-2-rev0.md, ../../raw/planificacion/plan-de-obra-nave-2-rev1.md, ../../raw/seguimiento/acta-1-reunion-semanal-nave-2.md, ../../raw/seguimiento/acta-2-reunion-semanal-nave-2.md, ../../raw/seguimiento/acta-3-reunion-semanal-nave-2.md, ../../raw/seguimiento/acta-4-reunion-semanal-nave-2.md, ../../raw/seguimiento/acta-5-reunion-semanal-nave-2.md, ../../raw/seguimiento/acta-6-reunion-semanal-nave-2.md]
updated: 2026-12-16
---

# Plan de obra – Nave 2

## Summary
Plan del montaje de la estructura metálica de la nave 2: **17 tareas (T01–T17)**, desde el replanteo hasta la recepción. Plan vigente: **Rev1 + Actas 4–6**. No hay Rev2 publicada, así que el plan vigente lo calcula el wiki. Con [PL-03](../contrato/reglas-de-planificacion-pl-03.md), el **fin de obra es el día 44** (Rev0: 43; Rev1: 46). El camino crítico vuelve a empezar en el replanteo, recorre **las dos ramas de arranque** (cimentación y acero, ambas críticas) y termina por cubierta → **fachada** → recepción (ver [Holgura y camino crítico](holgura-y-camino-critico.md)).

## Revisiones y evolución del fin de obra

| Estado del plan | Fuente | Fin de obra | Cambios |
|---|---|---|---|
| Rev0 | [raw](../../raw/planificacion/plan-de-obra-nave-2-rev0.md) | 43 | versión inicial, 16 tareas |
| + Acta 1 | [C1](../seguimiento/cambios-al-plan-de-obra.md) | 43 | T05: 10 → 14 días |
| + Acta 2 | [C2, C3](../seguimiento/cambios-al-plan-de-obra.md) | 46 | T06 no antes del día 22 (propuesta T13 pendiente) |
| + Acta 3 | [C3, C4](../seguimiento/cambios-al-plan-de-obra.md) | 46 | alta de T17, T10 ← T17; propuesta T13 rechazada |
| Rev1 | [raw](../../raw/planificacion/plan-de-obra-nave-2-rev1.md) | 46 | consolida C1, C2 y C4; sin diferencias con Rev0 + Actas 1–3 |
| + Acta 4 | [C5](../seguimiento/cambios-al-plan-de-obra.md) | 44 | T08 ← solo T06 |
| + Acta 5 | [C6, C7](../seguimiento/cambios-al-plan-de-obra.md) | 39 | **anula** C2 (T06 sin restricción); T04: 7 → 5 días |
| **+ Acta 6 (vigente)** | [C8](../seguimiento/cambios-al-plan-de-obra.md) | **44** | T14 ← T08, T13 |

> ⚠ **Rev1 ya no es el plan vigente.** Mantiene la [restricción de grúa](../seguimiento/restriccion-de-grua.md) (anulada en el Acta 5) y no
> recoge C5, C7 ni C8. Quien consulte Rev1 verá un fin de obra el día 46 que ya no es válido.

## Tareas y calendario vigente (Rev1 + Actas 4–6)

Leyenda: ES/EF = inicio y fin más tempranos; LS/LF = inicio y fin más tardíos; días laborables según PL-03. En **negrita** los valores de Dur/Pred que difieren de Rev0.

| Tarea | Descripción | Dur | Pred | ES | EF | LS | LF | Holgura |
|---|---|---|---|---|---|---|---|---|
| T01 | Replanteo y topografía | 2 | — | 1 | 2 | 1 | 2 | **0** |
| T02 | Excavación de zapatas | 5 | T01 | 3 | 7 | 3 | 7 | **0** |
| T03 | Hormigonado de zapatas | 4 | T02 | 8 | 11 | 8 | 11 | **0** |
| T04 | Curado de zapatas | **5** | T03 | 12 | 16 | 12 | 16 | **0** |
| T05 | Fabricación en taller y suministro del acero | **14** | T01 | 3 | 16 | 3 | 16 | **0** |
| T06 | Montaje de pilares | 6 | T04, T05 | 17 | 22 | 17 | 22 | **0** |
| T07 | Montaje de vigas de pórtico | 5 | T06 | 23 | 27 | 28 | 32 | 5 |
| T08 | Arriostramientos | 3 | **T06** | 23 | 25 | 23 | 25 | **0** |
| T09 | Montaje de vigas de entreplanta | 4 | T07 | 28 | 31 | 33 | 36 | 5 |
| T17 | **[Inspección OCA de soldaduras](inspeccion-oca-de-soldaduras.md)** | **2** | **T09** | 32 | 33 | 37 | 38 | 5 |
| T10 | Chapa colaborante de entreplanta | 3 | **T17** | 34 | 36 | 39 | 41 | 5 |
| T11 | Hormigonado del forjado de entreplanta | 2 | T10 | 37 | 38 | 42 | 43 | 5 |
| T12 | Correas de cubierta | 4 | T08 | 26 | 29 | 26 | 29 | **0** |
| T13 | Panel de cubierta | 6 | T12 | 30 | 35 | 30 | 35 | **0** |
| T14 | Cerramiento de fachada | 8 | **T08, T13** | 36 | 43 | 36 | 43 | **0** |
| T15 | Pintura intumescente | 5 | T08, T09 | 32 | 36 | 39 | 43 | 7 |
| T16 | Recepción de la estructura | 1 | T11, T13, T14, T15 | 44 | 44 | 44 | 44 | **0** |

Sin restricciones "no antes de" vigentes. **Fin de obra vigente: día 44.**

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

Fin Rev0: día 43. El camino crítico y las holguras de cada estado intermedio, Rev1 incluida (fin 46), están en [Holgura y camino crítico](holgura-y-camino-critico.md).

## Estructura de la red (vigente)
- **Arranque:** T01, de la que salen en paralelo la cimentación (T02 → T03 → T04, 14 días) y el acero (T05, 14 días). **Las dos terminan el día 16**, así que ambas son críticas.
- **Unión 1:** T06 (pilares) necesita T04 y T05. Ya no tiene restricción de grúa.
- **Después de T06 la red se abre en dos:**
  - **T08 → T12 → T13 → T14** (crítica): arriostramientos, correas, panel de cubierta y fachada. Desde el Acta 6 la fachada va **en serie** detrás de la cubierta.
  - **T07 → T09 → T17 → T10 → T11** (holgura 5): pórticos y entreplanta.
- **Pintura:** T15 depende de T08 y T09 (holgura 7).
- **Cierre:** T16 (recepción) necesita T11, T13, T14 y T15.

## Puntos sensibles (vigente)
- **Doble crítico al arranque:** cimentación y acero terminan el mismo día. Un día de retraso en **cualquiera** de los dos (taller, curado, excavación…) retrasa el fin de obra. Ya no queda el margen que tenía el acero en Rev0.
- **Cubierta → fachada en serie:** T12 + T13 + T14 suman 18 días seguidos en el camino crítico. Es el tramo más largo y no tiene margen.
- **Entreplanta (con OCA):** holgura 5, deja de ser el punto débil que era tras el Acta 4.
- **Pintura (T15):** holgura 7, la más holgada.

## See Also
- [Cambios al plan de obra](../seguimiento/cambios-al-plan-de-obra.md)
- [Actas de obra](../seguimiento/actas-de-obra.md)
- [Holgura y camino crítico](holgura-y-camino-critico.md)
- [Restricción de grúa](../seguimiento/restriccion-de-grua.md)
- [Inspección OCA de soldaduras](inspeccion-oca-de-soldaduras.md)
- [Reglas de planificación (PL-03)](../contrato/reglas-de-planificacion-pl-03.md)
