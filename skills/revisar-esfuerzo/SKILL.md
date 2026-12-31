---
name: revisar-esfuerzo
description: "Solo manual: se ejecuta únicamente cuando el usuario escribe /revisar-esfuerzo. Compara el esfuerzo y el modelo de este chat con el trabajo que se está haciendo y recomienda bajarlos, dejarlos o subirlos, sin cambiar nada."
argument-hint: "[lo que sigue en este chat, o vacío para usar lo que ya pediste]"
---

# Revisar esfuerzo

Lo que sigue, según el usuario: $ARGUMENTS
Esfuerzo actual: ${CLAUDE_EFFORT}

Si el usuario no escribió `/revisar-esfuerzo`, detente y dile cómo llamarlo.

Esta revisión existe para ahorrar, así que debe costar poco: respóndela con lo que ya está en la conversación, sin lanzar agentes ni llamar otras skills. **No cambies el esfuerzo ni el modelo**, tampoco editando archivos de configuración: el cambio lo hace el usuario.

## 1. Datos

- **Esfuerzo:** el de arriba. Si está vacío o ves la variable sin resolver, di que no puedes verlo y pide revisarlo con `/effort`. No lo adivines.
- **Modelo:** el que indique la información de tu sesión. Si no aparece, pide verlo con `/status`.
- **Trabajo:** cuenta lo que sigue, no lo que ya se hizo. Usa lo que escribió el usuario arriba; si está vacío, lo último que pidió y lo pendiente. Si el chat apenas empieza y existe `PROGRESO.md`, lee solo ese archivo. Si aun así no sabes qué sigue, pregúntalo en una línea y termina.

## 2. Compara

Toma la parte más difícil de lo que sigue, no el promedio.

| Lo que sigue | Modelo | Esfuerzo |
|---|---|---|
| Mecánico y fácil de comprobar: renombrar, dar formato, extraer, buscar | `haiku` | `low` |
| Cambios chicos o preguntas rápidas que el usuario revisa una por una | `sonnet` | `low` |
| Trabajo normal con alcance claro: una función, un documento, seguir un plan | `sonnet` | `medium` |
| Errores difíciles, casos raros o algo que hay que verificar bien | `sonnet` | `high` |
| Diseñar, planear o decidir con ambigüedad, o donde un error sale caro | `opus` | `medium` o `high` |

`xhigh` y `max` solo se justifican si `high` ya se quedó corto. Un mismo nivel no equivale a lo mismo en otro modelo.

Señales en este chat que pesan más que la tabla:
- **Se puede bajar:** respuestas correctas a la primera, instrucciones muy precisas, tareas repetidas.
- **No bajar:** correcciones seguidas, errores que volvieron, requisitos aún sin decidir, datos de clientes, dinero o algo que no se puede deshacer.

Si no estás seguro, recomienda dejarlo igual: rehacer trabajo cuesta más que el ahorro.

## 3. Qué conviene mover

Mueve una sola cosa, primero el esfuerzo:

- **Esfuerzo:** en los modelos recientes (Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.1 y posteriores) se puede cambiar a mitad del chat sin costo extra. En los anteriores, el siguiente mensaje vuelve a leer toda la conversación.
- **Modelo:** al cambiarlo, el siguiente mensaje vuelve a leer toda la conversación sin descuento. En un chat largo recomienda hacerlo al empezar la siguiente parte: actualizar `PROGRESO.md` si existe, `/clear` y luego `/model`. Si queda poco por hacer, no vale la pena cambiarlo.
- Si solo una parte de lo que sigue es mecánica y hay un subagente que la cubre con un modelo menor, sugiere usarlo en vez de cambiar el chat.

## 4. Responde

Máximo 8 líneas:

1. **Bájalo, déjalo igual o súbelo**, con el nivel o modelo exacto.
2. Ahora: modelo y esfuerzo actuales.
3. Por qué, con algo concreto de este chat.
4. El comando en un bloque de código (`/effort medium` o `/model sonnet`), solo si hay cambio. Avisa que un nivel escrito así queda guardado como predeterminado para ese modelo; en la terminal, para usarlo solo en este chat, se abre `/effort` y se confirma con `s`. En Claude Desktop también sirve el selector de modelo y esfuerzo, si el comando no aparece.
5. Cuándo volver a subirlo, en una frase, si recomendaste bajar.

No inventes porcentajes ni cantidades de ahorro. Termina ahí: no empieces la tarea que sigue.
