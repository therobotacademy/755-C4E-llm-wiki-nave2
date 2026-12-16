# Informe de lint: afirmaciones obsoletas en el wiki de la Nave 2

**Fecha:** 2026-12-16 · **Vault:** `wiki/` · **Commit de la corrección:** `8d1d489` (rama `nave-2-wiki`)

## 1. Resumen

Al terminar la ingesta de los 9 documentos, el lint encontró **afirmaciones obsoletas**: frases que
eran ciertas cuando se escribieron, tras las primeras actas, pero que las actas posteriores
invalidaron. Estaban redactadas en presente y sin indicar a qué momento se referían, así que se
podían leer como si describieran el plan vigente.

Todas estaban en dos artículos del topic `seguimiento`:

- `wiki/seguimiento/cambios-al-plan-de-obra.md`: el registro de cambios y su sección "Lecturas".
- `wiki/seguimiento/actas-de-obra.md`: el índice de actas.

La corrección tiene dos partes:

1. **Cambio de estructura:** la sección "Lecturas" se divide en **"Estado vigente (tras el Acta 6)"**
   e **"Histórico (válido solo en su momento)"**. Cada lectura histórica indica el estado del plan al
   que corresponde ("*Tras el Acta N:*") y qué la dejó sin efecto ("*Superado:* …").
2. **Anotación de estados:** la restricción de grúa del Acta 2 (cambio C2) figura ahora como
   **anulada por el Acta 5 (C6)**, tanto en el registro de cambios como en el índice de actas.

> **Fe de erratas sobre el recuento.** El resumen anterior y la entrada de `wiki/log.md` hablan de
> "4 afirmaciones". Al revisar el diff para este informe salen **6 frases corregidas**: 4 lecturas
> en presente y 2 celdas de tabla con un estado desactualizado (sección 3). Ninguna quedó sin
> corregir; solo estaba mal el recuento. La corrección se ha añadido a `wiki/log.md`.

## 2. Por qué aparecen afirmaciones obsoletas

El wiki se compila **por acumulación** (principio *compounding*). Cada ingesta añade conclusiones a
lo que ya existe, y lo que se escribe tras una ingesta es correcto **en ese momento**. En este corpus
el plan cambió mucho de un documento a otro:

| Estado del plan | Fin de obra | Camino crítico |
|---|---|---|
| Rev0 | 43 | T01 → cimentación → T06 → T07 → T08 → cubierta → T16 |
| + Actas 1–3 = Rev1 | 46 | **empieza en T06** (restricción de grúa) → T07 → T08 → cubierta → T16 |
| + Acta 4 | 44 | T06 → T07 → **entreplanta** (T09-T17-T10-T11) → T16 |
| + Acta 5 | 39 | T01 → {cimentación ‖ acero} → T06 → T07 → entreplanta → T16 |
| **+ Acta 6 (vigente)** | **44** | T01 → {cimentación ‖ acero} → T06 → T08 → cubierta → **fachada** → T16 |

Ocurrieron dos cosas que el método de ingesta no cubría bien:

- **Una anulación explícita.** El Acta 5 *anula* un acuerdo del Acta 2: "se anula la restricción de
  la grúa aprobada en el acta nº 2". Hasta entonces las actas solo añadían o modificaban cambios.
  La cascada de la ingesta añadió los cambios C5–C8 y recalculó el plan, pero no volvió a marcar el
  estado de C2 en las tablas donde ya figuraba como "aprobado".
- **Conclusiones en tiempo presente.** Frases como "el camino crítico **empieza** en T06" o "la
  entreplanta **queda** con 2 días" no llevaban el estado del plan al que se referían. Al añadir las
  lecturas nuevas al final, las antiguas quedaron mezcladas con las vigentes, sin distinción.

## 3. Afirmaciones corregidas

### 3.1 `cambios-al-plan-de-obra.md`, sección "Lecturas"

| # | Texto original | Válido tras | Por qué está superado | Dato vigente (tras el Acta 6) |
|---|---|---|---|---|
| A1 | "**El retraso del acero (C1) no fue el problema**: tenía margen de sobra. El retraso real lo produce la **grúa (C2)**…" | Actas 1–3 (Rev1) | El Acta 5 (C6) **anula** C2: la grúa ya no retrasa nada. Además, con el curado a 5 días (C7) el acero ya no tiene margen. | El acero tiene **holgura 0** y es crítico. La grúa no impone ninguna restricción. |
| A2 | "Desde el Acta 2, el camino crítico **empieza en T06, por la restricción**… Adelantar la cimentación o el acero ya no acorta la obra." | Actas 2–4 | Sin la restricción (C6), la obra vuelve a arrancar en T01. Con C7, cimentación y acero terminan los dos el día 16. | El crítico empieza en **T01**, con **dos ramas críticas en paralelo**: acortar cualquiera de ellas **no basta**; un retraso en cualquiera de ellas **sí** retrasa la obra. |
| A3 | "**Con C4**, la entreplanta queda con 2 días de holgura, igual que la fachada. Hay dos ramas a 2 días de volverse críticas." | Acta 3 (Rev1) | C5 la hizo crítica (Acta 4). Después C8 (Acta 6) la devolvió a holgura 5, y la fachada pasó a ser crítica. | Entreplanta: **holgura 5**. Fachada (T14): **crítica**. |
| A4 | "**C5 hace crítica la entreplanta.** … la rama T07-T09-T17-T10-T11 pasa a marcar el ritmo…" | Actas 4–5 | Con C8, la fachada va en serie tras la cubierta y la rama T08 → T12 → T13 → T14 pasa a ser la crítica. | T07 y la entreplanta tienen **holgura 5**. |

