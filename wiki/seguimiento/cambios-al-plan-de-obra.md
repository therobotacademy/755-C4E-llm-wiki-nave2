---
title: Cambios al plan de obra
topic: seguimiento
tags: [seguimiento]
sources: [Actas 1–6 nave 2, s.f.; Plan de obra nave 2 Rev1, s.f.]
raw: [../../raw/seguimiento/acta-1-reunion-semanal-nave-2.md, ../../raw/seguimiento/acta-2-reunion-semanal-nave-2.md, ../../raw/seguimiento/acta-3-reunion-semanal-nave-2.md, ../../raw/planificacion/plan-de-obra-nave-2-rev1.md, ../../raw/seguimiento/acta-4-reunion-semanal-nave-2.md, ../../raw/seguimiento/acta-5-reunion-semanal-nave-2.md, ../../raw/seguimiento/acta-6-reunion-semanal-nave-2.md]
updated: 2026-12-16
---

# Cambios al plan de obra

## Summary
Registro de todas las modificaciones del [Plan de obra – Nave 2](../planificacion/plan-de-obra-nave-2.md) acordadas en las [actas de obra](actas-de-obra.md), con su efecto calculado según [PL-03](../contrato/reglas-de-planificacion-pl-03.md). Evolución del fin de obra: **43 (Rev0) → 46 (Actas 1–3, Rev1) → 44 (Actas 4–6, vigente)**. El Acta 5 **anula** la restricción de grúa (C2) que había causado el retraso. El Acta 6 añade la precedencia fachada-tras-cubierta (C8), que se come casi todo lo ganado.

## Registro

| # | Acta (punto) | Tipo | Cambio | Estado | Fin de obra | Efecto |
|---|---|---|---|---|---|---|
| C1 | Acta 1 (p. 9) | duración | **T05** Fabricación y suministro del acero: 10 → **14 días** ("por retraso del taller") | aprobado | 43 → 43 | Consume 4 de los 6 días de margen de T05 (queda en 2). No afecta al fin. |
| C2 | Acta 2 (p. 3) | restricción | **T06** Montaje de pilares: **no antes del día 22** ([grúa](restriccion-de-grua.md) no disponible hasta entonces) | aprobado → **anulado en Acta 5 (C6)** | 43 → **46** | T06 pasa de empezar el 19 al 22: +3 días. La cimentación (T01–T04) **sale del camino crítico** (holgura 3). |
| C3 | Acta 2 (p. 3) → Acta 3 (p. 3) | duración | **T13** Panel de cubierta: 6 → 4 días con segunda cuadrilla | propuesto en Acta 2 → **rechazado** en Acta 3 | — | No se aplica; T13 sigue con 6 días. |
| C4 | Acta 3 (p. 3) | nueva tarea | Alta de **T17** "[Inspección OCA de soldaduras](../planificacion/inspeccion-oca-de-soldaduras.md)", 2 días, predecesora T09. **T10** pasa a depender de T17 | aprobado | 46 → 46 | La rama de entreplanta pierde 2 días de margen (de 4 a 2). No afecta al fin. |
| — | — | revisión | **Plan Rev1** consolida C1, C2 y C4 | — | 46 | Sin diferencias (ver abajo) |
| C5 | Acta 4 (p. 9) | precedencia | **T08** Arriostramientos deja de esperar a T07: pasa a depender **solo de T06** | aprobado | 46 → **44** | La cubierta se adelanta 5 días. El crítico pasa a la **entreplanta** (T07-T09-T17-T10-T11). |
| C6 | Acta 5 (p. 4) | anulación | **Se anula C2**: la grúa llega a tiempo, T06 **sin restricción** de inicio | aprobado | 44 → 41 | Recupera los 3 días de C2. La cimentación vuelve al crítico. |
| C7 | Acta 5 (p. 4) | duración | **T04** Curado de zapatas: 7 → **5 días** (cemento de endurecimiento rápido) | aprobado | 41 → **39** | La cimentación (14 días) iguala al acero (14 días): **ambas ramas críticas**. |
| C8 | Acta 6 (p. 4) | precedencia | **T14** Cerramiento de fachada: no empieza hasta que termine **T13**, además de T08 | aprobado | 39 → **44** | Fachada en serie tras la cubierta: +5 días. Crítico: cubierta → fachada. |

