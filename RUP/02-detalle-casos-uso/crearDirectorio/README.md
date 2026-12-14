<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > crearDirectorio()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación crearDirectorio](./crearDirectorio.svg)|
|-|
|<div align=right><sup>Código fuente: [crearDirectorio.puml](./crearDirectorio.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Dar de alta en el Directorio raíz (funiber.org) el `Directorio` de un `País`, con su idioma por defecto|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Estructura|
|**Precondición**|`PAISES_ABIERTO`: lista de Directorios del Directorio raíz abierta|
|**Garantía de éxito**|Existen el Directorio y su País con su idioma por defecto; se abre el Directorio nuevo (`DIRECTORIOS_ABIERTO`), sin Subdirectorios ni Vistas|
|**Garantía mínima**|Si falta un dato o está repetido no se crea nada y se vuelve a `PAISES_ABIERTO`|

</div>

## Escenario

**Escenario principal**

1. El Administrador solicita crear Directorio.
2. El Sistema presenta los Países que ya tienen Directorio y presenta solicitud de País, idioma por defecto, nombre y ruta del Directorio.
3. El Administrador introduce País, idioma por defecto, nombre y ruta y solicita crear.
4. El Sistema presenta el Directorio nuevo, sin Subdirectorios ni Vistas.

**Extensiones**

- 3a. Falta un dato, el País ya tiene Directorio o la ruta ya se usa en el Directorio raíz: el Sistema presenta mensaje de rechazo. Fin, no se crea.

## Trazabilidad con el modelo del dominio

- `País "1" -- "1" Directorio : corresponde a`: crear el Directorio da de alta su País; un País no puede tener dos Directorios.
- `País { idioma, denominación }`: idioma por defecto del País.
- `Directorio { nombre, ruta }`, `Directorio raíz "1" -- "1..*" Directorio : contiene`.
- `Administrador "1" --> "*" Directorio : crea`.

## Notas de diseño

- El alta del País y de su idioma por defecto se hace en este caso de uso, porque Directorio y País son uno a uno.
- El Directorio se crea sin Vista principal; las Vistas se crean después desde el Directorio con `crearVista()`.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml): `PAISES_ABIERTO --> DIRECTORIOS_ABIERTO : crearDirectorio()`
- [Diagrama de actores y casos de uso](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Administrador -- crearDirectorio`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
