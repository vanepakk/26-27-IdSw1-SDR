
<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > enviarVersionARevision()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/editor.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación enviarVersionARevision](./enviarVersionARevision.svg)|
|-|
|<div align=right><sup>Código fuente: [enviarVersionARevision.puml](./enviarVersionARevision.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Editor` (`Administrador` por especialización)|
|**Objetivo**|Enviar una `Versión` de la `Vista` abierta a revisión para su posterior evaluación por el `Administrador`|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Precondición**|`VISTA_ABIERTO`, con una Versión en edición|
|**Garantía de éxito**|La Versión cambia a estado de revisión y queda disponible para el Administrador|
|**Garantía mínima**|Si se cancela o se rechaza el envío, la Versión conserva su estado anterior y se sigue en `VISTA_ABIERTO`|

</div>

## Escenario

**Escenario principal**

1. El Editor solicita enviar una Versión de la Vista a revisión.
2. El Sistema presenta el número de versión, fecha, estado y descripción de los cambios.
3. El Sistema solicita confirmación y permite confirmar o cancelar el envío.
4. El Editor confirma el envío de la Versión.
5. El Sistema comprueba que la Versión se encuentra en edición y puede enviarse a revisión.
6. El Sistema cambia el estado de la Versión a revisión y la deja disponible para el Administrador.
7. El Sistema confirma el envío y presenta el estado actualizado de la Versión, manteniendo sin cambios la Vista publicada.

**Extensiones**

- 4a. El Editor cancela el envío: el Sistema conserva la Versión sin cambios. Fin, sigue en `VISTA_ABIERTO`.
- 5a. La Versión no está disponible para revisión: el Sistema presenta el motivo del rechazo y no realiza el envío. Fin, sigue en `VISTA_ABIERTO`.

## Trazabilidad con el modelo del dominio

- `Vista`: elemento sobre el que se gestionan las Versiones.
- `Versión`: elemento cuyo estado cambia al enviarse a revisión.
- `Administrador --|> Editor`: el Administrador hereda las funcionalidades del Editor.

## Notas de diseño

- Únicamente se pueden enviar a revisión las Versiones que se encuentran en edición.
- El envío a revisión no implica la publicación automática de la Versión.
- La Vista publicada permanece sin cambios durante el proceso.
- El caso de uso es una autotransición de `VISTA_ABIERTO`, aunque cambia el estado de la Versión.

## Referencias

- [Diagrama de contexto del Editor](/modelosUML/00-modelo-del-dominio/editor.puml): `VISTA_ABIERTO --> VISTA_ABIERTO : enviarVersionARevision()`
- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml)
- [Diagrama de actores y casos de uso](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Editor -- enviarVersionARevision`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
- [Diagrama de estados de la Versión](/modelosUML/00-modelo-del-dominio/diagramaEstadosVersion.puml)
