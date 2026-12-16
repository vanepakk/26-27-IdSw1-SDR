<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > eliminarContenido()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación eliminarContenido](./eliminarContenido.svg)|
|-|
|<div align=right><sup>Código fuente: [eliminarContenido.puml](./eliminarContenido.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Quitar de un `Componente` uno de sus `Contenido`, con su historial: lo contrario de `añadirContenido()`|
|**Tipo**|Primario|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Contenido y versiones|
|**Precondición**|`VISTA_ABIERTO`, y algún `Componente` de la `Vista` tiene `Contenido`|
|**Garantía de éxito**|El `Contenido` y sus `Versión` desaparecen; el resto del `Componente` no cambia. Si es un original, desaparecen también sus traducciones; si es una traducción, solo ella. Si era el último, el `Componente` queda vacío, como hueco por rellenar|
|**Garantía mínima**|Si no hay Contenido o se cancela, no cambia nada y se vuelve a `VISTA_ABIERTO`|
|**Origen**|[Minuta de la sesión 3](/docs/minutas/sesion03.md)|

</div>

## Escenario

**Escenario principal**

1. El Administrador solicita eliminar Contenido.
2. El Sistema presenta los Componentes de la Vista con su tipo y el Contenido que tienen, por Idioma, y las Vistas que comparten cada Componente.
3. El Administrador selecciona un Contenido.
4. El Sistema presenta el Contenido, su estado, sus traducciones y los Países afectados, advierte de que se pierde su historial, y permite solicitar confirmar o cancelar.
5. El Administrador solicita confirmar.
6. El Sistema presenta el Componente sin ese Contenido.

**Extensiones**

- 2a. Ningún Componente de la Vista tiene Contenido: el Sistema lo presenta. Fin, sin cambios.
- 3a, 5a. El Administrador solicita cancelar. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `Administrador --> Contenido : elimina`.
- `Componente "1" -- "*" Contenido : contiene`: el Componente pasa a tener un Contenido menos.
- `Contenido "*" -- "0..1" Contenido : traduce a`: al eliminar un original se eliminan sus traducciones.
- `Contenido "1" -- "1..*" Versión : tiene`: el historial se pierde.

## Notas

- **Lo contrario:** [`añadirContenido()`](/RUP/02-detalle-casos-uso/añadirContenido/README.md) pone un Contenido más en un Componente; este caso de uso quita uno. Ejemplo: quitar del Componente de grados un grado que ya no se oferta.
- **Componente compartido:** el Contenido desaparece de todas las Vistas que usan el Componente.
- Para quitar el Componente entero de la Vista está [`desvincularComponente()`](/RUP/02-detalle-casos-uso/desvincularComponente/README.md); para borrarlo, [`eliminarComponente()`](/RUP/02-detalle-casos-uso/eliminarComponente/README.md).
- **Requisito no funcional:** no se puede deshacer. Para retirarlo de la web sin perderlo está [`despublicarContenido()`](/RUP/02-detalle-casos-uso/despublicarContenido/README.md).

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml): `VISTA_ABIERTO --> VISTA_ABIERTO : eliminarContenido()`
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Administrador -- eliminarContenido`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
