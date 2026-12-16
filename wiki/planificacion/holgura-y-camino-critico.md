---
title: Holgura y camino crítico
topic: planificacion
tags: [planificacion]
sources: [Pliego de condiciones – Montaje de estructura metálica (extracto), s.f.; Plan de obra nave 2 Rev0, s.f.; Plan de obra nave 2 Rev1, s.f.; Actas 1–6 nave 2, s.f.]
raw: [../../raw/contrato/pliego-condiciones-montaje-estructura-metalica.md, ../../raw/planificacion/plan-de-obra-nave-2-rev0.md, ../../raw/seguimiento/acta-1-reunion-semanal-nave-2.md, ../../raw/seguimiento/acta-2-reunion-semanal-nave-2.md, ../../raw/seguimiento/acta-3-reunion-semanal-nave-2.md, ../../raw/planificacion/plan-de-obra-nave-2-rev1.md, ../../raw/seguimiento/acta-4-reunion-semanal-nave-2.md, ../../raw/seguimiento/acta-5-reunion-semanal-nave-2.md, ../../raw/seguimiento/acta-6-reunion-semanal-nave-2.md]
updated: 2026-12-16
---

# Holgura y camino crítico

## Summary
Según [PL-03](../contrato/reglas-de-planificacion-pl-03.md), la **holgura total** de una tarea es su inicio más tardío menos su inicio más temprano, sin retrasar el fin de obra. El **camino crítico** son las tareas con holgura total 0. Este artículo recoge cómo calcular ambas cosas con las convenciones del pliego y cómo queda la nave 2. En Rev0 el fin era el día 43 y la cimentación era crítica. Con las Actas 1–3 (Rev1) el fin era el día 46, con el camino crítico empezando en T06 por la restricción de grúa. Con las Actas 4–6 el **fin vigente es el día 44**: el crítico vuelve a arrancar en T01, con **dos ramas críticas en paralelo** (cimentación y acero), y termina por cubierta → fachada.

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

### Rev0 (original)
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

### Rev0 + Actas 1–3 = Rev1
Fuente: [Cambios al plan de obra](../seguimiento/cambios-al-plan-de-obra.md).

- **Fin de obra:** día 46 (+3 respecto a Rev0).
- **Camino crítico:** T06 → T07 → T08 → T12 → T13 → T16. La restricción "T06 no antes del día 22"
  deja la cimentación fuera del camino crítico: **la restricción es ahora el origen del camino crítico**.
- **Holguras:**

| Tarea | Holgura | Cambio vs Rev0 |
|---|---|---|
| T01–T04 Cimentación | 3 | 0 → 3 (deja de ser crítica) |
| T05 Acero | 5 | 6 → 5 (C1 resta 4; C2 suma 3) |
| T09, T17, T10, T11 Entreplanta + OCA | 2 | 4 → 2 (por T17) |
| T14 Fachada | 2 | sin cambio |
| T15 Pintura | 4 | sin cambio |

> Lección de método: con una restricción "no antes de", el camino crítico puede empezar a mitad
> de la red. Las tareas anteriores a la restricción ganan holgura aunque su duración no cambie.

### Rev1
Confirma los valores anteriores: **fin día 46**, camino crítico T06-T07-T08-T12-T13-T16, sin diferencias con Rev0 + Actas 1–3.

### Rev1 + Acta 4 (estado intermedio)
- **Fin:** día 44. T08 deja de esperar a T07 y la cubierta se adelanta 5 días.
- **Camino crítico:** T06 → T07 → T09 → T17 → T10 → T11 → T16. **La entreplanta pasa a ser crítica**;
  la cubierta queda con holgura 3.

### Rev1 + Actas 4–5 (estado intermedio)
- **Fin:** día 39. Sin la [restricción de grúa](../seguimiento/restriccion-de-grua.md): −3 (fin 41). Con el curado a 5 días: −2 más.
- **Camino crítico:** T01 → {T02 → T03 → T04 ‖ T05} → T06 → T07 → T09 → T17 → T10 → T11 → T16.
  La cimentación y el acero terminan los dos el día 16.

### Rev1 + Actas 4–6 (vigente)
Fuente: [Plan de obra – Nave 2](plan-de-obra-nave-2.md) · [Cambios C5–C8](../seguimiento/cambios-al-plan-de-obra.md).

- **Fin de obra:** día 44.
- **Camino crítico:** T01 → {T02 → T03 → T04 ‖ T05} → T06 → T08 → T12 → T13 → T14 → T16.
  Replanteo → cimentación y acero en paralelo → pilares → arriostramientos → correas → panel de
  cubierta → **fachada** → recepción.
- **Holguras:**

| Tarea | Holgura | Cambio vs Rev1 |
|---|---|---|
| T01–T04 Cimentación | 0 | 3 → 0 (vuelve a ser crítica) |
| T05 Acero | 0 | 5 → 0 (crítica por primera vez) |
| T07 Pórticos | 5 | 0 → 5 (sale del crítico) |
| T09, T17, T10, T11 Entreplanta + OCA | 5 | 2 → 5 |
| T14 Fachada | 0 | 2 → 0 (en serie tras T13) |
| T15 Pintura | 7 | 4 → 7 |

> Lección de método: el camino crítico puede **ramificarse**. Cuando dos predecesoras de una unión
> terminan el mismo día (T04 y T05 → T06), las dos son críticas y cualquiera de ellas retrasa la obra.
> Y añadir una precedencia (C8) puede alargar la obra más de lo que ganaron dos mejoras (C6 + C7).

## See Also
- [Plan de obra – Nave 2](plan-de-obra-nave-2.md)
- [Restricción de grúa](../seguimiento/restriccion-de-grua.md)
- [Inspección OCA de soldaduras](inspeccion-oca-de-soldaduras.md)
- [Reglas de planificación (PL-03)](../contrato/reglas-de-planificacion-pl-03.md)
- [Pliego de condiciones](../contrato/pliego-de-condiciones.md)
