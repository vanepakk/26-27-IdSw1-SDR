# Registro de commits hechos con IA

Una ficha por commit, de la más antigua a la más reciente. Las reglas están en [AGENTS.md](/AGENTS.md).

Para ver los cambios de un commit: `git log --oneline` para buscar su nombre y `git show <hash>`.

---

## `style(modelos): diagramas sin estilos ni comentarios`

**Fecha:** 2026-12-22 · **Persona:** RrubioCasa · **IA:** Claude Code (Opus 5.6)

- **Prompt:** aplicar en una rama nueva un plan de correcciones de la tutoría, escrito por fases, con un commit por fase y parando al final de cada una. Este commit es la Fase 1.
- **Preguntas:**
  - IA: ¿doy por buena la Fase 1 y sigo con la Fase 2? → Antes hay que crear este registro y probarlo con la Fase 1.
- **Resultado:** 38 diagramas sin comentarios, estilos ni trucos de colocación, con sus `.svg` exportados de nuevo. En los modelos del dominio, Editor queda encima de Administrador.
- **Revisión:** completada

## `docs(ia): registro de commits hechos con IA`

**Fecha:** 2026-12-22 · **Persona:** RrubioCasa · **IA:** Claude Code (Opus 5.6)

- **Prompt:** crear un registro breve con el nombre de cada commit, el resumen del prompt y las preguntas, y dejar las reglas en un archivo que pueda seguir la IA de cualquier compañero.
- **Preguntas:**
  - Persona: ¿cómo demuestro que uso la IA correctamente? → Con el plan, un registro por fase, un commit por fase con coautoría y la revisión de una persona.
- **Resultado:** reglas en `AGENTS.md`, que `CLAUDE.md` carga para Claude Code, y este registro con la Fase 1 como primera ficha.
- **Revisión:** completada

## `refactor(casos-de-uso): un actor menos, paquetes y herencia según tutoría`

**Fecha:** 2026-12-22 · **Persona:** RrubioCasa · **IA:** Claude Code (Opus 5.6)

- **Prompt:** Fase 2 del plan de la tutoría: quitar el actor `UsuarioNoLogueado`, reorganizar los paquetes de casos de uso y actualizar los textos.
- **Preguntas:** ninguna.
- **Resultado:** `Visitante` inicia sesión, los paquetes son Web, Acceso y Panel del gestor, y las fichas coinciden con ellos. La herencia usa `<|-right-`, no `<|-d-` como traía el plan, porque así Administrador queda debajo de Editor.
- **Revisión:** completada

## `fix(detalle): editarVista tiene cinco extend`

**Fecha:** 2026-12-22 · **Persona:** RrubioCasa · **IA:** Claude Code (Opus 5.6)

- **Prompt:** corregir en la ficha de `editarVista` «cuatro `<<extend>>`» por «cinco».
- **Preguntas:**
  - IA: ¿das por buena la Fase 2, corrijo el error y sigo con la Fase 3? → Sí.
- **Resultado:** una palabra corregida, que ahora coincide con el diagrama de casos de uso.
- **Revisión:** completada

## `refactor(contexto): mover a actores y casos de uso y quitar el general`

**Fecha:** 2026-12-22 · **Persona:** RrubioCasa · **IA:** Claude Code (Opus 5.6)

- **Prompt:** Fase 3 del plan de la tutoría: llevar los diagramas de contexto a «Actores y casos de uso», retirar el general y actualizar los enlaces.
- **Preguntas:**
  - Persona: ¿qué archivos reviso para poner las revisiones en «aceptado»? → Una lista de archivos por commit.
- **Resultado:** imágenes y fuentes en sus carpetas `contexto/`, el general como cuarta iteración y el Visitante con `iniciarSesion()` en su diagrama. No quedan enlaces rotos.
- **Revisión:** completada

## `fix(detalle): solo los verbos permitidos para actor y sistema`

**Fecha:** 2026-12-22 · **Persona:** RrubioCasa · **IA:** Claude Code (Opus 5.6)

- **Prompt:** Fase 4 del plan de la tutoría: usar en el detalle solo los verbos permitidos por el temario, en los diagramas y en sus fichas.
- **Preguntas:**
  - IA: ¿das por buena la Fase 3 y sigo con la Fase 4? → Sí, con las revisiones completadas a mano.
- **Resultado:** en 19 casos de uso el actor «introduce» o «solicita» y el sistema «permite introducir», en lugar de seleccionar. Quedan dos notas de diseño con «selección» y «seleccionado», pendientes de decidir.
- **Revisión:** pendiente

## `fix(detalle): quitar «selección» de dos notas de diseño`

**Fecha:** 2026-12-22 · **Persona:** RrubioCasa · **IA:** Claude Code (Opus 5.6)

- **Prompt:** cambiar las dos frases de las notas de diseño que aún hablaban de seleccionar.
- **Preguntas:**
  - IA: ¿cambio las frases de `abrirDirectorio` y `publicarContenido` como propongo? → Sí.
- **Resultado:** las dos notas usan ahora los mismos verbos que el escenario.
- **Revisión:** pendiente

## `refactor(flujos): flujo de trabajo de FUNIBER sin tecnicismos`

**Fecha:** 2026-12-22 · **Persona:** RrubioCasa · **IA:** Claude Code (Opus 5.6)

- **Prompt:** Fase 5 del plan de la tutoría: reescribir los dos flujos para que describan cómo trabaja FUNIBER, sin nombrar la herramienta.
- **Preguntas:**
  - IA: ¿quito los enlaces a estos flujos en `editarContenido` y `vincularVista`? → Sí.
- **Resultado:** los dos flujos nuevos no mencionan directorios, vistas ni ningún otro término del gestor, y en el README llevan el rótulo «FUNIBER».
- **Revisión:** pendiente
