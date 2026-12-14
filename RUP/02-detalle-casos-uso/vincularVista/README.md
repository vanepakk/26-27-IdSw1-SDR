<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > vincularVista()

> |[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/ultimaIteracion.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
> |-|-|-|-|-|-|-|

<div align=center>

|![Especificación vincularVista](./vincularVista.svg)|
|-|
|<div align=right><sup>Código fuente: [vincularVista.puml](./vincularVista.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Vincular una `Vista` ya existente a un `Subdirectorio` del `Directorio` abierto, para que el `Subdirectorio` la muestre|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|

</div>

## Referencias

- [Diagrama de contexto general (iteración final)](/modelosUML/00-modelo-del-dominio/iteracionFinal.puml) -- `DIRECTORIOS_ABIERTO --> DIRECTORIOS_ABIERTO : vincularVista()`
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/casosDeUso.puml) -- `vincularVista -- Administrador`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioTranscripcion.puml) -- `Subdirectorio "*" --> "*" Vista : muestra` (relación muchos a muchos: la `Vista` existe antes y puede mostrarse en varios `Subdirectorio`)
- [Flujo de adaptación de la oferta académica por país](/modelosUML/00-modelo-del-dominio/adaptaci%C3%B3nOfertaAcad%C3%A9micaPorPa%C3%ADs.puml) -- paso "Asociar Vista al Subdirectorio"
