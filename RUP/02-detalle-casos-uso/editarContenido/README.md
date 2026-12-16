<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > editarContenido()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/editor.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación editarContenido](./editarContenido.svg)|
|-|
|<div align=right><sup>Código fuente: [editarContenido.puml](./editarContenido.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Editor` (lo hereda el `Administrador`)|
|**Objetivo**|Cambiar los datos de un `Contenido` en un `Idioma` (texto, imagen, enlace...), o rellenar el hueco de un `Componente` vacío, sin publicarlo|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Contenido y versiones|
|**Precondición**|`VISTA_ABIERTO`, y la `Vista` tiene algún `Componente`|
|**Garantía de éxito**|Hay una `Versión` nueva no publicada; si era un hueco, el `Componente` tiene ya su `Contenido`. En la web sigue lo publicado|
|**Garantía mínima**|Si falta un dato o se cancela, no se guarda nada y se vuelve a `VISTA_ABIERTO`|
|**Origen**|[Minuta de la sesión 2](/docs/minutas/sesion02.md) §5 (el Editor cambia el contenido) y [Minuta de la sesión 3](/docs/minutas/sesion03.md)|

</div>

## Escenario

**Escenario principal**

1. El Editor solicita editar Contenido.
2. El Sistema presenta los Componentes de la Vista con su tipo y su Contenido, por Idioma, y los Componentes vacíos como hueco por rellenar.
3. El Editor selecciona un Contenido, o un hueco, y un Idioma.
4. El Sistema presenta los datos del Contenido según el tipo de Componente (texto, imagen, enlace, grado...) (vacíos si es un hueco) y las Vistas y Países a los que llegará el cambio, y permite solicitar guardar.
5. El Editor introduce los cambios y solicita guardar.
6. El Sistema presenta el Componente con el Contenido cambiado, en una Versión nueva no publicada.

**Extensiones**

- 2a. La Vista no tiene Componentes: el Sistema lo presenta. Fin, sin cambios.
- 6a. Falta un dato que pide el tipo de Componente: el Sistema presenta mensaje de rechazo. Fin, no se guarda.
- 3a, 5a. El Editor solicita cancelar. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `Editor --> Contenido : cambia`.
- `Componente ..> Tipo de componente`: el tipo decide qué datos tiene el Contenido (no solo título y texto: también imagen, enlace...).
- `Componente "1" -- "*" Contenido : contiene`: un Componente vacío es un hueco; al rellenarlo pasa a tener Contenido.
- `Contenido "1" -- "1..*" Versión : tiene`: cada cambio guardado es una Versión nueva.
- `Contenido "*" -- "1" Idioma : está en`.

## Notas

- **Hueco del Administrador:** el Administrador crea el Componente (por ejemplo, un banner) con [`crearComponente()`](/RUP/02-detalle-casos-uso/crearComponente/README.md) y lo deja vacío; el Editor lo rellena aquí con la imagen, el texto y el enlace.
- **Editar frente a añadir:** editar cambia lo que ya hay (o rellena el hueco); [`añadirContenido()`](/RUP/02-detalle-casos-uso/añadirContenido/README.md) pone un Contenido más en un Componente que ya tiene.
- **Componente compartido:** el cambio llega a todas las Vistas y Países que usan el Componente.
- Para cambiarlo solo en un País: el Administrador le prepara antes una Vista propia, desvincula de ella el Componente compartido ([`desvincularComponente()`](/RUP/02-detalle-casos-uso/desvincularComponente/README.md)) y crea uno propio.

## Referencias

- [Diagrama de contexto del Editor](/modelosUML/00-modelo-del-dominio/editor.puml): `VISTA_ABIERTO --> VISTA_ABIERTO : editarContenido()`
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Editor -- editarContenido`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
- [Flujo de publicación de contenido](/modelosUML/00-modelo-del-dominio/publicacionContenido.puml)
