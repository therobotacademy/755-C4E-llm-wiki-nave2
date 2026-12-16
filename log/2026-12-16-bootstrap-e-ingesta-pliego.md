# Sesión 2026-12-16 — Bootstrap del vault, ingesta del Pliego y README

> Log de sesión (trabajo de proceso). Las operaciones del vault se registran aparte en
> [`wiki/log.md`](../wiki/log.md).

## 1. Petición: "Dime los pasos a seguir para compilar el segundo cerebro"

**Estado inicial**
- Corpus en `sources/paquete_nave_2/` con 9 PDFs: `01_Pliego_extracto`, `16_Plan_de_obra_nave_2_Rev0`,
  `17`–`19` Actas 1–3, `20_Plan_de_obra_nave_2_Rev1`, `21`–`23` Actas 4–6.
- No existían `wiki/` ni `raw/`.

**Respuesta: plan en tres fases**
- **Fase 0 · Bootstrap** (con `obsidian-vault-builder`):
  1. cerrar Obsidian
  2. crear `wiki/.obsidian/`
  3. definir los topics
  4. crear `index.md` y `log.md`
- **Fase 1 · Ingest** (por cada fuente):
  1. Fetch: extraer el texto a `raw/`
  2. comprobar que los rótulos de sección describen su contenido
  3. Compile: crear o fusionar artículos en `wiki/`
  4. Cascade: actualizar los artículos afectados
  5. Post-ingest: actualizar `index.md` y `log.md`
- **Fase 2 · Mantenimiento**: Lint, colores del grafo (`obsidian-graph-colors`) y Query.

**Propuestas**
- Topics: `contrato`, `planificacion`, `seguimiento`.
- Orden cronológico de ingesta: 01 → 16 → 17–19 → 20 → 21–23. Así Rev1 corrige a Rev0 y cada acta
  actualiza lo anterior.

## 2. Petición: "Adelante"

### Bootstrap del vault
- Obsidian no estaba en ejecución (comprobado con `Get-Process obsidian`, 0 procesos).
- Valores elegidos sin preguntar, por defecto:
  - plugins: perfil **full**
  - grafo: **vacío**, es decir, el template `graph-bayesiano` con `colorGroups = []`, porque sus
    colores son de otro dominio
  - layout: **graph-center**, con archivo inicial `index.md`
- `workspace.json` se generó con `build_workspace.py`, no a mano.
- Los 5 JSON de `wiki/.obsidian/` se comprobaron como válidos.
- Carpetas creadas: `raw/{contrato,planificacion,seguimiento}` y `wiki/{contrato,planificacion,seguimiento}`.

### Ingesta 01 — Pliego (extracto)
- **Herramientas:** `pdfplumber` y `fitz` no estaban instalados. `pdftotext` (mingw) estropeaba los
  acentos. Se usó **`pypdf`**, que da UTF-8 correcto.
- **Fuente:** 4 páginas, generadas con ReportLab, con fecha de creación 2026-12-13.
- **Comprobación de estructura:**
  - El único contenido real son las **Reglas de planificación (PL-03)**.
  - Los artículos 1–16 son frases fijas de relleno; se comprobó por script que no hay ninguna frase
    fuera del patrón "En relación con…".
  - El Art. 16 repite el título del Art. 1.
  - Todo esto queda anotado en el campo `note:` del fichero de `raw/`.
- **Fichero en raw:** `raw/contrato/pliego-condiciones-montaje-estructura-metalica.md`.
- **Artículos del wiki creados:**
  - `wiki/contrato/reglas-de-planificacion-pl-03.md`: las 7 reglas, la fórmula de inicio y fin, y
    los errores típicos de una unidad.
  - `wiki/contrato/pliego-de-condiciones.md`: qué contiene el documento y la nota sobre los artículos
    de relleno.
  - `wiki/planificacion/holgura-y-camino-critico.md`: método de pasada hacia delante y hacia atrás
    con las convenciones de PL-03. Falta aplicarlo con datos reales, que llegarán con los planes de
    obra.
- **Índice y log:** `wiki/index.md` y `wiki/log.md` creados y actualizados.

## 3. Petición (a mitad de turno): "Reescribe el README para el caso concreto de este Segundo Cerebro"

