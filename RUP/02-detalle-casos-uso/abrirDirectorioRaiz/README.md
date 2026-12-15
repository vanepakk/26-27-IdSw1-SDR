
<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > abrirDirectorioRaiz()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/visitante.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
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
|**Actor**|`Visitante`, `Editor` (`Administrador` por especialización)|
|**Objetivo**|Abrir el Directorio raíz y consultar los `Directorios` asociados a los `Países`|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Precondición**|`DIRECTORIOS_ABIERTO`|
|**Garantía de éxito**|Directorio raíz abierto, con los Directorios disponibles para su selección|
|**Garantía mínima**|La estructura y los contenidos permanecen sin modificaciones|

</div>

## Escenario

**Escenario principal**

1. El Visitante o el Editor solicita abrir el Directorio raíz.
2. El Sistema presenta el Directorio raíz y los Directorios asociados a los Países.
3. El Sistema muestra los nombres de los Directorios disponibles.
4. El Sistema permite seleccionar un Directorio y solicitar abrirDirectorio().
5. El Sistema mantiene disponible la navegación por los Directorios presentados.

**Extensiones**

- No se contemplan extensiones en este caso de uso.

## Trazabilidad con el modelo del dominio

- `País`: establece el contexto territorial de los Directorios.
- `Directorio`: organiza la estructura de navegación.

## Notas de diseño

- El Directorio raíz permite acceder a los Directorios disponibles.
- La apertura del Directorio raíz no modifica la estructura ni los contenidos del Sistema.
- El caso de uso mantiene el estado `DIRECTORIOS_ABIERTO`.

## Referencias

- [Diagrama de contexto del Visitante](/modelosUML/00-modelo-del-dominio/visitante.puml) y [Diagrama de contexto del Editor](/modelosUML/00-modelo-del-dominio/editor.puml): `DIRECTORIOS_ABIERTO --> DIRECTORIOS_ABIERTO : abrirDirectorioRaiz()`
- [Diagrama de actores y casos de uso](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Visitante -- abrirDirectorioRaiz`, `Editor -- abrirDirectorioRaiz`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
