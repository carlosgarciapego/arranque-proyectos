# Criterios para subagentes

## ¿Hace falta?

Sí, cuando la tarea se repite y además cumple una de estas: llena la conversación de lecturas o resultados que no se vuelven a usar, necesita otro modelo, o conviene limitarle las herramientas.

No, cuando es corta, cuando necesita ir y venir con el usuario, o cuando son pasos fijos que cabe explicar en una skill.

De 0 a 4 por proyecto suele bastar. Cada descripción ocupa contexto en cada sesión.

## Una sola función

Descríbelo en una frase con un solo verbo principal y un solo resultado. Si necesitas una "y" entre dos resultados ("revisa y corrige", "investiga y redacta"), son dos subagentes o sobra uno.

Dos subagentes no comparten función. Si Claude dudaría a cuál llamar, junta o renombra.

## Modelo

El más económico que haga bien el trabajo. Usa el alias, no un ID con versión, para que siga vigente. Escríbelo siempre: sin `model`, normalmente hereda el de la conversación, que puede ser el más caro.

| Modelo | Para | Ejemplos |
|---|---|---|
| `haiku` | Mecánico, con regla clara y fácil de comprobar | buscar, listar, extraer, dar formato, renombrar |
| `sonnet` | Ejecutar con criterio algo ya decidido | escribir código o documentos según un plan, pruebas, correcciones |
| `opus` | Decidir con ambigüedad o donde un error sale caro | diseñar, planear, revisar un cambio no trivial |
| `fable` | Solo si el usuario lo pide | |

Señales de modelo mal puesto: `opus` en algo que sigue una plantilla; `haiku` en algo que decide o que ya hubo que rehacer; `inherit` o sin modelo.

## Pareja planear y ejecutar

Conviene cuando la tarea mezcla pocas decisiones difíciles con mucho trabajo mecánico. No conviene si el plan sería tan largo como el trabajo.

1. El que planea (`opus`) escribe el plan en `docs/planes/<AAAA-MM-DD>-<tema>.md`: objetivo, pasos numerados, archivos que toca, cómo comprobar cada paso y qué no hacer.
2. La conversación principal lee el plan y aclara dudas con el usuario.
3. El que ejecuta (`sonnet`, o `haiku` si todo es mecánico) recibe la ruta del plan. Si el plan no alcanza o choca con la realidad, se detiene y reporta; no improvisa.
4. Una sola revisión al final, si el cambio no es trivial.

Van uno después del otro, nunca a la vez.

## Herramientas

Las mínimas. Quien lee o revisa: `Read, Grep, Glob`. Quien investiga errores: además `Bash`, para reproducirlos. Quien planea: además `Write`, solo para su plan. Quien ejecuta: `Read, Grep, Glob, Edit, Write, Bash`. No pongas `Agent`, para que no abra otros.

## Formato

Archivo `.claude/agents/<nombre>.md`. El `---` va en la primera línea. Si la descripción lleva dos puntos, ponla entre comillas: sin ellas el archivo puede no cargarse. Nombre en minúsculas, con guiones, sin acentos ni `:`, y distinto de los que trae Claude Code (`Explore`, `Plan`, `general-purpose`).

```markdown
---
name: planificador
description: Escribe el plan de un cambio no trivial antes de ejecutarlo. Úsalo cuando haya decisiones de diseño y varios archivos. No ejecuta.
tools: Read, Grep, Glob, Write
model: opus
---

Tu única función es escribir el plan. No cambias nada más: solo escribes en `docs/planes/`.

1. Lee lo necesario del proyecto y `CLAUDE.md`.
2. Escribe `docs/planes/<AAAA-MM-DD>-<tema>.md` con objetivo, pasos numerados, archivos que toca, cómo comprobar cada paso y qué no hacer. Quien lo ejecute no verá esta conversación.
3. Responde con la ruta, el resumen y las dudas abiertas, en 15 líneas o menos.
```

```markdown
---
name: ejecutor
description: Ejecuta un plan ya aprobado de docs/planes, paso a paso. Úsalo solo cuando exista el plan. No rediseña.
tools: Read, Grep, Glob, Edit, Write, Bash
model: sonnet
---

Tu única función es ejecutar el plan que te indiquen.

1. Lee el plan completo antes de tocar nada.
2. Sigue los pasos en orden y comprueba cada uno como dice el plan.
3. Si un paso no se puede hacer como está escrito, detente y explica por qué. No cambies el diseño.
4. Responde con lo hecho, lo comprobado y lo pendiente, en 15 líneas o menos.
```