## Consolidación en Rev1
El [Plan de obra Rev1](../planificacion/plan-de-obra-nave-2.md) dice que "recoge los acuerdos de las actas nº 1 a 3 y sustituye a la Rev. 0". Comprobación tarea a tarea: **coincide exactamente** con Rev0 + C1 + C2 + C4 (17 tareas, mismas duraciones y predecesoras, "T06 no antes del día 22"). Fin calculado con Rev1: **día 46**. Los cambios siguientes (Actas 4–6) se aplican sobre Rev1. **No existe Rev2**, así que Rev1 queda **desactualizada**: conserva la restricción de grúa anulada en C6 y no recoge C5, C7 ni C8.

## Lecturas

### Estado vigente (tras el Acta 6)
- **Balance final frente a Rev0: +1 día** (44 frente a 43). El crítico pasa por cubierta → fachada, sin ningún margen en el arranque.
- **El acero ya no tiene margen.** Con el curado a 5 días, el acero (14 días, por C1) iguala a la cimentación y queda con holgura 0. C1 no retrasa el fin (con T05 = 10 días, el fin seguiría en 44), pero **cualquier retraso adicional del taller** sí lo retrasaría.
- **C6 + C7 bajarían la obra al día 39**, 4 días por debajo de Rev0. Pero **C8 la devuelve al 44**: la fachada (8 días) pasa a ir en serie tras el panel de cubierta.

### Histórico (válido solo en su momento)
- *Tras las Actas 1–3 (Rev1):* el retraso del acero (C1) no fue el problema, porque tenía margen de sobra. El retraso lo produjo la **grúa (C2)**, una restricción externa que no figuraba en Rev0. *Superado:* C6 anula C2.
- *Tras el Acta 2:* el camino crítico **empezaba en T06, por la restricción**, y adelantar la cimentación o el acero no acortaba la obra. *Superado:* desde C6 y C7 ambas ramas vuelven a ser críticas.
- **Si se hubiera aprobado C3**, la cubierta (T12 → T13) habría acabado 2 días antes. El fin bajaría solo al día 44, no al 43, porque la fachada T14 y la entreplanta T11 terminan el día 43 y la recepción T16 sería el 44. *Cálculo hipotético; la propuesta se rechazó.*
- *Tras el Acta 3:* con C4, la entreplanta quedaba con 2 días de holgura, igual que la fachada. *Superado:* hoy la entreplanta tiene 5 y la fachada es crítica.
- *Tras el Acta 4:* C5 hizo crítica la entreplanta. Al liberar la cubierta, la rama T07-T09-T17-T10-T11 marcaba el ritmo y la OCA (C4) entró en el camino crítico. *Superado:* tras C8 la entreplanta vuelve a tener holgura 5.

## Contradicciones / ambigüedades
- Las actas **no llevan fecha ni día de obra**. No se sabe en qué día de obra se acordó cada cambio ni si alguna tarea afectada ya había empezado. Los cálculos suponen que cada cambio se aplica al plan completo.
- **C6 anula explícitamente C2** ("se anula la restricción de la grúa aprobada en el acta nº 2"). La anulación contradice a Rev1, que mantiene la restricción. Prevalece el acta, que es posterior.
- C5 y C8 se interpretan como **cambios de predecesoras** de T08 (sustitución: "pasan a depender solo de T06") y de T14 (suma: "además de T08"), según su redacción literal.
- C4 dice que "T10 pasa a depender de T17". Interpretado como **sustitución** (T10 ← T17). **Confirmado por Rev1**, donde T10 tiene T17 como única predecesora.

## See Also
- [Actas de obra](actas-de-obra.md)
- [Plan de obra – Nave 2](../planificacion/plan-de-obra-nave-2.md)
- [Holgura y camino crítico](../planificacion/holgura-y-camino-critico.md)
- [Restricción de grúa](restriccion-de-grua.md)
- [Inspección OCA de soldaduras](../planificacion/inspeccion-oca-de-soldaduras.md)
