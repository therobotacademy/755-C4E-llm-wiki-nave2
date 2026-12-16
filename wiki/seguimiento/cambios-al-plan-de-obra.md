---
title: Cambios al plan de obra
topic: seguimiento
tags: [seguimiento]
sources: [Acta 1 nave 2, s.f.; Acta 2 nave 2, s.f.; Acta 3 nave 2, s.f.; Plan de obra nave 2 Rev1, s.f.]
raw: [../../raw/seguimiento/acta-1-reunion-semanal-nave-2.md, ../../raw/seguimiento/acta-2-reunion-semanal-nave-2.md, ../../raw/seguimiento/acta-3-reunion-semanal-nave-2.md, ../../raw/planificacion/plan-de-obra-nave-2-rev1.md]
updated: 2026-12-16
---

# Cambios al plan de obra

## Summary
Registro de todas las modificaciones del [Plan de obra – Nave 2](../planificacion/plan-de-obra-nave-2.md) acordadas en las [actas de obra](actas-de-obra.md), con su efecto calculado según [PL-03](../contrato/reglas-de-planificacion-pl-03.md). Tras las Actas 1–3, el **fin de obra pasa del día 43 al 46**. Todo el retraso viene de la restricción de grúa sobre T06 (Acta 2). El **Plan Rev1** consolida C1, C2 y C4 sin diferencias.

## Registro

| # | Acta (punto) | Tipo | Cambio | Estado | Fin de obra | Efecto |
|---|---|---|---|---|---|---|
| C1 | Acta 1 (p. 9) | duración | **T05** Fabricación y suministro del acero: 10 → **14 días** ("por retraso del taller") | aprobado | 43 → 43 | Consume 4 de los 6 días de margen de T05 (queda en 2). No afecta al fin. |
| C2 | Acta 2 (p. 3) | restricción | **T06** Montaje de pilares: **no antes del día 22** (grúa no disponible hasta entonces) | aprobado | 43 → **46** | T06 pasa de empezar el 19 al 22: +3 días. La cimentación (T01–T04) **sale del camino crítico** (holgura 3). |
| C3 | Acta 2 (p. 3) → Acta 3 (p. 3) | duración | **T13** Panel de cubierta: 6 → 4 días con segunda cuadrilla | propuesto en Acta 2 → **rechazado** en Acta 3 | — | No se aplica; T13 sigue con 6 días. |
| C4 | Acta 3 (p. 3) | nueva tarea | Alta de **T17** "Inspección OCA de soldaduras", 2 días, predecesora T09. **T10** pasa a depender de T17 | aprobado | 46 → 46 | La rama de entreplanta pierde 2 días de margen (de 4 a 2). No afecta al fin. |

## Consolidación en Rev1
El [Plan de obra Rev1](../planificacion/plan-de-obra-nave-2.md) dice que "recoge los acuerdos de las actas nº 1 a 3 y sustituye a la Rev. 0". Comprobación tarea a tarea: **coincide exactamente** con Rev0 + C1 + C2 + C4 (17 tareas, mismas duraciones y predecesoras, "T06 no antes del día 22"). Fin calculado con Rev1: **día 46**. Los cambios siguientes (Actas 4–6) se aplican sobre Rev1.

## Lecturas
- **El retraso del acero (C1) no fue el problema**: tenía margen de sobra. El retraso real lo produce la **grúa (C2)**, una restricción externa que no figuraba en Rev0.
- Desde el Acta 2, el camino crítico **empieza en T06, por la restricción**, no en el replanteo. Adelantar la cimentación o el acero ya no acorta la obra.
- **Si se hubiera aprobado C3**, la cubierta (T12 → T13) habría acabado 2 días antes. El fin bajaría solo al día 44, no al 43, porque la fachada T14 y la entreplanta T11 terminan el día 43 y la recepción T16 sería el 44. *Cálculo hipotético; la propuesta se rechazó.*
- **Con C4**, la entreplanta queda con 2 días de holgura, igual que la fachada. Hay dos ramas a 2 días de volverse críticas.

## Contradicciones / ambigüedades
- Las actas **no llevan fecha ni día de obra**. No se sabe en qué día de obra se acordó cada cambio ni si alguna tarea afectada ya había empezado. Los cálculos suponen que cada cambio se aplica al plan completo.
- C4 dice que "T10 pasa a depender de T17". Interpretado como **sustitución** (T10 ← T17). **Confirmado por Rev1**, donde T10 tiene T17 como única predecesora.

## See Also
- [Actas de obra](actas-de-obra.md)
- [Plan de obra – Nave 2](../planificacion/plan-de-obra-nave-2.md)
- [Holgura y camino crítico](../planificacion/holgura-y-camino-critico.md)
