<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > devolverVersionAEdicion()

> |[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
> |-|-|-|-|-|-|-|

<div align=center>

|![Especificación devolverVersionAEdicion](./devolverVersionAEdicion.svg)|
|-|
|<div align=right><sup>Código fuente: [devolverVersionAEdicion.puml](./devolverVersionAEdicion.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Devolver al `Editor` la `Versión` en revisión de la `Vista` abierta, para que siga cambiando el `Contenido`|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|

</div>

**Punto de partida**: la `Versión` llega a revisión con [`enviarVersionARevision()`](/RUP/02-detalle-casos-uso/enviarVersionARevision/README.md). El comentario para el `Editor` es opcional.

## Referencias

- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/casosDeUso.puml) -- `devolverVersionAEdicion -- Administrador`; su cabecera sitúa este caso de uso en `VISTA_ABIERTO`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml) -- `Vista "1" --> "1..*" Versión : tiene`; atributos de `Versión`: estado, número de versión, fecha, descripción de los cambios
- Pendiente en el [diagrama de contexto](/modelosUML/00-modelo-del-dominio/iteracionFinal.puml) -- `VISTA_ABIERTO --> VISTA_ABIERTO : devolverVersionAEdicion()`
- Pendiente en el [diagrama de estados de Versión](/modelosUML/00-modelo-del-dominio/diagramaEstadosVersion.puml) -- estado *En revisión* y transición `EnRevision --> NoPublicado : el Administrador la devuelve`
