<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > rellenarFormulario()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/visitante.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación rellenarFormulario](./rellenarFormulario.svg)|
|-|
|<div align=right><sup>Código fuente: [rellenarFormulario.puml](./rellenarFormulario.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|Visitante|
|**Objetivo**|Cumplimentar y enviar un `Formulario de información` integrado en un `Componente` de tipo `formulario` de la `Vista` actual|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|

</div>

El formulario es un `Componente` de la `Vista` (`Tipo de componente`: `formulario`), por lo que el Visitante lo rellena sin salir de ella. En el diagrama de contexto del Visitante es una autotransición de `VISTA_ABIERTO`.

## Referencias

- [Diagrama de contexto del Visitante](/modelosUML/00-modelo-del-dominio/visitante.puml) — `VISTA_ABIERTO --> VISTA_ABIERTO : rellenarFormulario()`
- [Diagrama de contexto general](/modelosUML/00-modelo-del-dominio/iteracionFinal.puml) — `VISTA_ABIERTO --> VISTA_ABIERTO : rellenarFormulario()`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml) — `Usuario --> Formulario de información : rellena`; atributos de `Formulario de información`: nombre de contacto, correo electrónico, consulta, fecha de solicitud, teléfono de contacto; `Componente` con `Tipo de componente`: `formulario`