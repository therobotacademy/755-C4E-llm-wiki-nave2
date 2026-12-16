Tareas concretas para lucir cada capacidad de **LLM Wiki** en directo durante la demo, ordenadas de menor a mayor impacto:

---

### 1. Consultas cruzadas con razonamiento y citas (`Query`)

Demuestran que el agente **no improvisa ni alucina**: cruza reglas contractuales (`contrato`), red de tareas (`planificacion`) e historial (`seguimiento`), citando los artículos de [index.md](file:///c:/Users/brjap/Documents/__CODE_gpu/___PROJECT_6-AZCATEC-LOYOLA/755-C4E-llm-wiki-nave2/wiki/index.md).

- **Razonamiento temporal + detección de documento desactualizado:**
  > *"¿Por qué la Rev1 está desactualizada y cuál es el fin de obra vigente hoy? Explícalo paso a paso desde el día 43 hasta el 44."*
  >
- **Impacto histórico de una decisión:**
  > *"¿Cuánto nos costó en plazo la inspección OCA de soldaduras (T17) en cada momento de la obra y por qué hoy tiene holgura 5?"*
  > *(Cruza [inspeccion-oca-de-soldaduras.md](file:///c:/Users/brjap/Documents/__CODE_gpu/___PROJECT_6-AZCATEC-LOYOLA/755-C4E-llm-wiki-nave2/wiki/planificacion/inspeccion-oca-de-soldaduras.md) y [cambios-al-plan-de-obra.md](file:///c:/Users/brjap/Documents/__CODE_gpu/___PROJECT_6-AZCATEC-LOYOLA/755-C4E-llm-wiki-nave2/wiki/seguimiento/cambios-al-plan-de-obra.md)).*
  >
- **Pregunta trampa sobre el corpus:**
  > *"¿Qué obligaciones concretas imponen los artículos 1 a 16 del pliego sobre la planificación?"*
  > *(Sirve para mostrar que el wiki ya filtró el "relleno" en [pliego-de-condiciones.md](file:///c:/Users/brjap/Documents/__CODE_gpu/___PROJECT_6-AZCATEC-LOYOLA/755-C4E-llm-wiki-nave2/wiki/contrato/pliego-de-condiciones.md) y solo `PL-03` tiene contenido operativo).*
  >

---

### 2. Simulación "What-if" + Archivar conocimiento nuevo (`Query` → `Compile`)

Muestra la diferencia entre un chat efímero y un **segundo cerebro acumulativo** (el análisis se convierte en un nodo más del vault):

- **Simulación de escenario con PL-03:**
  > *"Simula qué pasa con el fin de obra y el camino crítico si la pintura intumescente (T15) sufre un retraso de 6 días, o si el proveedor de chapa colaborante (T10) se retrasa 4 días. Usa las reglas de PL-03."*
  >
- **Archivar el análisis en el wiki:**
  > *"Archiva este análisis de sensibilidad como un artículo nuevo en `planificacion`, enlázalo con `Plan de obra – Nave 2` y `Holgura y camino crítico`, y actualiza `index.md` y `log.md`."*
  >

---

### 3. Ingesta en vivo con actualización en cascada (`Ingest`)

Es el momento más vistoso de LLM Wiki: introduces **un solo evento nuevo** (por ejemplo, un Acta 7 ficticia en texto) y el agente propaga el cambio a todos los artículos afectados.

- **Prompt de demo (Acta 7 simulada):**
  > *"Ingesta esta nueva nota de seguimiento como **Acta 7**: 'En la reunión semanal se acuerda que la Inspección OCA de soldaduras (T17) requiere una segunda visita y pasa de 2 a 8 días. Además, vuelve a activarse la restricción de grúa para T06 (no antes del día 22).' Crea el `raw/` correspondiente, actualiza en cascada los artículos afectados en `wiki/` recalculando con PL-03, y registra la operación en `index.md` y `log.md`."*
  > *(Esto dispara cambios simultáneos en [plan-de-obra-nave-2.md](file:///c:/Users/brjap/Documents/__CODE_gpu/___PROJECT_6-AZCATEC-LOYOLA/755-C4E-llm-wiki-nave2/wiki/planificacion/plan-de-obra-nave-2.md), [holgura-y-camino-critico.md](file:///c:/Users/brjap/Documents/__CODE_gpu/___PROJECT_6-AZCATEC-LOYOLA/755-C4E-llm-wiki-nave2/wiki/planificacion/holgura-y-camino-critico.md), [inspeccion-oca-de-soldaduras.md](file:///c:/Users/brjap/Documents/__CODE_gpu/___PROJECT_6-AZCATEC-LOYOLA/755-C4E-llm-wiki-nave2/wiki/planificacion/inspeccion-oca-de-soldaduras.md), [restriccion-de-grua.md](file:///c:/Users/brjap/Documents/__CODE_gpu/___PROJECT_6-AZCATEC-LOYOLA/755-C4E-llm-wiki-nave2/wiki/seguimiento/restriccion-de-grua.md) y [cambios-al-plan-de-obra.md](file:///c:/Users/brjap/Documents/__CODE_gpu/___PROJECT_6-AZCATEC-LOYOLA/755-C4E-llm-wiki-nave2/wiki/seguimiento/cambios-al-plan-de-obra.md)).*
  >

---

### 4. Mantenimiento, detección de obsolescencia y síntesis (`Lint`)

Ideal para enseñar que el LLM **audita la coherencia** del vault conforme crece (como ya quedó registrado en [log.md](file:///c:/Users/brjap/Documents/__CODE_gpu/___PROJECT_6-AZCATEC-LOYOLA/755-C4E-llm-wiki-nave2/wiki/log.md)):

- **Auditoría completa del wiki:**
  > *"Haz un lint del wiki: comprueba enlaces rotos, artículos huérfanos, coherencia con `index.md` y si ha quedado alguna afirmación en tiempo presente contradicha por un acta posterior."*
  >
- **Descubrimiento de nuevos conceptos (compilación desde `raw/` sin re-ingestar PDFs):**
  > *"Revisa `raw/` y sugiere qué otro concepto transversal (como en su día `Restricción de grúa` o `Inspección OCA`) merece su propia página en `wiki/`."*
  >

---

### 5. Exploración visual y Graph View en Obsidian (`obsidian-graph-colors`)

Si tienes Obsidian abierto durante la demo:

1. Muestra cómo los 3 topics (`#contrato` dorado, `#planificacion` cian, `#seguimiento` verde) agrupan visualmente el conocimiento alrededor de `index.md`.
2. Si ejecutas la **Ingesta del Acta 7** o archivas un **análisis What-if**, abre el **Graph View** después para enseñar cómo crece el grafo con nuevos nodos enlazados y con su color automático por tag (recuerda cerrar Obsidian antes si el agente tiene que tocar `graph.json`).

---

### Secuencia recomendada para una demo de 5 minutos

1. **Abrir Obsidian** en `wiki/` → enseñar el grafo y `index.md`.
2. **Query cruzada** (ej. coste histórico de `T17` + por qué Rev1 está desactualizada).
3. **What-if + Archivar** (retraso de `T15` o `T10` → se crea nodo nuevo).
4. **Ingest de Acta 7 simulada** → ver actualización en cascada + `log.md`.
5. **Lint del wiki** → enseñar cómo el propio agente verifica que nada quedó inconsistente.
