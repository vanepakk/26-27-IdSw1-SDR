<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > crearSubdirectorio()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación crearSubdirectorio](./crearSubdirectorio.svg)|
|-|
|<div align=right><sup>Código fuente: [crearSubdirectorio.puml](./crearSubdirectorio.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Añadir un apartado interno (por ejemplo, másteres por área) al `Directorio` de un `País`|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Estructura|
|**Precondición**|`DIRECTORIOS_ABIERTO`: un Directorio abierto|
|**Garantía de éxito**|El Directorio tiene un Subdirectorio más, sin Vistas vinculadas|
|**Garantía mínima**|Si falta un dato o está repetido, el Directorio no cambia|

</div>

## Escenario

**Escenario principal**

1. El Administrador solicita crear Subdirectorio.
2. El Sistema presenta el Directorio y sus Subdirectorios actuales y presenta solicitud de nombre y ruta del Subdirectorio.
3. El Administrador introduce nombre y ruta y solicita crear.
4. El Sistema presenta el Directorio con el Subdirectorio nuevo, sin Vistas vinculadas.

**Extensiones**

- 3a. Falta un dato, o el nombre o la ruta ya se usan en ese Directorio: el Sistema presenta mensaje de rechazo. Fin, no se crea.

## Trazabilidad con el modelo del dominio

- `Directorio "1" -- "*" Subdirectorio : contiene`, `Subdirectorio { nombre, ruta }`.
- `Administrador --> "*" Subdirectorio : crea`.
- `Subdirectorio "*" -- "*" Vista : muestra`: las Vistas se vinculan después con `vincularVista()`.

## Notas de diseño

- El Subdirectorio pertenece a un solo Directorio, es decir, a un País: así el contenido que se muestra puede variar según el país.
- Se entra y se sale por `DIRECTORIOS_ABIERTO`, también en la rama de rechazo.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml): `DIRECTORIOS_ABIERTO --> DIRECTORIOS_ABIERTO : crearSubdirectorio()`
- [Diagrama de actores y casos de uso](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Administrador -- crearSubdirectorio`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
