# Plantillas

Adapta, no copies tal cual. Quita lo que el proyecto no necesita y sustituye todo lo que va entre `<>`.

## Carpetas

Punto de partida según el tipo. Usa la convención de la herramienta cuando exista (por ejemplo, la que genera su propio comando de inicio) y no inventes otra encima.

| Tipo | Carpetas |
|---|---|
| Aplicación o script | `src/`, `tests/`, `docs/` |
| Automatización o Power Platform | `flujos/`, `apps/`, `soluciones/`, `docs/` |
| Documentos o consultoría | `fuentes/`, `borradores/`, `entregables/` |
| Datos o análisis | `datos/crudos/`, `datos/limpios/`, `analisis/`, `reportes/` |
| Contenido | `ideas/`, `borradores/`, `publicado/` |

`docs/planes/` se agrega si hay un subagente que planea.

## CLAUDE.md

Se carga en cada sesión, así que cada línea cuesta. Menos de 60 líneas. Fuera: lo que se ve leyendo los archivos, lo obvio y lo que ya diga la documentación del proyecto (enlázala). Los comandos, solo si los comprobaste.

Si el usuario tiene reglas globales en `~/.claude/CLAUDE.md`, no las contradigas ni las copies completas. La sección "Cómo trabajamos" sí va siempre, porque en la nube las reglas globales no se cargan.

```markdown
# <Nombre del proyecto>

<Una o dos frases: qué es, para quién y qué resultado busca.>

## Dónde está cada cosa

- `<carpeta>/`: <para qué>

## Reglas

- <Regla concreta de la entrevista>

## Skills para este proyecto

- `<skill>`: <cuándo usarla>

<!-- arranque-proyectos -->
## Cómo trabajamos

- `PROGRESO.md` guarda el estado. Léelo al empezar. Actualízalo al terminar cada tarea y antes de sugerir `/clear`.
- Una tarea corta la haces tú, sin subagente.
- Los subagentes de `.claude/agents/` van uno a la vez: espera el resultado antes de seguir. Nada en paralelo ni en segundo plano sin que yo lo pida, aunque una skill lo sugiera. Cada reporte, máximo 15 líneas; lo largo va a un archivo.
- Si una tarea tiene decisiones difíciles y luego trabajo mecánico, sepárala: un modelo mayor escribe el plan en `docs/planes/` y después uno menor lo ejecuta.
- Si haces algo por segunda vez, anótalo en `PROGRESO.md`, en "Tareas que se repiten". A la tercera, propón una skill (si son pasos fijos) o un subagente (si conviene aislarla o usar otro modelo).
- Antes de proponer algo nuevo, revisa si ya sirve una skill instalada o un subagente existente, y si no lo rechacé antes en `PROGRESO.md`.
- La propuesta lleva nombre, función única, modelo y por qué. Créala solo con mi sí; cada sí vale para esa propuesta.
- Cada subagente hace una sola cosa y lleva `model` escrito: `haiku` para lo mecánico, `sonnet` para ejecutar, `opus` solo para planear o revisar cambios no triviales, con una revisión al final.
```

En un proyecto que ya tiene `CLAUDE.md`, agrega desde la marca `<!-- arranque-proyectos -->` hacia abajo, más las reglas y skills aprobadas que falten. Conserva la marca: sirve para reconocer un proyecto ya iniciado. Si no se aprobó ningún par de planear y ejecutar, deja la línea igual: es la guía para detectarlo después.

## PROGRESO.md

Menos de 80 líneas. Es una foto del estado, no un diario: al actualizar, reemplaza lo viejo.

```markdown
# Progreso

Actualizado: <AAAA-MM-DD>

## Para retomar
<Dos o tres frases: en qué vamos y qué sigue. Alguien sin la conversación debe poder continuar.>

## Siguiente
- [ ] <Tarea>

## Hecho
- <AAAA-MM-DD> <Resultado>

## Decisiones
- <Decisión>: <por qué>

## Tareas que se repiten
| Tarea | Veces | Propuesta |
|---|---|---|

## Propuestas rechazadas
- <Qué y por qué, para no volver a ofrecerlo>
```

En un proyecto vacío agrega en "Siguiente": cuando ya haya código o documentos reales, pedir recomendaciones a `claude-automation-recommender` (o volver a llamar `/iniciar-proyecto`).

## Skill propia del proyecto

`.claude/skills/<nombre>/SKILL.md`. Si tiene efectos hacia afuera o debe correr solo a petición, agrega `disable-model-invocation: true` y avisa que en Claude Desktop puede no salir en el menú `/`.

```markdown
---
name: <nombre-en-minusculas>
description: "<Qué hace y cuándo usarla, con las palabras que usaría el usuario>"
---

<Pasos en orden, qué entrega y cómo se comprueba.>
```
