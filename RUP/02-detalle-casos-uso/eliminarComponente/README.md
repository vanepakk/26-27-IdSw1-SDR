<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > eliminarComponente()

> |[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
> |-|-|-|-|-|-|-|

<div align=center>

|![Especificación eliminarComponente](./eliminarComponente.svg)|
|-|
|<div align=right><sup>Código fuente: [eliminarComponente.puml](./eliminarComponente.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Quitar un `Componente` de la `Vista` abierta, previa confirmación; si el `Componente` está en otras `Vista`, el `Administrador` elige quitarlo solo de esta o de todas|
|**Tipo**|Primario, esencial; extiende a [`editarVista()`](/RUP/02-detalle-casos-uso/editarVista/README.md)|
|**Nivel**|Objetivo de usuario|

</div>

**Extensión de [`editarVista()`](/RUP/02-detalle-casos-uso/editarVista/README.md)** (`eliminarComponente ..> editarVista : <<extend>>`): se ofrece mientras el `Administrador` edita la `Vista`, y en el diagrama de contexto es, como `editarVista()`, una autotransición de `VISTA_ABIERTO`. `editarVista()` está completo sin esta extensión.

**Componente compartido**: por defecto se quita solo de la `Vista` abierta. Si el `Componente` también forma parte de otras `Vista` (`Vista "*" --> "*" Componente`), el Sistema avisa de cuáles son y el `Administrador` elige entre quitarlo solo de esta, de todas las vinculadas o cancelar.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml) -- `VISTA_ABIERTO --> VISTA_ABIERTO : eliminarComponente()`
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/casosDeUso.puml) -- `eliminarComponente ..> editarVista : <<extend>>`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml) -- `Vista "*" --> "*" Componente : se compone de`
