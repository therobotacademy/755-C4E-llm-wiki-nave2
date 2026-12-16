---
title: Inspección OCA de soldaduras
topic: planificacion
tags: [planificacion]
sources: [Acta 3 nave 2, s.f.; Plan de obra nave 2 Rev1, s.f.]
raw: [../../raw/seguimiento/acta-3-reunion-semanal-nave-2.md, ../../raw/planificacion/plan-de-obra-nave-2-rev1.md]
updated: 2026-12-16
---

# Inspección OCA de soldaduras

## Summary
Tarea **T17**, de **2 días**, añadida en el **Acta 3** (cambio C4) entre el montaje de vigas de entreplanta (T09) y la chapa colaborante (T10). Rev1 la recoge. Su criticidad cambió con cada acta: holgura 2, luego crítica (Actas 4–5) y **vigente (tras el Acta 6) holgura 5**. Hoy puede alargarse hasta 7 días sin retrasar la obra.

## Definición

| Campo | Valor | Fuente |
|---|---|---|
| Id | T17 | Acta 3, punto 3 · Rev1 |
| Descripción | Inspección OCA de soldaduras | Acta 3 · Rev1 |
| Duración | 2 días | Acta 3 · Rev1 |
| Predecesoras | T09 Montaje de vigas de entreplanta | Acta 3 ("después de T09") · Rev1 |
| Sucesoras | T10 Chapa colaborante de entreplanta, que pasa a depender **solo** de T17 | Acta 3 ("T10 pasa a depender de T17") · Rev1 confirma la sustitución |

Texto literal del Acta 3: *"Se aprueba añadir la tarea T17 "Inspección OCA de soldaduras", de 2 días, después de T09; T10 pasa a depender de T17."*

> "OCA" se suele leer como *Organismo de Control Autorizado* (inspección por una entidad externa
> acreditada). El corpus no lo define; es conocimiento general, no dato de la fuente.

**Posición en la red:** T07 → T09 → **T17** → T10 → T11 → T16. La pintura intumescente (T15) depende de T09 y **no** de T17, así que según el plan la pintura no espera a la inspección.

## Criticidad en cada momento

| Estado del plan | ES–EF de T17 | Holgura de T17 | Fin de obra | Fin sin T17 | Coste de la OCA |
|---|---|---|---|---|---|
| *Tras el Acta 3* (= Rev1) | 37–38 | 2 | 46 | 46 | 0 días (absorbida) |
| *Tras el Acta 4* | 37–38 | **0 (crítica)** | 44 | 42 | **2 días** |
| *Tras el Acta 5* | 32–33 | **0 (crítica)** | 39 | 37 | **2 días** |
| **Vigente (tras el Acta 6)** | 32–33 | **5** | 44 | 44 | 0 días (absorbida) |

- Cuando se añadió (Acta 3), su único efecto fue reducir el margen de la entreplanta de 4 a 2 días.
- Con el Acta 4 la entreplanta pasó a ser la rama crítica y la OCA **costó 2 días de obra** mientras duró esa situación.
- El Acta 6 puso la fachada en serie tras la cubierta, y la OCA volvió a quedar fuera del camino crítico.

## Sensibilidad (vigente, tras el Acta 6)

| Duración de T17 | Fin de obra |
|---|---|
| 2 días (plan) | 44 |
| 4 días (p. ej., repetir la inspección una vez) | 44 |
| 7 días | 44 |
| 8 días | 45 |
| 9 días | 46 |

**La OCA puede alargarse hasta 7 días (5 de holgura) sin retrasar la obra. A partir del 8.º día, cada día extra retrasa el fin un día.** *Escenarios calculados con PL-03, no acordados en ningún acta.*

## See Also
- [Plan de obra – Nave 2](plan-de-obra-nave-2.md)
- [Holgura y camino crítico](holgura-y-camino-critico.md)
- [Cambios al plan de obra](../seguimiento/cambios-al-plan-de-obra.md)
- [Restricción de grúa](../seguimiento/restriccion-de-grua.md)
