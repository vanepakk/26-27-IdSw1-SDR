<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > vincularIdioma()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación vincularIdioma](./vincularIdioma.svg)|
|-|
|<div align=right><sup>Código fuente: [vincularIdioma.puml](./vincularIdioma.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Hacer que un `País` pueda ofrecer otro `Idioma`, además del suyo por defecto|
|**Tipo**|Primario|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Estructura|
|**Precondición**|`DIRECTORIOS_ABIERTO`: abierto el `Directorio` del `País` al que se añade el `Idioma`|
|**Garantía de éxito**|El `País` puede ofrecer ese `Idioma`. Cada página lo ofrece solo cuando su traducción está completa|
|**Garantía mínima**|Si no quedan Idiomas por vincular o se cancela, no cambia nada y se vuelve a `DIRECTORIOS_ABIERTO`|
|**Origen**|[Minuta de la sesión 2](/docs/minutas/sesion02.md) §5 y [Minuta de la sesión 3](/docs/minutas/sesion03.md)|

</div>

## Escenario

**Escenario principal**

1. El Administrador solicita vincular Idioma.
2. El Sistema presenta el Idioma por defecto del País, los que ya ofrece y los que se pueden vincular, y permite solicitar vincular.
3. El Administrador selecciona un Idioma y solicita vincular.
4. El Sistema presenta los Idiomas del País actualizados.

**Extensiones**

- 2a. No quedan Idiomas por vincular: el Sistema lo presenta. Fin, sin cambios.
- 3a. El Administrador solicita cancelar. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `País "*" -- "*" Idioma : ofrece además`.
- `País "*" -- "1" Idioma : tiene por defecto`.
- `País "1" -- "1" Directorio : corresponde a`: por eso se hace desde el Directorio del País.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml): `DIRECTORIOS_ABIERTO --> DIRECTORIOS_ABIERTO : vincularIdioma()`
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `vincularIdioma -- Administrador`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
