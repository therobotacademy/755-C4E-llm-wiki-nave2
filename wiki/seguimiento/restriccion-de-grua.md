---
title: Restricción de grúa
topic: seguimiento
tags: [seguimiento]
sources: [Acta 2 nave 2, s.f.; Plan de obra nave 2 Rev1, s.f.; Acta 5 nave 2, s.f.]
raw: [../../raw/seguimiento/acta-2-reunion-semanal-nave-2.md, ../../raw/planificacion/plan-de-obra-nave-2-rev1.md, ../../raw/seguimiento/acta-5-reunion-semanal-nave-2.md]
updated: 2026-12-16
---

# Restricción de grúa

## Summary
Restricción "**T06 (montaje de pilares) no antes del día 22**", porque la grúa no estaba disponible hasta ese día. Se aprobó en el **Acta 2** (cambio C2), Rev1 la incorporó y el **Acta 5 la anuló** (C6). Mientras estuvo en vigor fue la causa de todo el retraso del plan, de 43 a 46 días. **Vigente (tras el Acta 6): no existe ninguna restricción sobre T06.** Rev1 la sigue mostrando, así que en ese punto Rev1 está desactualizada.

## Ciclo de vida

| Momento | Fuente | Texto literal | Estado |
|---|---|---|---|
| Acta 2, punto 3 | [raw](../../raw/seguimiento/acta-2-reunion-semanal-nave-2.md) | "Se aprueba: la grúa no estará disponible hasta el día 22, por lo que T06 (montaje de pilares) no puede empezar antes del día 22." | **aprobada** (C2) |
| Plan Rev1 | [raw](../../raw/planificacion/plan-de-obra-nave-2-rev1.md) | "Restricción: T06 no puede empezar antes del día 22." | incorporada al plan |
| Acta 5, punto 4 | [raw](../../raw/seguimiento/acta-5-reunion-semanal-nave-2.md) | "Se anula la restricción de la grúa aprobada en el acta nº 2: la grúa llega a tiempo y T06 no tiene restricción de inicio." | **anulada** (C6) |

Es la única anulación explícita del corpus. Ver [Cambios al plan de obra](cambios-al-plan-de-obra.md).

## Cómo funciona
Es una restricción "no antes del día X" de [PL-03](../contrato/reglas-de-planificacion-pl-03.md): inicio(T06) = máx(fin de T04 + 1, fin de T05 + 1, **22**). Solo retrasa el plan si el día 22 es posterior al día en que T06 podría empezar por sus predecesoras.

## Efecto en cada momento

| Estado del plan | Inicio de T06 sin la restricción | Con la restricción | Efecto en el fin de obra |
|---|---|---|---|
| *Tras el Acta 2* (Rev0 + Actas 1–2) | día 19 | día 22 | **+3**: 43 → 46 |
| *Rev1 (Actas 1–3)* | día 19 | día 22 | +3: fin 46 |
| *Tras el Acta 4* | día 19 | día 22 | +3: fin 44 (sería 41 sin ella) |
| *Tras el Acta 5* | — | anulada | 44 → 41; el Acta 5 resta otros 2 días con el curado a 5 → 39 |

Consecuencias mientras estuvo en vigor (*Tras el Acta 2 hasta el Acta 4*):
- El camino crítico **empezaba en T06**. La cimentación tenía holgura 3 y el acero holgura 5, así que adelantarlos no acortaba la obra.
- Absorbió el retraso del taller del Acta 1 (T05 a 14 días), que por eso no tuvo efecto.

## Sensibilidad (vigente, tras el Acta 6)
Sin la restricción, T06 empieza el **día 17**, y T06 es crítica. Si la grúa volviera a fallar:

| Grúa disponible el día | Fin de obra |
|---|---|
| 17 o antes | 44 (sin efecto) |
| 18 | 45 |
| 22 (la restricción original) | 49 |
| 25 | 52 |

**Cada día de retraso de la grúa después del día 17 retrasa el fin de obra un día.** Hoy no hay margen: la misma restricción que antes costaba 3 días costaría ahora 5, porque las Actas 5 y 6 adelantaron T06 del día 19 al 17. *Escenarios calculados con PL-03, no acordados en ningún acta.*

## See Also
- [Cambios al plan de obra](cambios-al-plan-de-obra.md)
- [Actas de obra](actas-de-obra.md)
- [Plan de obra – Nave 2](../planificacion/plan-de-obra-nave-2.md)
- [Holgura y camino crítico](../planificacion/holgura-y-camino-critico.md)
- [Reglas de planificación (PL-03)](../contrato/reglas-de-planificacion-pl-03.md)