Ninguna se borró: las cuatro se movieron a **"Histórico"** con el prefijo del estado en que eran
ciertas y una nota "*Superado:*" con el motivo. La lectura hipotética sobre C3 ("si se hubiera
aprobado… el fin bajaría al día 44") también pasó a "Histórico" sin cambios: es un cálculo sobre el
plan de Rev1 y lleva su propia advertencia.

En **"Estado vigente"** quedan tres lecturas, ya correctas antes del lint:

- el balance final frente a Rev0 es de +1 día
- el acero ya no tiene margen
- C6 y C7 bajarían la obra al día 39, pero C8 la devuelve al 44

### 3.2 Estados desactualizados en tablas

| # | Ubicación | Antes | Después | Motivo |
|---|---|---|---|---|
| A5 | `cambios-al-plan-de-obra.md`, fila C2, columna *Estado* | `aprobado` | `aprobado → anulado en Acta 5 (C6)` | La restricción de grúa aparecía como acuerdo en vigor aunque la fila C6 de la misma tabla la anulaba. |
| A6 | `actas-de-obra.md`, fila del Acta 2 | "T06 no antes del día 22; propuesta T13 → 4 días (pendiente)" | "T06 no antes del día 22 (*anulado en el Acta 5*); propuesta T13 → 4 días (pendiente; rechazada en el Acta 3)" | Dos estados de la fila habían cambiado después: la restricción se anuló y la propuesta "pendiente" se rechazó en el Acta 3. |

## 4. Cómo se detectaron

| Paso | Herramienta | Resultado |
|---|---|---|
| Lint determinista | script: índice ↔ ficheros, enlaces internos y `raw:`, frontmatter, See Also, enlaces entrantes | **0 incidencias**. No detecta afirmaciones obsoletas: un texto superado tiene enlaces y formato correctos. |
| Búsqueda de palabras clave | `grep` de "vigente", "pendiente", "día 46", "fin 46" | Localizó el resto de menciones al estado. Todas eran correctas o tenían contexto histórico explícito (tabla de evolución, sección "Rev1"). |
| Lectura dirigida | revisión manual de "Lecturas" y de las tablas de estado frente al plan recalculado tras el Acta 6 | Encontró A1–A6. |

Las cifras vigentes de la sección 3 vienen del recálculo con las reglas PL-03 (pasada hacia delante
y hacia atrás) sobre Rev1 + Actas 4–6. Están en la tabla de
`wiki/planificacion/plan-de-obra-nave-2.md`.

**Artículos revisados sin incidencias:**

- `plan-de-obra-nave-2.md`: lo reescribí al ingerir las Actas 4–6 y ya marcaba "(vigente)" en cada sección.
- `holgura-y-camino-critico.md`: cada estado tiene su propio encabezado.
- `reglas-de-planificacion-pl-03.md` y `pliego-de-condiciones.md`: no dependen del estado del plan.

## 5. Límites

- La detección es **heurística**. No hay ninguna comprobación automática que compare las frases con
  el plan vigente, así que no se puede garantizar que no quede ninguna afirmación superada. Lo que sí
  está comprobado son las cifras de las tablas de cálculo.
- La entrada de lint de `wiki/log.md` decía "4 issues found, 4 auto-fixed". Lo correcto es **6 frases
  corregidas a mano**: el lint heurístico **solo informa**, no corrige solo. La corrección se ha
  añadido al log.

## 6. Recomendaciones

1. **Convención de redacción:** toda conclusión que dependa del estado del plan debe empezar por ese
   estado ("*Tras el Acta N:*" o "*Vigente (tras el Acta N):*"). Así una lectura que se queda
   antigua sigue siendo cierta como dato histórico.
2. **Cascada ante anulaciones:** cuando una fuente **anula** un acuerdo anterior, la ingesta debe
   buscar en el wiki todas las menciones del acuerdo anulado (aquí: "C2", "grúa", "día 22") y
   marcarlas, además de recalcular.
3. **Paso de lint nuevo** para el skill `karpathy-llm-wiki`: tras cada ingesta que cambie el
   resultado (fin de obra o camino crítico), comprobar que las frases en presente de las secciones
   de conclusiones coinciden con el estado vigente.

## 7. Trazabilidad

| Elemento | Ubicación |
|---|---|
| Diff de la corrección | `git show 8d1d489 -- wiki/seguimiento` |
| Registro de la operación | `wiki/log.md`, entrada `[2026-12-16] lint` y su corrección |
| Registro de la sesión | `log/2026-12-16-bootstrap-e-ingesta-pliego.md`, §8 |
| Fuentes del cambio C6 (anulación) | `raw/seguimiento/acta-5-reunion-semanal-nave-2.md`, punto 4 |
