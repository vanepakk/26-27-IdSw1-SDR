<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > abrirDirectorio()

|[🏠️](/README.md)|[DdC](/RUP/01-actores-casos-uso/contexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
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
|**Actor**|`Visitante`, `Editor`, `Administrador`|
|**Objetivo**|Entrar en el `Directorio` de un `País`|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Precondición**|`PAISES_ABIERTO`|
|**Garantía de éxito**|Se abre el Directorio (`DIRECTORIOS_ABIERTO`)|
|**Garantía mínima**|Si se cancela, se sigue en `PAISES_ABIERTO`|
|**Origen**|[Minuta de la sesión 2](/docs/minutas/sesion02.md) §5, estructura de directorios|

</div>

## Escenario

**Escenario principal**

1. El actor solicita abrir Directorio.
2. El Sistema presenta los Directorios de los Países.
3. El actor introduce un Directorio.
4. El Sistema presenta el Directorio con sus Subdirectorios: al Visitante, el Contenido publicado de su vista principal, en el Idioma por defecto del País; al Editor y al Administrador, sus Vistas.

**Extensiones**

- 3a. El actor solicita cancelar. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `Directorio raíz "1" -- "1..*" Directorio : contiene`.
- `País "1" -- "1" Directorio : corresponde a`.

## Notas

- **El Visitante no ve la Vista:** ve el Contenido publicado de la vista principal del Directorio, no la Vista.
- Desde `VISTA_ABIERTO` (solo Editor y Administrador), `abrirDirectorio()` vuelve al Directorio de la Vista abierta, sin introducir Directorio.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/01-casos-de-uso/contexto/administrador.puml): `PAISES_ABIERTO --> DIRECTORIOS_ABIERTO : abrirDirectorio()`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
