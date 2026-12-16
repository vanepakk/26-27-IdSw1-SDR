<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > desvincularComponente()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación desvincularComponente](./desvincularComponente.svg)|
|-|
|<div align=right><sup>Código fuente: [desvincularComponente.puml](./desvincularComponente.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Quitar de la `Vista` un `Componente` compartido sin borrarlo: sigue en las demás `Vista`|
|**Tipo**|Secundario; extiende a [`editarVista()`](/RUP/02-detalle-casos-uso/editarVista/README.md)|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Edición de la vista|
|**Precondición**|`VISTA_ABIERTO`|
|**Garantía de éxito**|El `Componente` deja de estar en esta `Vista` (con su orden de visualización); él y su `Contenido` siguen en las demás|
|**Garantía mínima**|Si no hay Componentes compartidos o se cancela, no cambia nada y se vuelve a `VISTA_ABIERTO`|
|**Origen**|[Minuta de la sesión 3](/docs/minutas/sesion03.md)|

</div>

## Escenario

**Escenario principal**

1. El Administrador solicita desvincular Componente.
2. El Sistema presenta los Componentes de esta Vista que también están en otras, con su tipo, su denominación y las Vistas que los usan, y los Países que usan la Vista abierta.
3. El Administrador selecciona uno y solicita desvincular.
4. El Sistema presenta la Vista sin el Componente.

**Extensiones**

- 2a. Ningún Componente de la Vista está en otra Vista: el Sistema lo presenta. Fin, sin cambios (para quitarlo del todo, [`eliminarComponente()`](/RUP/02-detalle-casos-uso/eliminarComponente/README.md)).
- 3a. El Administrador solicita cancelar. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `Vista "*" -- "*" Componente : se compone de`: se quita el enlace, no el Componente.
- Clase asociación `Componente en la Vista { orden de visualización }`: desaparece con el enlace.

## Notas

- **Extensión de `editarVista()`** (`desvincularComponente ..> editarVista : <<extend>>`): en el contexto es una autotransición de `VISTA_ABIERTO`.
- **Lo contrario:** [`vincularComponente()`](/RUP/02-detalle-casos-uso/vincularComponente/README.md).
- **Solo Componentes compartidos:** si el Componente está solo en esta Vista, desvincularlo lo dejaría sin ninguna Vista; en ese caso se usa [`eliminarComponente()`](/RUP/02-detalle-casos-uso/eliminarComponente/README.md).
- Ejemplo: la Vista propia de Argentina parte de la Vista base con `crearVista()` y se desvincula de ella el banner común, para crear uno propio.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml): `VISTA_ABIERTO --> VISTA_ABIERTO : desvincularComponente()`
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `editarVista <.. desvincularComponente : <<extend>>`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
