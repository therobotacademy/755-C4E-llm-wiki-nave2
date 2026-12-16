# Segundo Cerebro — Nave 2 (montaje de estructura metálica)

Base de conocimiento en forma de **vault de Obsidian** sobre la obra de montaje de la estructura
metálica de la **nave 2**. La construye y mantiene un LLM ([Claude Code](https://claude.com/claude-code))
a partir del paquete documental de la obra: pliego, planes de obra y actas. Tú lees el vault y haces
preguntas.

> *"The LLM writes and maintains the wiki; the human reads and asks questions."* — A. Karpathy

El objetivo es tener siempre una visión **coherente y trazable** del plan de obra: qué dice el
contrato, qué se planificó, qué cambió en cada acta y dónde está hoy el camino crítico. Cada
afirmación remite al documento del que sale.

## Corpus y estado de ingesta

Originales en `sources/paquete_nave_2/` (🔒 solo lectura). Se ingieren **en orden cronológico**, de
modo que cada documento actualiza lo que dijo el anterior.

| # | Documento | Topic | Estado |
|---|---|---|---|
| 01 | Pliego (extracto) | `contrato` | ✅ ingerido 2026-12-16 |
| 16 | Plan de obra nave 2 — Rev0 | `planificacion` | ✅ ingerido 2026-12-16 |
| 17 | Acta 1 | `seguimiento` | ✅ ingerido 2026-12-16 |
| 18 | Acta 2 | `seguimiento` | ✅ ingerido 2026-12-16 |
| 19 | Acta 3 | `seguimiento` | ✅ ingerido 2026-12-16 |
| 20 | Plan de obra nave 2 — Rev1 (**sustituye a Rev0**) | `planificacion` | ✅ ingerido 2026-12-16 |
| 21 | Acta 4 | `seguimiento` | ✅ ingerido 2026-12-16 |
| 22 | Acta 5 | `seguimiento` | ✅ ingerido 2026-12-16 |
| 23 | Acta 6 | `seguimiento` | ✅ ingerido 2026-12-16 |

**Estado del plan:** vigente **Rev1 + Actas 4–6**, con **fin de obra el día 44** (Rev0: 43; Rev1: 46).
Rev1 está desactualizada: el Acta 5 anuló la restricción de grúa que Rev1 incluye, y no existe Rev2.
Ver [Plan de obra – Nave 2](wiki/planificacion/plan-de-obra-nave-2.md) y
[Cambios al plan de obra](wiki/seguimiento/cambios-al-plan-de-obra.md).

El estado detallado está en [`wiki/index.md`](wiki/index.md) y el historial de operaciones en
[`wiki/log.md`](wiki/log.md).

## Topics del vault

| Topic | Tag | Qué contiene |
|---|---|---|
| `contrato` | `#contrato` | Pliego de condiciones y reglas que obligan: procedimiento **PL-03** de planificación |
| `planificacion` | `#planificacion` | Planes de obra (Rev0 → Rev1), tareas, precedencias, holguras, camino crítico |
| `seguimiento` | `#seguimiento` | Actas de obra: acuerdos, incidencias, retrasos y su efecto en el plan |

Los tags del frontmatter deciden el color de cada nodo en el Graph view.

## Convenciones del dominio (PL-03)

Todos los cálculos de plazo del wiki siguen las
[Reglas de planificación PL-03](wiki/contrato/reglas-de-planificacion-pl-03.md) del pliego:

- Los plazos se cuentan en **días laborables numerados desde el día 1**, sin fechas de calendario.
- Precedencias **fin-inicio sin desfase**: la sucesora empieza el día siguiente al fin de su última predecesora.
- Una tarea que empieza en *s* y dura *d* termina en **s + d − 1**.
- "No antes del día X" significa inicio ≥ X.
- **Holgura total** = inicio más tardío − inicio más temprano. El **camino crítico** lo forman las tareas con holgura 0.
- No hay límites de recursos salvo que un documento los indique.

> ⚠ En el extracto del pliego, los artículos 1–16 son texto de relleno sin obligaciones concretas
> (ver [Pliego de condiciones](wiki/contrato/pliego-de-condiciones.md)). La única parte con contenido
> real es PL-03.

## Estructura

```
sources/paquete_nave_2/*.pdf            🔒 originales, nunca se modifican
        │  extracción a texto (pypdf)
        ▼
raw/{contrato,planificacion,seguimiento}/*.md   🔒 texto extraído, inmutable una vez creado
        │  compile → merge / nuevo artículo / cascada
        ▼
wiki/{contrato,planificacion,seguimiento}/*.md  + index.md + log.md   ← lo mantiene el LLM
        │
        ▼
wiki/.obsidian/                         config del vault (⚠ editar solo con Obsidian cerrado)
```

## Cómo usarlo

1. **Abrir el vault:** en Obsidian, *Open folder as vault* → `wiki/`. Se abre con el grafo en el
   centro e `index.md` como página inicial.
2. **Seguir ingiriendo** (en Claude Code, desde la raíz del repo): *"ingesta el siguiente documento"*
   o *"ingesta el Plan de obra Rev0"*. Cada ingesta hace siempre estos pasos:
   1. extrae el texto a `raw/` y comprueba que los rótulos de sección corresponden a su contenido
   2. compila o fusiona los artículos en `wiki/`
   3. actualiza en cascada los artículos afectados. Por ejemplo, cuando Rev1 sustituye a Rev0, o
      cuando un acta cambia una duración, las diferencias se anotan citando la fuente
   4. actualiza `index.md` y `log.md`
3. **Preguntar:** por ejemplo,
   - *"¿Cuál es el fin de obra según el plan vigente?"*
   - *"¿Qué tareas forman el camino crítico tras el Acta 4?"*
   - *"¿Qué cambió entre Rev0 y Rev1 y qué acta lo motivó?"*
   - *"¿Cuánta holgura le queda a la tarea X?"*

   Las respuestas citan los artículos del wiki. Solo se guardan en el wiki si se pide *archivar*.
4. **Mantenimiento:**
   - *"lint del wiki"* revisa el índice, los enlaces y las contradicciones, y detecta afirmaciones
     que una revisión posterior ha dejado obsoletas.
   - *"colorea el grafo"* asigna un color a cada tag. **Requiere Obsidian cerrado.**

## Requisitos

- [Obsidian](https://obsidian.md) y [Claude Code](https://claude.com/claude-code).
- Python 3 con `pypdf` para extraer los PDFs.

## Reglas de Obsidian (importantes)

- **Cierra Obsidian** antes de que el agente edite `graph.json`. Si está abierto, Obsidian guarda su
  estado en memoria y deshace el cambio.
- **`workspace.json` no se edita a mano.** Lo genera `obsidian-vault-builder` con un script.

## Motor: la receta genérica

Este vault es una instancia del **Generador de Wikis**, una receta que sirve para cualquier dominio
y se basa en tres skills de `.claude/skills/` que se comunican mediante ficheros:

| Skill | Rol |
|---|---|
| [`karpathy-llm-wiki`](.claude/skills/karpathy-llm-wiki/SKILL.md) | Punto de entrada: Ingest / Query / Lint; orquesta a los otros dos |
| [`obsidian-vault-builder`](.claude/skills/obsidian-vault-builder/SKILL.md) | Bootstrap del vault (ya ejecutado: plugins *full*, grafo vacío, layout *graph-center*) |
| [`obsidian-graph-colors`](.claude/skills/obsidian-graph-colors/SKILL.md) | Colores del Graph view por tag |

El proceso completo (visión, artefactos, operaciones y cómo llevarlo a otro dominio) está en
[`docs/PROCESO.md`](docs/PROCESO.md), con diagramas en `docs/svg/`.

## Créditos y licencia

El skill `karpathy-llm-wiki` deriva de
[Astro-Han/karpathy-llm-wiki](https://github.com/Astro-Han/karpathy-llm-wiki) (MIT). Publicado bajo
licencia MIT: ver [`LICENSE`](LICENSE).
