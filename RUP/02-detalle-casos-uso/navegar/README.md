<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > navegar()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/visitante.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación navegar](./navegar.svg)|
|-|
|<div align=right><sup>Código fuente: [navegar.puml](./navegar.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Visitante`|
|**Objetivo**|Entrar en la web pública de FUNIBER, por la página de inicio o por la URL de un `Directorio` o `Subdirectorio`, y ver su `Contenido` publicado|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Web pública|
|**Precondición**|Ninguna: el Visitante no inicia sesión. Entra desde fuera de la web (pseudoestado inicial del contexto)|
|**Garantía de éxito**|Por la página de inicio, `PAISES_ABIERTO`; por la URL, `DIRECTORIOS_ABIERTO` con el `Directorio` o `Subdirectorio` pedido. Nunca `VISTA_ABIERTO`|
|**Garantía mínima**|No se modifica nada. Si la URL no existe, se presenta la página de inicio (`PAISES_ABIERTO`)|
|**Origen**|[Minuta de la sesión 2](/docs/minutas/sesion02.md) §3: se llega por la página de inicio; [Minuta de la sesión 3](/docs/minutas/sesion03.md): la Vista es una plantilla que se ve dentro del gestor; indicación de la profesora: el Visitante no ve la Vista. La entrada por URL es decisión del equipo|

</div>

## Escenario

**Escenario principal**

1. El Visitante solicita acceder a la web pública de FUNIBER por la URL de un Directorio o Subdirectorio.
2. El Sistema presenta el Directorio o Subdirectorio de la URL y muestra su Contenido publicado, en el Idioma por defecto del País.
3. El Sistema presenta las opciones de navegación (sus Subdirectorios) y permite solicitar `abrirSubdirectorio()`, `abrirDirectorioRaiz()`, `cambiarIdioma()`, `rellenarFormulario()` y `gestionarPreferenciasCookies()`.

**Extensiones**

- 1a. El Visitante entra por la página de inicio: el Sistema presenta la web pública, los Directorios de los Países y el Contenido publicado de la página de inicio, y permite solicitar `abrirDirectorio()` y `gestionarPreferenciasCookies()`. Fin en `PAISES_ABIERTO`.
- 2a. La URL no existe o no tiene Contenido publicado: el Sistema presenta mensaje de página no encontrada y los Directorios de los Países. Fin en `PAISES_ABIERTO`.

## Trazabilidad con el modelo del dominio

- `Directorio raíz "1" -- "1..*" Directorio : contiene` y `Directorio "1" -- "*" Subdirectorio : contiene`: lo que se puede pedir por URL.
- `País "*" -- "1" Idioma : tiene por defecto`: el Idioma en que se presenta al entrar.
- `Usuario --> Publicación : ve`: el Visitante solo ve el Contenido publicado.
- `Vista`: el Visitante no la ve; es la plantilla del gestor.

## Notas

- Parte de la versión de Vanessa. Se quita el estado previo `WEB_NO_ABIERTO`, que no existe en el contexto: el Visitante no inicia sesión y entra desde fuera, por eso la entrada es el pseudoestado inicial.
- No termina solo en `PAISES_ABIERTO`: por la URL se llega directamente a `DIRECTORIOS_ABIERTO`, igual que se puede entrar en un enlace de un grado sin pasar por la página de inicio.
- La navegación no modifica Contenido ni Versiones.

## Referencias

- [Diagrama de contexto del Visitante](/modelosUML/00-modelo-del-dominio/visitante.puml): `[*] --> PAISES_ABIERTO : navegar()` y `[*] --> DIRECTORIOS_ABIERTO : navegar()`
- [Diagrama de contexto general](/modelosUML/00-modelo-del-dominio/iteracionFinal.puml)
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Visitante -- navegar`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
