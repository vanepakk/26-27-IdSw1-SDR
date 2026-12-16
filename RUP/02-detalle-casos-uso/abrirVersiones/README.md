<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > abrirVersiones()

> |[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/editor.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
> |-|-|-|-|-|-|-|

<div align=center>

|![Especificación abrirVersiones](./abrirVersiones.svg)|
|-|
|<div align=right><sup>Código fuente: [abrirVersiones.puml](./abrirVersiones.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Editor` (lo hereda `Administrador`)|
|**Objetivo**|Consultar el historial de `Versión` de un `Contenido` de la `Vista`, en un `Idioma`|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Precondición**|`VISTA_ABIERTO`, y la `Vista` tiene algún `Contenido`|
|**Garantía de éxito**|Se presenta el historial de `Versión` del `Contenido` elegido, en un `Idioma` (`VERSIONES_ABIERTO`)|
|**Garantía mínima**|No cambia nada: es una consulta|
|**Origen**|[Minuta de la sesión 2](/docs/minutas/sesion02.md) §5, historial de versiones; [Minuta de la sesión 3](/docs/minutas/sesion03.md)|

</div>

**Punto de extensión `restaurarVersion()`**: en el listado de Versiones, solo el `Administrador` puede solicitar restaurar una `Versión` (`abrirVersiones <.. restaurarVersion : <<extend>>`, condición: rol = Administrador). Esa acción es su propio caso de uso, que se inicia desde `VERSIONES_ABIERTO`; aquí solo aparece como la opción que el Sistema ofrece al `Administrador`.

## Escenario

**Escenario principal**

1. El Editor selecciona un Contenido y un Idioma, y solicita abrir Versiones.
2. El Sistema presenta el listado de Versiones de ese Contenido en ese Idioma, con número, fecha, estado y descripción de los cambios; al Administrador le permite solicitar restaurar Versión.

**Extensiones**

- Sin extensiones.

## Referencias

- [Diagrama de contexto del Editor](/modelosUML/00-modelo-del-dominio/editor.puml) y [del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml) -- `VISTA_ABIERTO --> VERSIONES_ABIERTO : abrirVersiones()`; desde ahí, `VERSIONES_ABIERTO --> VERSIONES_ABIERTO : restaurarVersion()` (solo Administrador) y `VERSIONES_ABIERTO --> VISTA_ABIERTO : abrirVista()`
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/segundaPropuesta.puml) -- `Editor -- abrirVersiones` y `abrirVersiones <.. restaurarVersion : <<extend>>`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml) -- `Contenido "1" --> "1..*" Versión : tiene` (desde la sesión 3, solo el Contenido tiene versiones); atributos de `Versión`: estado, número de versión, fecha, descripción de los cambios
- [Diagrama de estados de Versión](/modelosUML/00-modelo-del-dominio/diagramaEstadosVersion.puml) -- estados que muestra el listado (publicado / no publicado)
