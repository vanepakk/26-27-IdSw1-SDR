<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > abrirSubdirectorio()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/ultimaIteracion.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación abrirSubdirectorio](./abrirSubdirectorio.svg)|
|-|
|<div align=right><sup>Código fuente: [abrirSubdirectorio.puml](./abrirSubdirectorio.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Visitante`, `Editor`, `Administrador`|
|**Objetivo**|Entrar en un `Subdirectorio` del `Directorio` abierto: el Visitante ve su `Contenido` publicado; el Editor y el Administrador, las `Vista` que muestra|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Precondición**|`DIRECTORIOS_ABIERTO`|
|**Garantía de éxito**|El Visitante ve el Contenido publicado del Subdirectorio, sin ver la Vista; el Editor y el Administrador ven las Vistas que muestra, para abrirlas|
|**Garantía mínima**|Si se cancela, se sigue en `DIRECTORIOS_ABIERTO` sin cambios|
|**Origen**|[Minuta de la sesión 2](/docs/minutas/sesion02.md) §5, estructura de directorios|

</div>

## Escenario

**Escenario principal**

1. El actor solicita abrir Subdirectorio.
2. El Sistema presenta los Subdirectorios del Directorio.
3. El actor selecciona un Subdirectorio.
4. El Sistema presenta el Subdirectorio: al Visitante, el Contenido publicado, en su Idioma; al Editor y al Administrador, las Vistas que muestra.

**Extensiones**

- 3a. El actor solicita cancelar. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `Directorio "1" -- "*" Subdirectorio : contiene`.
- `Subdirectorio "*" -- "*" Vista : muestra`.

## Notas

- `Subdirectorio` no tiene estado propio en el diagrama de contexto: se recorre sin salir de `DIRECTORIOS_ABIERTO`, por eso es una autotransición.
- **El Visitante no ve la Vista:** la Vista es la plantilla del gestor. Al Visitante se le presenta el Contenido publicado de los Componentes de las Vistas que muestra el Subdirectorio, sin la Vista.

## Referencias

- [Diagrama de contexto general](/modelosUML/00-modelo-del-dominio/iteracionFinal.puml): `DIRECTORIOS_ABIERTO --> DIRECTORIOS_ABIERTO : abrirSubdirectorio()`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
