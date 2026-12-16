---
title: Reglas de planificación (PL-03)
topic: contrato
tags: [contrato]
sources: [Pliego de condiciones – Montaje de estructura metálica (extracto), s.f.]
raw: [../../raw/contrato/pliego-condiciones-montaje-estructura-metalica.md]
updated: 2026-12-16
---

# Reglas de planificación (PL-03)

## Summary
Procedimiento interno PL-03, recogido en el [Pliego de condiciones](pliego-de-condiciones.md), que fija cómo se calculan los plazos de la nave 2. Todo se mide en **días laborables numerados desde el día 1**, con precedencias **fin-inicio sin desfase**, y define fin de obra, holgura total y camino crítico. Es la regla de referencia para comprobar cualquier plan de obra o acta posterior.

## Reglas

| # | Regla | Formulación operativa |
|---|---|---|
| 1 | Unidad de tiempo | Días de obra **laborables**, numerados desde el **día 1** (inicio de obra). **Sin fechas de calendario.** |
| 2 | Precedencias | Siempre **fin-inicio sin desfase**: la tarea empieza el día siguiente al fin de la **última** de sus predecesoras. |
| 3 | Fin de una tarea | Empieza en *s* y dura *d* → termina en **s + d − 1**. |
| 4 | Restricción | "No antes del día X" → inicio ≥ X. |
| 5 | Fin de obra | Día en que termina la última tarea. |
| 6 | Holgura total | Inicio más tardío − inicio más temprano, sin retrasar el fin de obra. |
| 7 | Camino crítico | Tareas con holgura total **0**. |
| 8 | Recursos | Sin limitación de recursos, salvo indicación expresa. |

## Cálculo derivado

De las reglas 2–4 sale el inicio más temprano de cada tarea:

```
inicio(T) = max( 1,
                 max{ fin(P) + 1  para cada predecesora P },
                 X  si T tiene restricción "no antes del día X" )
fin(T)    = inicio(T) + duración(T) − 1
```

**Ejemplo del pliego:** una tarea empieza el día 1 y dura 3 días → termina el día 3. Su sucesora empieza el día 4.

Ver el método completo de holguras en [Holgura y camino crítico](../planificacion/holgura-y-camino-critico.md).

## Puntos de atención al revisar planes
- **Error típico de una unidad**: calcular el fin como *s + d* en lugar de *s + d − 1*, o hacer que la sucesora empiece el mismo día que acaba la predecesora.
- Si una tarea tiene varias predecesoras, cuenta la que termina **más tarde**.
- Una restricción "no antes de" puede retrasar una tarea aunque sus predecesoras hayan terminado.
- Solo se pueden considerar límites de recursos si un documento los indica expresamente.

## See Also
- [Pliego de condiciones](pliego-de-condiciones.md)
- [Holgura y camino crítico](../planificacion/holgura-y-camino-critico.md)
