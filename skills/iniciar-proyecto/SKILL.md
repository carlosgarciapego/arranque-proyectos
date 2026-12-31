---
name: iniciar-proyecto
description: "Solo manual: se ejecuta únicamente cuando el usuario escribe /iniciar-proyecto. Prepara un proyecto nuevo o existente: entrevista, carpetas, reglas, subagentes con su modelo, CLAUDE.md y PROGRESO.md, con aprobación antes de crear nada."
argument-hint: "[idea del proyecto en una frase]"
---

# Iniciar proyecto

Idea recibida: $ARGUMENTS

Deja listo este proyecto para trabajar con Claude Code. Habla en el idioma del usuario.

## Reglas que mandan durante todo el comando

Valen también mientras uses otras skills. Si una skill dice algo distinto, gana esta lista.

1. **Solo a petición.** Si el usuario no escribió `/iniciar-proyecto`, detente y dile cómo llamarlo.
2. **Nada se crea ni se modifica antes del sí** a la propuesta del paso 4. Leer sí se puede.
3. **Nunca sobrescribas.** Un archivo que ya existe se conserva; solo le agregas o corriges lo que el usuario aprobó, y le enseñas antes el texto exacto.
4. **No preguntes dos veces lo mismo.** Lleva una lista de decisiones ya tomadas y pásasela a cada skill que uses.
5. **Una pregunta a la vez**, y solo si la respuesta no está en los archivos, en la idea recibida o en la conversación.
6. **Sin agentes en paralelo ni en segundo plano.** Si uno hace falta, uno a la vez y esperando su resultado.
7. No instales nada, no hagas commit ni push y no toques nada fuera de la carpeta del proyecto, salvo que el usuario lo pida.

## Paso 1. Mira dónde estás

Lista la carpeta y lee lo que haya: `CLAUDE.md`, `AGENTS.md`, `README`, `PROGRESO.md`, `.claude/`, manifiestos y `.gitignore`. Decide el caso y dilo en una línea:

- **Vacío:** no hay archivos, o solo los de git, un README corto o una licencia.
- **Existente:** ya hay código, documentos o reglas. Respeta su estructura; no propongas mover ni renombrar.
- **Ya iniciado:** el `CLAUDE.md` contiene la marca `arranque-proyectos`. Modo actualización: haz el paso 2; del 3, solo Automatizaciones y solo si siguen pendientes en `PROGRESO.md`; en el 4 propone solo lo que falta o quedó viejo. Una skill es nueva si sirve al trabajo de este proyecto y no está en `CLAUDE.md` ni en "Propuestas rechazadas". Si no falta nada, di que está al día y termina.

Si la carpeta parece no ser un proyecto (la carpeta personal, el escritorio, la raíz del disco), detente y pide la correcta.

## Paso 2. Busca las skills disponibles

Hazlo en cada ejecución; no te quedes con los nombres de este archivo.

1. Parte de la lista de skills disponibles en esta sesión.
2. Si una candidata trae la descripción cortada o vacía, lee solo el encabezado de su `SKILL.md` (en `~/.claude/skills`, `~/.claude/plugins` o `.claude/skills`). No recorras todas. Si no puedes leer esas carpetas, sigue con la lista de la sesión.
3. Elige **por lo que dice la descripción**, no por el nombre. Una skill sirve si cubre una de estas etapas:

| Etapa | Preferida si está | Si no hay ninguna |
|---|---|---|
| Entender la idea | `entrevistador-procesos` | Preguntas de respaldo (abajo) |
| Documentar el proyecto | `setup-project` | Tú redactas la documentación mínima |
| Recomendar automatizaciones | `claude-automation-recommender` | Usa los criterios del paso 4 |
| Redactar instrucciones claras para la IA | `optimizador-prompts` | Las redactas tú con las plantillas |
| Trabajo propio de este proyecto (tecnología, tipo de documento, cliente) | Cualquiera cuya descripción encaje | Se omite |

Los nombres pueden llevar prefijo (`plugin:skill`); compara la última parte. Una skill nueva que cubra una etapa mejor o complete un hueco se suma, aunque no aparezca aquí. Si dos cubren lo mismo, usa una y di por qué.

No llames a las que publican, envían o pagan, aunque también hagan otra cosa, ni a las que solo el usuario puede llamar (`disable-model-invocation: true` en su encabezado). Si alguna le sirve al proyecto, menciónala con su comando.

Dile al usuario en pocas líneas cuáles usarás y para qué. No esperes respuesta para seguir.

## Paso 3. Entiende y documenta

**Idea larga o desordenada.** Solo si la idea recibida es un dictado, mezcla varios temas o pasa de unas 100 palabras: usa la skill de instrucciones para ordenarla y enseña el resultado en pocas líneas. Lo que ya quede claro ahí entra en la lista de decisiones y no se vuelve a preguntar. Si la idea es corta, sáltate esto.

**Entrevista.** Llama a la skill de entrevista. Pásale la idea recibida, lo que viste en el paso 1 y la lista de decisiones. Debes terminar sabiendo: objetivo, para quién es, resultado esperado, herramientas, un ejemplo real de entrada o de salida, límites, y qué tareas serán frecuentes, repetitivas o delicadas. **Al tener eso, cierra la entrevista**, aunque la skill marque más fases: suelen bastar de 5 a 8 preguntas. Lo que el usuario no sepa o no tenga a la mano queda como pendiente. Resume en menos de 15 líneas y di que puede pedirte profundizar.

*Preguntas de respaldo, si no hay skill:* ¿qué quieres lograr y para quién?, ¿qué debe existir cuando esté terminado?, ¿con qué herramientas?, ¿qué tareas se van a repetir?, ¿qué no debe pasar nunca?

