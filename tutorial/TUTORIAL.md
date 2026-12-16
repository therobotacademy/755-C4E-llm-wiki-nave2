# Tutorial: mi primer LLM Wiki

Se va escribiendo a medida que avanzamos con Claude Code. Cada paso recoge qué se hace, qué le dije a Claude y qué pasó.

## Paso 0 · Ver qué hay en la plantilla

**Lo que escribí:**
> ¿Qué hay aquí?

**Lo que encontramos:** una plantilla para construir wikis en Obsidian, todavía vacía (sin `wiki/`, sin `raw/`, sin fuentes).

| Ruta | Qué es |
|---|---|
| `CLAUDE.md` | Instrucciones para el agente: rol, capas y reglas |
| `.claude/skills/` | Tres skills: `karpathy-llm-wiki` (orquestador), `obsidian-vault-builder`, `obsidian-graph-colors` |
| `docs/` | Diseño del proceso (`docs/PROCESO.md`) y diagramas |
| `README.md`, `LICENSE`, `.gitignore` | Presentación, licencia y exclusiones de git |

## La idea en 30 segundos

**Lo que escribí:**
> Soy novato en LLM Wiki, y tengo una carpeta con información de un proyecto que quiero gestionar. Guíame paso a paso

Sin wiki, para saber algo del proyecto abres diez archivos y buscas. Con un LLM Wiki, **Claude lee esos archivos una vez y escribe unas fichas resumidas y enlazadas entre sí**. Luego preguntas *"¿qué se decidió sobre el presupuesto?"* y contesta desde esas fichas. Cuando llega un documento nuevo, las actualiza.

Solo hay tres sitios:

- **Tu carpeta**: los originales. No se tocan.
- **`raw/`**: el texto extraído de esos originales.
- **`wiki/`**: las fichas. Es lo que se lee en Obsidian.

## El camino

| Paso | Qué hace Claude | Qué hago yo | Estado |
|---|---|---|---|
| 1. Mirar | Revisa la carpeta, sin cambiar nada | Darle la ruta | Hecho |
| 2. Planear | Propone en qué temas dividir el wiki | Decir si me encaja | Hecho |
| 3. Montar | Crea el wiki vacío | Tener Obsidian cerrado | Hecho |
| 4. Probar | Procesa solo 2 o 3 documentos | Leer las fichas y decir qué cambiaría | Hecho |
| 5. Completar | Procesa el resto | Nada | Hecho |
| 6. Usar | Me enseña a preguntar, añadir documentos y revisar | Preguntar | **Siguiente** |

## Paso 1 · Mirar

Claude necesita dos cosas:

1. **La ruta de la carpeta.** En el Explorador de Windows: clic derecho sobre la carpeta → *Copiar como ruta de acceso*, y pegarla en el chat.
2. **Una frase: de qué va el proyecto y para qué lo quiero gestionar.** Ejemplo: *"Es un curso que imparto y quiero tener controlados temario, entregas y fechas"*. Esto decide cómo se organizan las fichas.

Consejos:

- No hace falta ordenar ni limpiar la carpeta antes.
- Si hay **datos personales o confidenciales** (notas de alumnos, contratos, contraseñas), avisar antes: lo que se procesa se envía al modelo. Esos archivos se pueden dejar fuera sin abrirlos.

> **Truco:** se le puede pedir a Claude *"Ve guardando esta conversación para que me sirva de tutorial"*. Así se creó este archivo.

**Lo que escribí:**
> Ruta: `sources\paquete_nave_2`. De qué va el proyecto: construcción de una nave industrial

**Lo que encontró Claude** (leyó los 9 PDFs, sin modificar nada):

- 1 extracto del pliego, con las reglas para calcular plazos.
- 2 versiones del plan de obra del montaje de la estructura (Rev. 0 y Rev. 1).
- 6 actas de reunión semanal. Casi todo es texto de trámite; lo que cambia el plan son una o dos frases por acta, en el punto "La planificación".
- **Ojo:** la Rev. 1 solo recoge las actas 1 a 3. Las actas 4, 5 y 6 cambian el plan después y no hay Rev. 2. Quien abra "el último plan" leería un plan desactualizado.
- La numeración de los archivos salta del 01 al 16: puede que falten documentos.

## Paso 2 · Planear

Claude propone tres temas (las carpetas del wiki):

| Tema | Responde a | Sale de |
|---|---|---|
| `plan-de-obra` | ¿Cómo está la obra hoy? Tareas, duraciones, dependencias | Planes + actas |
| `decisiones` | ¿Qué se acordó, cuándo y qué se anuló después? | Actas |
| `normas` | ¿Con qué reglas se calculan plazos, holguras y camino crítico? | Pliego |

Mi parte: decir si me encajan o qué cambiaría, y confirmar que no faltan documentos.

**Lo que escribí:**
> 1- ok, 2-están todos

## Paso 3 · Montar