`README.md` se reescribió de guía genérica a la Nave 2 en concreto. Ahora incluye:
- una tabla del corpus con el estado de ingesta (01 ✅, el resto ⏳)
- los topics y sus tags
- un resumen de las reglas PL-03 y el aviso sobre los artículos de relleno del pliego
- un diagrama de capas con las rutas reales
- cómo usarlo, con preguntas de ejemplo
- los requisitos (`pypdf`)
- la receta genérica de tres skills, como sección final "Motor"

## 4. Petición: "Adelante" — ingesta 16, Plan de obra Rev0

**Fuente**
- 1 página, 16 tareas (T01–T16) con duración y predecesoras.
- Sin restricciones "no antes de" ni fechas.
- Comprobación de estructura: el PDF viene con una celda por línea y se reconstruyó como tabla
  markdown; queda anotado en `note:`.

**Cálculo**
- Script `cpm.py` en el scratchpad de la sesión: pasada hacia delante y hacia atrás con PL-03.
- **Fin de obra: día 43.**
- Camino crítico: T01-T02-T03-T04-T06-T07-T08-T12-T13-T16.
- Holguras: T05 = 6, T14 = 2, T09/T10/T11/T15 = 4.

**Ficheros**
- raw: `raw/planificacion/plan-de-obra-nave-2-rev0.md`.
- Nuevo artículo: `wiki/planificacion/plan-de-obra-nave-2.md`, con la tabla ES/EF/LS/LF/holgura,
  la estructura de la red, los puntos sensibles y una tabla de revisiones donde Rev0 es la vigente.
- Cascada: `holgura-y-camino-critico.md` recoge ya los datos de Rev0.
- Actualizados también: `index.md`, `wiki/log.md` y el estado en el README.

## 5. Petición: "Haz commit y continúa"

**Commit**
- Rama nueva `nave-2-wiki` (no se commitea en master) y commit `942a652` con el vault, raw/, wiki/,
  README y log.
- `sources/` se deja sin trackear: son los PDFs originales.

**Ingesta 17–19, Actas 1–3**
- Comprobación de estructura: unos 10 puntos de relleno por acta. Las decisiones están solo en el
  punto "La planificación" (p. 9 en el Acta 1, p. 3 en las Actas 2 y 3) y el acta cierra con "Plan de
  obra: se modifica según el punto N". Las frases de decisión se localizaron por script.
- Cambios, recalculando con `cpm.py` después de cada acta:
  - C1: T05 = 14 días. Fin 43, sin cambio.
  - C2: T06 ≥ día 22 por la grúa. **Fin 46**; la cimentación deja de ser crítica.
  - C3: propuesta T13 = 4 días. Pendiente en el Acta 2, rechazada en el Acta 3.
  - C4: alta de T17 (OCA, 2 días) tras T09, y T10 ← T17. Fin 46, sin cambio; la entreplanta queda con
    holgura 2.
- Ficheros:
  - raw: `raw/seguimiento/acta-{1,2,3}-reunion-semanal-nave-2.md`
  - nuevos: `wiki/seguimiento/actas-de-obra.md` y `wiki/seguimiento/cambios-al-plan-de-obra.md`
  - cascada: `plan-de-obra-nave-2.md` (plan vigente y Rev0 como referencia) y
    `holgura-y-camino-critico.md`
  - también: `index.md`, `wiki/log.md` y README
- Ambigüedades anotadas: las actas no tienen fecha ni día de obra; "T10 pasa a depender de T17" se
  interpreta como sustitución.

## 6. Petición: "Adelante" — commit e ingesta 20, Plan Rev1

- Commit `ca13140` en `nave-2-wiki` con la ingesta de las Actas 1–3.
- Rev1 tiene 17 tareas, la restricción "T06 no antes del día 22" y la nota "recoge los acuerdos de
  las actas nº 1 a 3 y sustituye a la Rev. 0".
- Comparación por script con el plan calculado (Rev0 + Actas 1–3): **0 diferencias**. Fin 46, mismo
  camino crítico.
- Rev1 confirma que "T10 pasa a depender de T17" era una sustitución (T10 ← T17).
- Ficheros:
  - raw: `raw/planificacion/plan-de-obra-nave-2-rev1.md`
  - cascada: plan-de-obra (Rev1 vigente), cambios-al-plan-de-obra (sección "Consolidación en Rev1"),
    holgura-y-camino-critico, actas-de-obra
  - también: index, wiki/log y README

