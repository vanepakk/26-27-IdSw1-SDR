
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
|**Objetivo**|Acceder a la web pública de FUNIBER y consultar los contenidos publicados|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Precondición**|`WEB_NO_ABIERTO`|
|**Garantía de éxito**|Web pública abierta en `DIRECTORIOS_ABIERTO`, con los contenidos y opciones de navegación disponibles|
|**Garantía mínima**|No se modifica ningún contenido publicado|

</div>

## Escenario

**Escenario principal**

1. El Visitante solicita acceder a la web pública de FUNIBER.
2. El Sistema presenta la web pública, el Directorio del País correspondiente y los contenidos publicados.
3. El Sistema presenta las opciones de navegación y permite consultar Directorios, Subdirectorios y Vistas.
4. El Sistema permite solicitar abrirDirectorioRaiz().
5. El Sistema permite solicitar cambiarIdioma(), gestionarPreferenciasCookies() y rellenarFormulario().

**Extensiones**

- No se contemplan extensiones en este caso de uso.

## Trazabilidad con el modelo del dominio

- `País`: establece el contexto territorial de la navegación.
- `Directorio` y `Subdirectorio`: organizan los contenidos disponibles.
- `Vista`: presenta los contenidos publicados al Visitante.

## Notas de diseño

- El Visitante únicamente accede a los contenidos públicos.
- La navegación no modifica los contenidos ni las Versiones de las Vistas.

## Referencias

- [Diagrama de contexto del Visitante](/modelosUML/00-modelo-del-dominio/visitante.puml): `WEB_NO_ABIERTO --> DIRECTORIOS_ABIERTO : navegar()`
- [Diagrama de actores y casos de uso](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Visitante -- navegar`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
