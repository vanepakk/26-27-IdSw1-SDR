# Reglas para trabajar con IA en este repositorio

Para cualquier IA que ayude a alguien del equipo. Cada commit hecho con IA deja una ficha en [`docs/ia/registro.md`](/docs/ia/registro.md).

## Flujo

1. **Pedir.** La persona explica qué quiere, mejor con un plan o una lista de cambios.
2. **Hacer.** La IA trabaja en una rama, nunca en `main`, y solo cambia lo pedido. Si algo no está claro, pregunta.
3. **Comprobar.** La IA revisa el resultado y cuenta lo que ha salido mal o no ha podido comprobar.
4. **Registrar.** La IA añade la ficha al final del registro.
5. **Commit.** La ficha va en el mismo commit que los cambios. Un commit por tarea o fase.
6. **Revisar.** La persona mira los cambios y completa «Revisión». La IA espera su visto bueno antes de seguir con la siguiente fase.

La IA no hace push ni abre un PR si no se lo piden.

## Ficha

```markdown
## `nombre exacto del commit`

**Fecha:** AAAA-MM-DD · **Persona:** usuario de GitHub · **IA:** herramienta y modelo

- **Prompt:** resumen de lo pedido, en una o dos frases.
- **Preguntas:**
  - IA: pregunta → respuesta de la persona
  - Persona: pregunta → respuesta de la IA
- **Resultado:** qué ha cambiado, en una o dos frases.
- **Revisión:** pendiente
```

## Reglas de la ficha

- Máximo 12 líneas. Se resume, no se copia la conversación.
- Solo las preguntas que influyeron en el trabajo, cuatro como mucho. Si no hubo, «ninguna».
- No se inventa nada: ni preguntas, ni respuestas, ni comprobaciones.
- **«Revisión» es de la persona.** La IA escribe «pendiente» y solo lo cambia con lo que la persona le diga que ha revisado.
- El commit se identifica por su nombre, porque el hash no existe hasta después de hacerlo.
- Sin contraseñas, correos ni otros datos personales.
- Las fichas anteriores no se tocan, salvo su «Revisión». Si dos ramas chocan en el registro, se conservan las fichas de las dos.
- El mensaje del commit termina con la línea `Co-Authored-By` de la IA utilizada.
