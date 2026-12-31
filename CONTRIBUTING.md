# Cómo colaborar

Gracias por querer mejorar el plugin. Cualquiera puede proponer cambios; Carlos decide cuáles entran.

**Errores e ideas:** abre un [issue](https://github.com/carlosgarciapego/arranque-proyectos/issues). Si algo falló, incluye tu sistema, la versión de Claude Code (`claude --version`), el comando que escribiste y qué pasó. No pegues claves ni datos de clientes.

**Cambios:** si son grandes, abre antes un issue para platicarlos.

1. Haz un fork y crea una rama.
2. Cambia una sola cosa por propuesta.
3. Comprueba el plugin y pruébalo desde tu copia, en una carpeta de prueba:

   ```
   claude plugin validate --strict .
   claude --plugin-dir .
   ```

4. Abre un pull request que diga qué cambia, por qué y cómo lo probaste.

Lo que no debe cambiar:

- Los comandos solo corren cuando el usuario los escribe.
- No se crea ni se modifica nada sin aprobación, y nunca se sobrescribe un archivo.
- Las skills de otros son opcionales: siempre hay una alternativa si no están.
- Textos en español, cortos y claros.

No cambies el número de versión; se ajusta al publicar. Lo que aportes queda bajo la licencia MIT del proyecto.