1. Claude comprobó si Obsidian estaba abierto. Lo estaba, así que **paró y me pidió cerrarlo** (abierto, puede sobrescribir la configuración).
2. Lo cerré y escribí: *"Listo"*.
3. Claude creó:
   - `wiki/` con las carpetas `plan-de-obra`, `decisiones` y `normas`, todavía vacías
   - `wiki/index.md`, el **índice** de fichas
   - `wiki/log.md`, el **diario** de lo que se va haciendo
   - `wiki/.obsidian/`, la configuración de Obsidian

**Cómo abrirlo en Obsidian** (solo la primera vez):

1. Abrir Obsidian.
2. *Abrir carpeta como bóveda* (*Open folder as vault*). Si se abre otra bóveda directamente, se llega desde el nombre de la bóveda, abajo a la izquierda → *Gestionar bóvedas*.
3. Elegir la carpeta **`wiki`** de este proyecto (no la carpeta del proyecto entero).
4. Si pregunta si confío en el autor, aceptar.

## Paso 4 · Probar

**Lo que escribí:**
> Adelante

Claude procesó solo tres documentos (plan Rev. 0, acta 1 y acta 2). Procesar un documento se llama **ingest** y son siempre dos movimientos:

1. **Extraer** el texto del PDF a `raw/`.
2. **Compilar**: escribir o actualizar las fichas en `wiki/`, y apuntarlo en el índice y el diario.

Salieron cuatro fichas:

- **Plan de obra actual**: la tabla de tareas, con la columna *Origen* diciendo de qué documento sale cada dato.
- **Retraso del acero**: aprobado en el acta 1.
- **Restricción de la grúa**: aprobada en el acta 2.
- **Reducción del panel de cubierta**: solo propuesta en el acta 2, así que no cambia el plan.

Qué mirar al revisar: ¿se entienden?, ¿sobra o falta algo?, ¿puedo comprobar de dónde sale cada dato?

## Paso 5 · Completar

**Lo que escribí** (después de leer las fichas de prueba):
> Está perfecto, sigue adelante

Claude procesó los 6 documentos restantes, en orden. Resultado: 9 fichas a partir de 9 documentos. Lo interesante no es que aparezcan fichas nuevas, sino que **las que ya existían se actualizan**:

- *Restricción de la grúa* pasó de "aprobada" a **anulada** (acta 5), conservando la historia.
- *Reducción del panel de cubierta* pasó de "pendiente" a **rechazada** (acta 3).
- *Plan de obra actual* incorpora los cambios de las actas 3 a 6, y avisa de que la Rev. 1 está desactualizada.

Además, al cruzar documentos Claude dejó dos **preguntas para la dirección facultativa** (correas sin vigas de pórtico, pintura antes de inspeccionar soldaduras), marcadas como observaciones suyas y no como algo que digan los documentos.

## Paso 6 · Usar

**Mi primera pregunta:**
> ¿En qué día termina la obra y qué tareas no se pueden retrasar ni un día?

Claude combinó dos fichas (*Plan de obra actual* para las tareas y *Reglas de planificación* para el método) y contestó: **termina el día 44**, y no se pueden retrasar T01, T02, T03, T04, T05, T06, T08, T12, T13, T14 ni T16. Esa respuesta no estaba escrita en ningún PDF.

Una pregunta normal (**query**) no cambia el wiki. Si quiero conservar la respuesta, le digo *"Archiva esto en el wiki"*.

### Consultas útiles para hacerle al wiki

**Lo que escribí:**
> Haz una lista de consultas útiles que justifiquen el uso de la Wiki

| Para | Consulta |
|---|---|
| Saber cómo está la obra | ¿Cuál es el plan vigente hoy? |
| | ¿En qué se diferencia el plan vigente de la Rev. 1? |
| Reconstruir qué pasó | ¿Qué pasó con la grúa? |
| | ¿Qué propuestas se han rechazado? |
| | ¿De dónde sale que el curado dure 5 días? |
| Simular antes de decidir | ¿Y si el acero se retrasa 3 días más? |
| | ¿Y si hubiéramos aceptado la segunda cuadrilla en cubierta? |
| | Tengo que acortar la obra 3 días, ¿dónde actúo? |
| Detectar riesgos | ¿Hay alguna secuencia de tareas que parezca peligrosa o ilógica? |
| | ¿Qué decisiones se aprobaron sin indicar el motivo? |
| Producir documentos | Prepárame el orden del día de la reunión nº 7 |
| | Redacta la Rev. 2 del plan de obra |
| | Hazme un resumen de una página para la propiedad |
| Cuando llega algo nuevo | Ingesta el acta 7 y dime cómo cambia la fecha de fin |

### Una consulta "¿y si...?"

**Lo que escribí:**
> ¿Y si el acero se retrasa otros 3 días?

Claude recalculó sin cambiar el wiki: la obra pasaría **del día 44 al 47**, porque el acero está en el camino crítico, y las zapatas dejarían de ser críticas (ganarían 3 días de margen).

Una simulación no modifica el plan vigente. El plan solo cambia cuando llega un documento con el acuerdo y se ingesta.
