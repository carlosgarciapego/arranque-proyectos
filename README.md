# Arranque de proyectos

Plugin para Claude Code que deja listo un proyecto antes de empezar a trabajar: te entrevista, propone carpetas, reglas y subagentes, y crea todo solo cuando lo apruebas.

*Claude Code plugin, in Spanish: three manual commands to set up a project, audit its subagents and check whether a chat can use less effort or a smaller model.*

| Comando | Qué hace |
|---|---|
| `/iniciar-proyecto [idea]` | Te entrevista, propone carpetas, reglas y subagentes con su modelo, espera tu sí y crea todo |
| `/auditar-subagentes [nombre]` | Revisa que cada subagente tenga una sola función y el modelo correcto, y propone cambios |
| `/revisar-esfuerzo [lo que sigue]` | Te dice si el chat puede bajar el esfuerzo o el modelo, y con qué comando. No cambia nada |

Ninguno corre por su cuenta: solo cuando lo escribes.

## Instalar

Elige una sola forma. Necesitas Claude Code 2.1.295 o posterior (`claude --version`). En Windows instala también [Git](https://git-scm.com/downloads/win).

### Desde Claude Desktop o claude.ai

1. Abre <https://claude.ai/customize/plugins>.
2. Elige **Add** y luego **Add marketplace**.
3. Escribe `carlosgarciapego/arranque-proyectos`.
4. Busca **Arranque de proyectos** y elige **Add**.
5. Abre una sesión nueva de Claude Code con esa misma cuenta.

### Desde la terminal

```
claude plugin marketplace add carlosgarciapego/arranque-proyectos
claude plugin install arranque-proyectos@carlosgarciapego
```

Así queda solo en esa computadora. Para usarlo también en la nube, instálalo desde claude.ai.

## Usar

Abre Claude Code en la carpeta del proyecto, vacía o con archivos, y escribe el comando al principio del mensaje:

```
/iniciar-proyecto app para registrar visitas de obra
```

Si no aparece con el nombre corto, usa el completo: `/arranque-proyectos:iniciar-proyecto`.

- **No crea nada hasta que apruebas la propuesta.** Puedes aceptar solo una parte.
- **No sobrescribe.** En un proyecto existente conserva tus archivos y te enseña antes lo que agregaría.
- **Se puede repetir.** Si lo llamas otra vez, propone solo lo que falta.
- **Deja dos archivos de guía:** `CLAUDE.md`, con las reglas, y `PROGRESO.md`, con el estado para retomar en otro chat.
- **En la nube,** guarda los cambios en tu repositorio antes de cerrar la sesión.

`/revisar-esfuerzo` se escribe dentro del chat que quieras revisar, cuando terminas una parte o cambia el tipo de tarea. El cambio lo haces tú con `/effort` o `/model`.

### Skills opcionales

`/iniciar-proyecto` aprovecha las skills que ya tengas. Prefiere estas si las encuentra: `entrevistador-procesos`, `setup-project`, `claude-automation-recommender` y `optimizador-prompts`. No vienen incluidas y no hacen falta: sin ellas usa sus propias preguntas y plantillas.

## Actualizar

- **Si lo instalaste desde claude.ai:** en tus plugins elige **Check for updates**, o activa **Sync automatically** en el marketplace.
- **Si lo instalaste desde la terminal:** corre este comando y abre una sesión nueva.

```
claude plugin update arranque-proyectos@carlosgarciapego
```

Los cambios de cada versión están en [CHANGELOG.md](CHANGELOG.md).

## Desinstalar

- **Desde claude.ai:** **Add**, **Manage marketplaces**, y **Remove** en el menú de este marketplace. También quita el plugin.
- **Desde la terminal:** `claude plugin marketplace remove carlosgarciapego`. También quita el plugin.

Los archivos que creaste en tus proyectos se quedan.

## Qué corre en tu computadora

El plugin es texto más un gancho de una línea ([hooks/hooks.json](hooks/hooks.json)). El gancho corre cada vez que Claude quiere usar una skill, lee la petición y, si es uno de estos tres comandos, la rechaza. Si el comando lo escribes tú, pasa.

No guarda nada, no se conecta a internet y no trae programas.

## Límites

- Está hecho para Claude Code. En el chat normal de claude.ai no está probado.
- El candado usa `grep`. En Windows sin Git Bash no funciona, y Claude podría iniciar un comando por su cuenta; aun así, `/iniciar-proyecto` y `/auditar-subagentes` piden tu aprobación antes de cambiar algo.
- Las reglas de `CLAUDE.md` son una guía: Claude puede pasar alguna por alto.
- Los comandos y sus textos están en español.

## Colaborar

Los errores y las ideas van en [issues](https://github.com/carlosgarciapego/arranque-proyectos/issues). Para proponer un cambio, lee [CONTRIBUTING.md](CONTRIBUTING.md).

## Licencia

[MIT](LICENSE). Puedes usarlo, cambiarlo y compartirlo, también con fines comerciales, si conservas el aviso de licencia. Se ofrece sin garantía.

Proyecto independiente, sin relación oficial con Anthropic.
