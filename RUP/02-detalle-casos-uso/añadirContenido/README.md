<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > añadirContenido()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/editor.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación añadirContenido](./añadirContenido.svg)|
|-|
|<div align=right><sup>Código fuente: [añadirContenido.puml](./añadirContenido.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Editor` (lo hereda el `Administrador`)|
|**Objetivo**|Ampliar un `Componente` que ya tiene `Contenido` con un `Contenido` más: otro grado, otro párrafo de información, otra imagen, o la traducción de uno que ya existe|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Contenido y versiones|
|**Precondición**|`VISTA_ABIERTO`, y algún `Componente` de la `Vista` ya tiene `Contenido`|
|**Garantía de éxito**|El `Componente` tiene un `Contenido` más, con su primera `Versión`, no publicada. El `Contenido` que ya tenía no cambia y la web tampoco|
|**Garantía mínima**|Si falta un dato, la traducción ya existe o se cancela, no se añade nada y se vuelve a `VISTA_ABIERTO`|
|**Origen**|[Minuta de la sesión 3](/docs/minutas/sesion03.md)|

</div>

## Escenario

**Escenario principal**

1. El Editor solicita añadir Contenido.
2. El Sistema presenta los Componentes de la Vista con su tipo y el Contenido que ya tienen, por Idioma, y las Vistas que comparten cada Componente.
3. El Editor selecciona el Componente al que añade.
4. El Sistema presenta el Contenido que ya tiene el Componente y la solicitud de los datos del Contenido nuevo según el tipo de Componente (texto, imagen, enlace, grado...), con la selección de Idioma y, si es una traducción, del Contenido original, y permite solicitar añadir.
5. El Editor introduce los datos, selecciona el Idioma (y el original, si es una traducción) y solicita añadir.
6. El Sistema presenta el Componente con el Contenido añadido, como no publicado.

**Extensiones**

- 2a. Ningún Componente de la Vista tiene Contenido: el Sistema lo presenta. Fin, sin cambios (un Componente vacío se rellena con [`editarContenido()`](/RUP/02-detalle-casos-uso/editarContenido/README.md)).
- 6a. Falta un dato, o el Contenido original ya tiene traducción en ese Idioma: el Sistema presenta mensaje de rechazo. Fin, no se añade.
- 3a, 5a. El Editor solicita cancelar. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `Componente "1" -- "*" Contenido : contiene`: el Componente pasa a tener un Contenido más.
- `Componente ..> Tipo de componente`: el tipo decide qué datos se piden.
- `Contenido "*" -- "1" Idioma : está en`.
- `Contenido "*" -- "0..1" Contenido : traduce a`: la traducción queda unida a su original.
- `Contenido "1" -- "1..*" Versión : tiene`: añadir deja la primera Versión, no publicada.
- `Editor --> Contenido : cambia`.

## Notas

- **No se parte de cero:** el Componente ya existe y ya tiene Contenido; se le añade uno más. Ejemplos: añadir otro grado al Componente de grados de Másteres, o un párrafo más de información a la descripción de un programa.
- **Componente vacío:** el hueco que deja el Administrador al crear un Componente (por ejemplo, un banner) no se añade, se rellena: es [`editarContenido()`](/RUP/02-detalle-casos-uso/editarContenido/README.md).
- **Lo contrario:** [`eliminarContenido()`](/RUP/02-detalle-casos-uso/eliminarContenido/README.md) quita uno de los Contenidos de un Componente. Lo hace solo el Administrador.
- **Componente compartido:** el Contenido añadido es para todas las Vistas que usan el Componente; por eso el Sistema las presenta.
- Sustituye a `crearContenido()`.

## Referencias

- [Diagrama de contexto del Editor](/modelosUML/00-modelo-del-dominio/editor.puml): `VISTA_ABIERTO --> VISTA_ABIERTO : añadirContenido()`
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Editor -- anadirContenido`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
