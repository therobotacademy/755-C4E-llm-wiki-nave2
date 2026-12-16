---
title: Holgura y camino crítico
topic: planificacion
tags: [planificacion]
sources: [Pliego de condiciones – Montaje de estructura metálica (extracto), s.f.; Plan de obra nave 2 Rev0, s.f.]
raw: [../../raw/contrato/pliego-condiciones-montaje-estructura-metalica.md, ../../raw/planificacion/plan-de-obra-nave-2-rev0.md]
updated: 2026-12-16
---

# Holgura y camino crítico

## Summary
Según [PL-03](../contrato/reglas-de-planificacion-pl-03.md), la **holgura total** de una tarea es su inicio más tardío menos su inicio más temprano, sin retrasar el fin de obra. El **camino crítico** son las tareas con holgura total 0. Este artículo recoge cómo calcular ambas cosas con las convenciones del pliego y cómo queda la nave 2: en Rev0, **fin día 43**, con camino crítico por cimentación, estructura principal y cubierta.

## Método (con las convenciones de PL-03)

**1. Pasada hacia delante (inicio más temprano, ES):**
- ES = máx(1, fin de cada predecesora + 1, X si la tarea tiene restricción "no antes del día X")
- EF = ES + d − 1
- Fin de obra = máx(EF)

**2. Pasada hacia atrás (inicio más tardío, LS):**
- Para tareas sin sucesoras: LF = fin de obra
- Para el resto: LF = mín(LS de cada sucesora) − 1
- LS = LF − d + 1

**3. Holgura y camino crítico:**
- Holgura total = LS − ES
- Tarea crítica ⇔ holgura total = 0

> Nota: la regla "no antes del día X" solo limita el inicio temprano. Si una restricción empuja una tarea, esa tarea puede volverse crítica o desplazar el camino crítico.

## Aplicación al proyecto

### Rev0 (vigente)
Fuente: [Plan de obra – Nave 2](plan-de-obra-nave-2.md).

- **Fin de obra:** día 43.
- **Camino crítico:** T01 → T02 → T03 → T04 → T06 → T07 → T08 → T12 → T13 → T16.
  Es decir: replanteo → cimentación (excavación, hormigonado, curado) → pilares → vigas de pórtico →
  arriostramientos → correas → panel de cubierta → recepción.
- **Tareas con holgura:**

| Tarea | Holgura | Lectura |
|---|---|---|
| T14 Cerramiento de fachada | 2 | la que menos margen tiene de las no críticas |
| T09, T10, T11 Entreplanta | 4 | rama completa con el mismo margen |
| T15 Pintura intumescente | 4 | depende de T09, comparte su margen |
| T05 Acero | 6 | margen frente a la cimentación antes de T06 |

### Rev1
*Pendiente de ingerir.* Sustituirá a Rev0; aquí se anotarán las diferencias con su fuente.

## See Also
- [Plan de obra – Nave 2](plan-de-obra-nave-2.md)
- [Reglas de planificación (PL-03)](../contrato/reglas-de-planificacion-pl-03.md)
- [Pliego de condiciones](../contrato/pliego-de-condiciones.md)
