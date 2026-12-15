<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > abrirVista()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/visitante.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación abrirVista](./abrirVista.svg)|
|-|
|<div align=right><sup>Código fuente: [abrirVista.puml](./abrirVista.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Visitante` y `Editor` (lo hereda `Administrador`)|
|**Objetivo**|Abrir una Vista: el Visitante ve la página con el Contenido publicado y el Editor ve todos sus Componentes y el estado de su Contenido|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Web pública|
|**Precondición**|En `DIRECTORIOS_ABIERTO` (el Editor y el Administrador, con sesión abierta)|
|**Garantía de éxito**|`VISTA_ABIERTO`: la Vista abierta, con lo que corresponde a cada actor|
|**Relación**|Ninguna: asociación directa `Visitante -- abrirVista` y `Editor -- abrirVista`|

</div>

## Escenario

**Escenario principal**

1. El Visitante, el Editor o el Administrador solicita abrir una Vista.
2. El Sistema presenta los datos de la Vista y el listado de sus Componentes con su Contenido publicado.
3. Al Editor y al Administrador, además, les muestra el Contenido sin publicar y qué otras Vistas comparten cada Componente.

**Extensiones**

Ninguna.

## Trazabilidad con el modelo del dominio

- `Vista` → `Componente` → `Contenido`: se abre la Vista, que es la página, y dentro se ve el Contenido de sus Componentes.
- Un `Componente` puede estar en varias Vistas: por eso el Editor ve qué otras Vistas lo comparten.
- El Visitante solo ve Contenido publicado; el Contenido sin publicar solo lo ven el Editor y el Administrador.

## Notas de diseño

- Se mantiene el nombre `abrirVista()`: se abre la Vista (la página) y se publica el Contenido (`publicarContenido()`).
- Primitiva de navegación: sin `<<choice>>` ni postcondición sobre ninguna entidad.

## Referencias

- [Diagrama de contexto del Visitante](/modelosUML/00-modelo-del-dominio/visitante.puml): `DIRECTORIOS_ABIERTO --> VISTA_ABIERTO : abrirVista()`
- [Diagrama de contexto del Editor](/modelosUML/00-modelo-del-dominio/editor.puml) y [del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml): `DIRECTORIOS_ABIERTO --> VISTA_ABIERTO : abrirVista()`
- [Diagrama de actores y casos de uso](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Visitante -- abrirVista`, `Editor -- abrirVista`
- [publicarContenido()](/RUP/02-detalle-casos-uso/publicarContenido/README.md): sale de `VISTA_ABIERTO`, el estado al que lleva este caso de uso