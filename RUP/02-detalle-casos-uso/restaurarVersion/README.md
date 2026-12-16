<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > restaurarVersion()

> |[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
> |-|-|-|-|-|-|-|

<div align=center>

|![Especificación restaurarVersion](./restaurarVersion.svg)|
|-|
|<div align=right><sup>Código fuente: [restaurarVersion.puml](./restaurarVersion.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Volver a publicar una `Versión` anterior de un `Contenido`; la `Versión` publicada hasta ese momento pasa a no publicada|
|**Tipo**|Primario, esencial; extiende a [`abrirVersiones()`](/RUP/02-detalle-casos-uso/abrirVersiones/README.md)|
|**Nivel**|Objetivo de usuario|
|**Precondición**|`VERSIONES_ABIERTO` de un `Contenido` en un `Idioma`|
|**Garantía de éxito**|La `Versión` elegida queda publicada y la publicada hasta entonces de ese `Contenido`, no publicada|
|**Garantía mínima**|Si la Versión ya está publicada o se cancela, no cambia nada|
|**Origen**|[Minuta de la sesión 2](/docs/minutas/sesion02.md) §5: «el gestor puede volver a versiones anteriores»|

</div>

**Extensión de `abrirVersiones()`** (`abrirVersiones <.. restaurarVersion : <<extend>>`, condición: rol = Administrador): solo se puede invocar desde el listado de Versiones que abre `abrirVersiones()`, y solo el `Administrador` lo ve. `abrirVersiones()` está completo sin esta extensión: el `Editor` consulta el historial y no restaura.

## Escenario

**Escenario principal**

1. El Administrador solicita restaurar una Versión del listado.
2. El Sistema presenta la Versión, la Versión publicada actual de ese Contenido y los Países afectados, y permite solicitar confirmar o cancelar.
3. El Administrador solicita confirmar.
4. El Sistema presenta el listado con la Versión restaurada como publicada.

**Extensiones**

- 2a. La Versión ya está publicada: el Sistema lo presenta. Fin, sin cambios.
- 3a. El Administrador solicita cancelar. Fin, sin cambios.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml) -- `VERSIONES_ABIERTO --> VERSIONES_ABIERTO : restaurarVersion()`
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/segundaPropuesta.puml) -- `abrirVersiones <.. restaurarVersion : <<extend>>` (condición: rol = Administrador)
- [Diagrama de estados de Versión](/modelosUML/00-modelo-del-dominio/diagramaEstadosVersion.puml) -- `NoPublicado --> Publicado : se restaura` y `Publicado --> NoPublicado : se publica una versión más nueva`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml) -- `Contenido "1" --> "1..*" Versión : tiene`
