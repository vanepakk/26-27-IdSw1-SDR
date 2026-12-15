
<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > abrirDirectorio()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/visitante.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación abrirDirectorio](./abrirDirectorio.svg)|
|-|
|<div align=right><sup>Código fuente: [abrirDirectorio.puml](./abrirDirectorio.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Visitante`, `Editor` (`Administrador` por especialización)|
|**Objetivo**|Abrir un `Directorio` y consultar los `Subdirectorios` y `Vistas` accesibles|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Precondición**|`DIRECTORIOS_ABIERTO`, con al menos un Directorio accesible|
|**Garantía de éxito**|Directorio seleccionado abierto en `DIRECTORIO_ABIERTO`, con sus contenidos disponibles|
|**Garantía mínima**|La estructura y los contenidos del Directorio permanecen sin modificaciones|

</div>

## Escenario

**Escenario principal**

1. El Visitante o el Editor selecciona un Directorio y solicita abrirlo.
2. El Sistema presenta el Directorio seleccionado, mostrando su nombre y ubicación.
3. El Sistema presenta los Subdirectorios del Directorio y las Vistas accesibles según el actor.
4. El Sistema permite solicitar abrirSubdirectorio() y abrirVista() cuando existen elementos disponibles.
5. El Sistema permite solicitar abrirDirectorioRaiz() para regresar al Directorio raíz.

**Extensiones**

- 3a. El Directorio no contiene elementos accesibles: el Sistema informa de que no existen contenidos disponibles y mantiene abierto el Directorio.
- 4a. No existen Subdirectorios disponibles: el Sistema no ofrece su apertura.
- 4b. No existen Vistas accesibles: el Sistema no ofrece su apertura.

## Trazabilidad con el modelo del dominio

- `Directorio "1" -- "*" Subdirectorio : contiene` (composición).
- `Subdirectorio "*" -- "*" Vista : muestra`: permite acceder a las Vistas asociadas a los Subdirectorios.

## Notas de diseño

- El Visitante únicamente accede a los contenidos públicos.
- El Editor accede a los contenidos según sus permisos dentro del gestor.
- La apertura de un Directorio no modifica su estructura ni sus contenidos.

## Referencias

- [Diagrama de contexto del Visitante](/modelosUML/00-modelo-del-dominio/visitante.puml) y [Diagrama de contexto del Editor](/modelosUML/00-modelo-del-dominio/editor.puml): `DIRECTORIOS_ABIERTO --> DIRECTORIO_ABIERTO : abrirDirectorio()`
- [Diagrama de actores y casos de uso](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Visitante -- abrirDirectorio`, `Editor -- abrirDirectorio`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
