<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > abrirDirectorioRaiz()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/ultimaIteracion.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación abrirDirectorioRaiz](./abrirDirectorioRaiz.svg)|
|-|
|<div align=right><sup>Código fuente: [abrirDirectorioRaiz.puml](./abrirDirectorioRaiz.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Visitante`, `Editor`, `Administrador`|
|**Objetivo**|Ver la lista de `País` (Directorios) del `Directorio raíz`|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Precondición**|`DIRECTORIOS_ABIERTO`; el Editor y el Administrador, también `PAIS_ABIERTO` o `VISTA_ABIERTO`|
|**Garantía de éxito**|Se abre `PAISES_ABIERTO`|
|**Garantía mínima**|No aplica|
|**Origen**|[Minuta de la sesión 2](/docs/minutas/sesion02.md) §5, estructura de directorios|

</div>

## Escenario

**Escenario principal**

1. El actor solicita abrir el Directorio raíz.
2. El Sistema presenta los Directorios de los Países; al Editor y al Administrador, también las Vistas del Directorio raíz.

**Extensiones**

- Sin extensiones.

## Trazabilidad con el modelo del dominio

- `Directorio raíz "1" -- "1..*" Directorio : contiene`.
- `Directorio raíz "0..1" -- "*" Vista : tiene como base`.

## Referencias

- [Diagrama de contexto general](/modelosUML/00-modelo-del-dominio/iteracionFinal.puml): `PAIS_ABIERTO`, `DIRECTORIOS_ABIERTO` y `VISTA_ABIERTO --> PAISES_ABIERTO : abrirDirectorioRaiz()`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