## 7. Petición: "Adelante" — ingesta 21–23, Actas 4–6

- Comprobación de estructura: el mismo formato de relleno. Las decisiones están en "La planificación"
  (p. 9 en el Acta 4, p. 4 en las Actas 5 y 6), y coinciden con el cierre "se modifica según el punto
  N". Se comprobó por script que no hay frases de decisión en los demás puntos.
- Cambios, recalculando sobre Rev1:
  - C5 (Acta 4): T08 ← solo T06. Fin **44**; la entreplanta pasa a ser crítica.
  - C6 (Acta 5): **anula C2**, T06 sin restricción. Fin 41.
  - C7 (Acta 5): T04 = 5 días. Fin **39**; cimentación y acero terminan los dos el día 16 y las dos
    ramas son críticas.
  - C8 (Acta 6): T14 ← T08, T13. Fin **44**; crítico T01 → {cimentación ‖ acero} → T06 → T08 →
    T12 → T13 → T14 → T16.
- Contradicción anotada: Rev1 mantiene la restricción de grúa que anula el Acta 5. No hay Rev2, así
  que el plan vigente (Rev1 + Actas 4–6) lo calcula el wiki.
- Ficheros:
  - raw: `raw/seguimiento/acta-{4,5,6}-reunion-semanal-nave-2.md`
  - plan-de-obra reescrito: vigente fin 44, evolución completa, Rev0 como referencia
  - cambios-al-plan-de-obra: C5–C8 y lecturas
  - holgura-y-camino-critico: estados intermedios y vigente
  - actas-de-obra: índice 1–6
  - también: index, wiki/log y README (estado del plan)
- **Corpus completo ingerido (9/9).**

## 8. Petición: "Adelante" — colores del grafo y lint

- **Colores del grafo** (Obsidian cerrado, 0 procesos): `tag:#contrato` #D6AD5C (dorado),
  `tag:#planificacion` #00FFFF (cian), `tag:#seguimiento` #5CD65C (verde). `audit.py` sin anomalías,
  2 artículos por grupo.
- **Lint determinista:** todos los artículos en el índice, 0 enlaces rotos (internos y `raw:`),
  frontmatter completo, See Also presentes, 0 páginas huérfanas.
- **Lint heurístico, 4 afirmaciones superadas corregidas:**
  - en Cambios al plan de obra, las "Lecturas" se separan en "Estado vigente" e "Histórico"
    (crítico desde T06, holgura 2 de la entreplanta, efecto de C5)
  - C2 se marca como "anulado en Acta 5 (C6)"
  - la fila del Acta 2 en Actas de obra queda anotada
- **Sugerido, sin aplicar:** páginas propias para "Restricción de grúa" e "Inspección OCA de soldaduras".

## 9. Peticiones: informe de lint, commit, páginas nuevas, PR y merge

- Informe `ARTIFACTS/reports/2026-12-16-lint-afirmaciones-obsoletas.md`. Corrige el recuento: fueron
  6 afirmaciones, no 4, y se corrigieron a mano. Commit `e12196d`.
- Páginas nuevas, compiladas desde los ficheros de `raw/` existentes:
  - `wiki/seguimiento/restriccion-de-grua.md`: ciclo de vida (aprobada en el Acta 2, en Rev1,
    anulada en el Acta 5), efecto en cada estado y sensibilidad. Hoy, cada día de grúa después del
    día 17 retrasa un día el fin; la restricción original costaría 5 días (fin 49).
  - `wiki/planificacion/inspeccion-oca-de-soldaduras.md`: T17. Criticidad por estado: holgura 2,
    después crítica en las Actas 4–5 (costó 2 días), vigente holgura 5. Admite hasta 7 días sin
    retraso.
- Escenarios calculados con `cpm.py`. Enlaces añadidos en 4 artículos, en index y en wiki/log.
  0 enlaces rotos; `audit.py` sin anomalías.
- PR y merge a master pedidos por el usuario.

## Pendiente
- Abrir `wiki/` en Obsidian y empezar a hacer consultas (Query).
- El SKILL.md de `karpathy-llm-wiki` sigue poniendo `pdfplumber` como ejemplo de extractor.
- `sources/` fuera de git.
