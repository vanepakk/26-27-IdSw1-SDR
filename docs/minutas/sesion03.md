# Minuta de la sesión 3 de requisitado — FUNIBER

## 1. Información general

- **Fecha:** Martes 15 de diciembre de 2026
- **Hora de inicio:** 12:15
- **Cliente:** Lucía Terán.
- **Equipo:** Jaime Lomo, Pablo Fernández, Leslie Romero, Ricardo Rubio, Vanessa Pak y Bernardo Zablah.
- **Objetivo de la sesión:** Validar con la clienta cómo se publica el contenido, cómo se comparten las vistas entre países y cómo se gestionan los idiomas.

## 2. Contexto de la sesión

Tras la sesión 2, el equipo había modelado la **Vista** como la unidad que se publica y el **idioma** como atributo del país. En esta sesión se contrastó ese planteamiento con la clienta, usando como ejemplo un país que necesita algo distinto a los demás (Argentina).

## 3. Publicación del contenido

Dicho por la clienta:

- Lo que se publica es el **Contenido**, no la Vista.
- La **Vista** es una plantilla: no se publica.
- Se puede preparar una Vista con sus Componentes, verla solo dentro del gestor y vincularla después.
- Una Vista se puede reutilizar: la misma Vista sirve para varios países.
- Todo viene siempre del mismo origen, el Directorio raíz: allí se decide qué se ve en cada sitio y qué no.

## 4. Idiomas

Dicho por la clienta:

- Cada **País** tiene un **idioma por defecto** y puede ofrecer otros idiomas.

El Administrador crea los idiomas a nivel de gestor (ya lo dijo en la sesión 2).

## 5. Vistas compartidas entre países: el ejemplo de Argentina

Argentina necesita algo distinto en una página que comparten los demás países. Se acordó que Argentina use una Vista propia: los Componentes comunes siguen vinculados (compartidos con la Vista de la raíz) y el suyo va aparte. Ese Componente propio puede prepararse en una Vista de la raíz que no usa ningún país (una «vista interna») y vincularse solo a la Vista de Argentina.

## 6. Reglas comentadas con la clienta

Propuestas por el equipo y comentadas en la reunión:

1. Los países que tienen vinculada la misma Vista de la raíz reciben sus cambios. Si un país necesita algo distinto, usa una Vista propia con los Componentes comunes vinculados y el suyo aparte. Un Componente nuevo de la Vista de la raíz no llega solo a una Vista propia: el Administrador lo vincula también a ella.
2. El Editor añade Contenido solo si el Administrador ya creó el Componente. El Editor crea y cambia Contenido, pero no lo publica.
3. Solo el Administrador publica, despublica y elimina Contenido. Despublicar retira el Contenido de la web sin perder su texto, sus traducciones ni su historial.
4. Cada idioma se publica por separado: publicar en español no toca el inglés.
5. Una página se ofrece en un idioma solo cuando todo lo que se ve en el idioma por defecto tiene su traducción publicada.
6. Las versiones son solo del Contenido, porque es lo único que se publica. Restaurar una versión la publica.
7. La denominación del país (máster, maestría…) vale para su idioma por defecto; en los demás idiomas, el término va escrito en la traducción.

## 7. Vocabulario del dominio

Términos nuevos o que cambian respecto al glosario de la sesión 2:

| Término | Significado provisional |
|---|---|
| Contenido | Lo que se publica: textos como cada grado o máster, en un idioma. Tiene versiones. |
| Vista | Plantilla formada por Componentes. No se publica. *(Cambia: antes se publicaba.)* |
| Idioma | Idioma que crea el Administrador en el gestor y que un País puede ofrecer. *(Cambia: antes era atributo del País.)* |
| Idioma por defecto | Idioma principal de cada País. |
| Traducción | Contenido en otro idioma que corresponde a un Contenido original. |
| Vista de la raíz | Vista del directorio raíz que pueden usar varios países.  |
| Vista propia | Vista que usa un solo país cuando necesita algo distinto.  |
| Publicar | Hacer visible en la web una versión de un Contenido. |
| Borrador | Versión de un Contenido guardada sin publicar. |

## 8. Dudas y cuestiones pendientes

1. Eliminar idiomas o quitarle un idioma a un país: no se añade hasta que la clienta lo pida.
