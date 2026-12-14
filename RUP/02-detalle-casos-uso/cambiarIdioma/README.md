<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > cambiarIdioma()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/visitante.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación cambiarIdioma](./cambiarIdioma.svg)|
|-|
|<div align=right><sup>Código fuente: [cambiarIdioma.puml](./cambiarIdioma.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|Visitante|
|**Objetivo**|Cambiar de idioma pasando al `Directorio` del `País` correspondiente al idioma seleccionado|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|

</div>

Dado que `idioma` es un atributo de `País` y cada `País` corresponde a un `Directorio` (`País 1 -- 1 Directorio`), cambiar de idioma implica pasar al `Directorio` de otro `País`. En el diagrama de contexto del Visitante es una autotransición de `DIRECTORIOS_ABIERTO`.

## Referencias

- [Diagrama de contexto del Visitante](/modelosUML/00-modelo-del-dominio/visitante.puml) — `DIRECTORIOS_ABIERTO --> DIRECTORIOS_ABIERTO : cambiarIdioma()`
- [Diagrama de contexto general](/modelosUML/00-modelo-del-dominio/iteracionFinal.puml) — `DIRECTORIOS_ABIERTO --> DIRECTORIOS_ABIERTO : cambiarIdioma()`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml) — `País "1" -- "1" Directorio : corresponde a`; atributos de `País`: idioma, denominación