**Documentación.** Llama a la skill de documentación con el resumen de la entrevista como respuestas ya dadas. Úsala hasta tener su propuesta: sus archivos entran en la propuesta del paso 4 y se escriben en el paso 5, con el mismo sí. Pregunta solo las decisiones que son suyas y siguen abiertas. Cada dato vive en un solo archivo: estado, decisiones y propuestas rechazadas en `PROGRESO.md`; lo demás se enlaza, no se copia. En un proyecto vacío no hay código que descubrir: sáltate esa parte.

**Automatizaciones.** Solo si ya hay código o documentos reales, llama a la skill que recomienda automatizaciones y usa su resultado como insumo del paso 4. Si está vacío, déjalo como pendiente en `PROGRESO.md`.

## Paso 4. Enseña la propuesta y espera

Lee antes:
- `${CLAUDE_SKILL_DIR}/references/plantillas.md` (carpetas, CLAUDE.md, PROGRESO.md)
- `${CLAUDE_PLUGIN_ROOT}/references/criterios-subagentes.md` (una sola función, modelo, formato)

Si ves esas rutas sin resolver, están en `references/` junto a este archivo y en `references/` dos carpetas arriba.

Con las funciones ya decididas, usa la skill de instrucciones **una sola vez** para redactar juntos los textos que leerá la IA: el cuerpo de cada subagente, el de cada skill nueva y el mensaje de la primera tarea. Dale el formato de las plantillas y los límites de los criterios, que mandan sobre su estructura. Si esa skill quiere preguntar si ejecuta el prompt o terminar el turno, no lo hagas: toma el texto y sigue con la propuesta. Si no habrá subagentes ni skills nuevas, úsala solo para la primera tarea o redáctala tú.

Presenta en un solo mensaje:

1. **Carpetas:** cada una con su para qué. Solo las que se usarán pronto.
2. **Reglas:** de 3 a 8, concretas y sacadas de la entrevista. Marca las que dedujiste tú. Si el `CLAUDE.md` ya tiene una sección de reglas, van al final de esa sección.
3. **Subagentes:** tabla con nombre, función única, modelo, herramientas y por qué ese modelo. Cero es válido en un proyecto chico. Si una skill instalada ya cubre esa función, dilo y elige una sola vía. Si ya hay subagentes que no cumplen los criterios, no los toques: nómbralos y sugiere `/auditar-subagentes`.
4. **Skills:** las instaladas que se usarán aquí y para qué. Propón una skill nueva si la tarea ya se repite hoy con pasos fijos. La que apenas se prevé se anota en "Tareas que se repiten" con 0 veces, para más adelante. Si salieron automatizaciones de otro tipo (hooks, MCP), menciónalas aquí como sugerencia, sin instalarlas.
5. **Archivos:** lista completa, marcados **nuevo**, **se agrega a** o **cambia una línea de**. Para los que ya existen, el texto exacto que agregarías o cambiarías; para los nuevos, ofrece enseñar el texto completo. Si habrá claves o contraseñas, incluye `.env` en `.gitignore`.

Cierra con una pregunta: si lo creas así o qué cambia. **Termina tu turno ahí.** "Sí, pero sin X" es un sí a todo lo demás: quita X y crea el resto. Si pide agregar o cambiar algo, enseña solo ese cambio y espera su sí.

## Paso 5. Crea lo aprobado

- Usa las herramientas de archivos (Write, Edit), no comandos de consola: así funciona igual en Windows y en la nube. Escribe las rutas con `/`.
- Justo antes de escribir cada archivo comprueba que no exista. Si apareció uno, no lo pises: avisa.
- Una carpeta sin archivos lleva un `.gitkeep`, para que git la conserve.
- Si la tecnología trae un generador que pide la carpeta vacía (por ejemplo `create-next-app`), no crees las carpetas que él genera. Deja como primera tarea en `PROGRESO.md` generarlo en una carpeta temporal y pasar el resultado aquí sin pisar lo ya creado.
- `CLAUDE.md` nuevo: menos de 60 líneas. Si ya existe, agrega solo lo aprobado, sin tocar el resto. Si el proyecto solo tiene `AGENTS.md`, el `CLAUDE.md` nuevo empieza con `@AGENTS.md`; sin esa línea, Claude Code dejaría de leerlo.
- Subagentes en `.claude/agents/<nombre>.md`, siempre con `model` escrito.
- Skills propias del proyecto en `.claude/skills/<nombre>/SKILL.md`.
- `PROGRESO.md` se crea o se pone al día al final, con lo que de verdad quedó hecho.

## Paso 6. Comprueba y cierra

Lee de vuelta los archivos creados: el encabezado de cada subagente empieza en la primera línea y tiene `name`, `description`, `tools` y `model`; el de cada skill, `name` y `description`; los archivos que ya existían conservan su contenido; si hay git, `git check-ignore` no excluye `.claude/agents` ni `.claude/skills`. Haz también la comprobación final que pida la skill de documentación.

Entrega un resumen corto: qué se creó, qué no se tocó, qué quedó pendiente y la primera tarea sugerida, con su mensaje listo para copiar en un bloque de código. No la empieces tú. Agrega:
- Que ya puede usar `/clear`: el estado quedó en `PROGRESO.md`.
- Si es una sesión en la nube, que los archivos se pierden si no se guardan en el repositorio, y ofrece hacer el commit.
- Que `/auditar-subagentes` revisa los subagentes cuando quiera, `/revisar-esfuerzo` dice si el chat puede bajar de esfuerzo o modelo, y volver a llamar `/iniciar-proyecto` suma skills nuevas.
