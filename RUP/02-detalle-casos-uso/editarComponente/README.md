<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > editarComponente()

> |[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
> |-|-|-|-|-|-|-|

<div align=center>

|![Especificación editarComponente](./editarComponente.svg)|
|-|
|<div align=right><sup>Código fuente: [editarComponente.puml](./editarComponente.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Cambiar la denominación y el orden de visualización de un `Componente` de la `Vista`, sin publicarlo|
|**Tipo**|Primario, esencial; extiende a [`editarVista()`](/RUP/02-detalle-casos-uso/editarVista/README.md)|
|**Nivel**|Objetivo de usuario|

</div>

**Extensión de [`editarVista()`](/RUP/02-detalle-casos-uso/editarVista/README.md)** (`editarComponente ..> editarVista : <<extend>>`): se ofrece mientras el `Administrador` edita la `Vista`, y en el diagrama de contexto es, como `editarVista()`, una autotransición de `VISTA_ABIERTO`. `editarVista()` está completo sin esta extensión.

**Componente compartido**: un `Componente` puede formar parte de varias `Vista`; el cambio se aplica en todas, por eso el Sistema muestra cuáles lo comparten antes de guardar.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml) -- `VISTA_ABIERTO --> VISTA_ABIERTO : editarComponente()`
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/casosDeUso.puml) -- `editarComponente ..> editarVista : <<extend>>`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml) -- `Administrador --> Componente : edita`; `Vista "*" --> "*" Componente : se compone de`
- [Flujo de publicación de contenido](/modelosUML/00-modelo-del-dominio/publicacionContenido.puml) -- "Administrador edita el Componente" y "el cambio también aplica en las otras Vistas que comparten el Componente"
- [Diagrama de estados de Versión](/modelosUML/00-modelo-del-dominio/diagramaEstadosVersion.puml) -- `[*] --> NoPublicado : el Administrador edita el Componente`
