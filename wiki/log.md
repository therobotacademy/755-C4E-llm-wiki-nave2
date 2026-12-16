# Log del wiki

## [2026-12-16] bootstrap | vault creado
- Plugins: full · grafo: vacío · layout: graph-center (archivo inicial: index.md)
- Topics: contrato, planificacion, seguimiento

## [2026-12-16] ingest | Reglas de planificación (PL-03)
- Fuente: sources/paquete_nave_2/01_Pliego_extracto.pdf → raw/contrato/pliego-condiciones-montaje-estructura-metalica.md
- Creado: Pliego de condiciones – Montaje de estructura metálica
- Creado: Holgura y camino crítico
- Nota de estructura: arts. 1–16 son relleno; el art. 16 repite el título del art. 1

## [2026-12-16] ingest | Plan de obra – Nave 2
- Fuente: sources/paquete_nave_2/16_Plan_de_obra_nave_2_Rev0.pdf → raw/planificacion/plan-de-obra-nave-2-rev0.md
- Calendario calculado con PL-03: fin de obra día 43
- Updated: Holgura y camino crítico

## [2026-12-16] ingest | Cambios al plan de obra
- Fuentes: 17_Acta_1, 18_Acta_2, 19_Acta_3 → raw/seguimiento/acta-{1,2,3}-reunion-semanal-nave-2.md
- Creado: Actas de obra
- Updated: Plan de obra – Nave 2 (vigente Rev0 + Actas 1–3, fin día 46)
- Updated: Holgura y camino crítico

## [2026-12-16] ingest | Plan de obra – Nave 2 (Rev1)
- Fuente: sources/paquete_nave_2/20_Plan_de_obra_nave_2_Rev1.pdf → raw/planificacion/plan-de-obra-nave-2-rev1.md
- Verificado: coincide con Rev0 + Actas 1–3 (17/17 tareas); fin día 46
- Updated: Cambios al plan de obra, Holgura y camino crítico, Actas de obra

## [2026-12-16] ingest | Cambios al plan de obra (Actas 4–6)
- Fuentes: 21_Acta_4, 22_Acta_5, 23_Acta_6 → raw/seguimiento/acta-{4,5,6}-reunion-semanal-nave-2.md
- C5–C8; C6 anula C2. Fin: 46 → 44 → 39 → 44 (vigente)
- Updated: Plan de obra – Nave 2 (vigente Rev1 + Actas 4–6; Rev1 desactualizada), Holgura y camino crítico, Actas de obra

## [2026-12-16] graph-colors | 3 grupos
- tag:#contrato #D6AD5C · tag:#planificacion #00FFFF · tag:#seguimiento #5CD65C — audit sin anomalías

## [2026-12-16] lint | 4 issues found, 4 auto-fixed
- Deterministas: índice, enlaces internos, raw y See Also correctos (0 incidencias)
- Superadas: Lecturas de Cambios al plan de obra (crítico desde T06, holgura entreplanta 2, C5) → movidas a "Histórico"; C2 marcado como anulado en C6; fila del Acta 2 en Actas de obra anotada
- Sugerido (no aplicado): páginas propias para "Restricción de grúa" e "Inspección OCA de soldaduras"

## [2026-12-16] lint | corrección del recuento anterior
- La entrada de lint anterior decía "4 issues found, 4 auto-fixed". Correcto: 6 afirmaciones superadas, corregidas a mano (4 lecturas en presente + 2 estados de tabla); el lint heurístico solo informa
- Detalle: ARTIFACTS/reports/2026-12-16-lint-afirmaciones-obsoletas.md

## [2026-12-16] compile | Restricción de grúa · Inspección OCA de soldaduras
- Páginas sugeridas por el lint; compiladas desde raw existente (Actas 2, 3, 5 y Rev1), sin nuevo Fetch
- Created: Restricción de grúa (seguimiento), Inspección OCA de soldaduras (planificacion), con escenarios calculados con PL-03
- Updated (enlaces y See Also): Plan de obra – Nave 2, Cambios al plan de obra, Actas de obra, Holgura y camino crítico
