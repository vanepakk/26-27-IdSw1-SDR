<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > editarVista()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación editarVista](./editarVista.svg)|
|-|
|<div align=right><sup>Código fuente: [editarVista.puml](./editarVista.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|Administrador|
|**Objetivo**|Cambiar los datos de la Vista abierta (nombre y título) y, desde ahí, gestionar sus Componente|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Precondición**|`VISTA_ABIERTO`|
|**Garantía de éxito**|La `Vista` queda con el nombre y el título nuevos|
|**Garantía mínima**|Si no se guarda, no cambia nada|
|**Origen**|[Minuta de la sesión 2](/docs/minutas/sesion02.md) §5, componentes y vistas|

</div>

**Puntos de extensión**: mientras edita la Vista, el Administrador puede solicitar [crearComponente()](/RUP/02-detalle-casos-uso/crearComponente/README.md), [editarComponente()](/RUP/02-detalle-casos-uso/editarComponente/README.md), [vincularComponente()](/RUP/02-detalle-casos-uso/vincularComponente/README.md) y [eliminarComponente()](/RUP/02-detalle-casos-uso/eliminarComponente/README.md) (`<<extend>>`). Cada uno tiene su propia ficha; aquí solo aparecen como opciones que el Sistema permite solicitar.

## Escenario

**Escenario principal**

1. El Administrador solicita editar Vista.
2. El Sistema presenta los datos actuales de la Vista y sus Componentes, y permite solicitar crear, editar, eliminar o vincular Componente, y guardar.
3. El Administrador introduce nombre y título y solicita guardar.
4. El Sistema presenta la Vista actualizada.

**Extensiones**

- 2a. El Administrador solicita crear, editar, eliminar o vincular Componente: se sigue en el caso de uso correspondiente.

## Referencias

* [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml) — `VISTA_ABIERTO --> VISTA_ABIERTO : editarVista()`
* [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/segundaPropuesta.puml) — `editarVista` — Administrador y sus cuatro `<<extend>>` de `Componente`
* [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml) — atributos de `Vista`: nombre, título; `Vista "*" --> "*" Componente : se compone de`