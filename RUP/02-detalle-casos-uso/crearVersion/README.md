<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > crearVersion()

> |[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/editor.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
> |-|-|-|-|-|-|-|

<div align=center>

|![Especificación crearVersion](./crearVersion.svg)|
|-|
|<div align=right><sup>Código fuente: [crearVersion.puml](./crearVersion.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Editor`, a través de [`editarContenido()`](/RUP/02-detalle-casos-uso/editarContenido/README.md)|
|**Objetivo**|Dejar una `Versión` nueva, no publicada, en el historial de la `Vista` cada vez que se cambia su `Contenido`|
|**Tipo**|Incluido en `editarContenido()`|
|**Nivel**|Subfunción|

</div>

**Caso de uso incluido** (`editarContenido ..> crearVersion : <<include>>`): no se invoca por sí solo, por eso no tiene transición propia en el diagrama de contexto. Empieza y termina dentro de `editarContenido()`, que es su entrada y su salida en la especificación.

## Referencias

- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/casosDeUso.puml) -- `editarContenido ..> crearVersion : <<include>>`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml) -- `Vista "1" --> "1..*" Versión : tiene`; atributos de `Versión`: estado, número de versión, fecha, descripción de los cambios
- [Diagrama de estados de Versión](/modelosUML/00-modelo-del-dominio/diagramaEstadosVersion.puml) -- `[*] --> NoPublicado : el Editor cambia el Contenido`
- [Flujo de adaptación de la oferta académica por país](/modelosUML/00-modelo-del-dominio/adaptaci%C3%B3nOfertaAcad%C3%A9micaPorPa%C3%ADs.puml) -- "Registrar nueva Versión con estado no publicado"
