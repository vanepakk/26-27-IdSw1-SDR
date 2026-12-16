<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > crearComponente()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación crearComponente](./crearComponente.svg)|
|-|
|<div align=right><sup>Código fuente: [crearComponente.puml](./crearComponente.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|Administrador|
|**Objetivo**|Añadir un Componente nuevo a la Vista con lo mínimo (tipo y denominación); el resto se completa en `editarComponente()`|
|**Tipo**|Primario, esencial; extiende a [editarVista()](/RUP/02-detalle-casos-uso/editarVista/README.md)|
|**Nivel**|Objetivo de usuario|
|**Precondición**|`VISTA_ABIERTO`|
|**Garantía de éxito**|Existe el `Componente`, vacío, al final de la `Vista`. No se ve en la web hasta que se publique su `Contenido`|
|**Garantía mínima**|No se crea nada si no se completa|
|**Origen**|[Minuta de la sesión 2](/docs/minutas/sesion02.md) §5: el Administrador edita el componente|

</div>

**Extensión de [editarVista()](/RUP/02-detalle-casos-uso/editarVista/README.md)** (`crearComponente ..> editarVista : <<extend>>`): se ofrece mientras el Administrador edita la Vista, y en el diagrama de contexto es, como `editarVista()`, una autotransición de `VISTA_ABIERTO`. `editarVista()` está completo sin esta extensión.

## Escenario

**Escenario principal**

1. El Administrador solicita crear Componente.
2. El Sistema presenta la solicitud de tipo y denominación, y los Países que usan la Vista si son varios.
3. El Administrador selecciona el tipo, introduce la denominación y solicita crear.
4. El Sistema presenta el Componente creado, vacío, al final de la Vista.

**Extensiones**

- Sin extensiones en el detalle actual.

## Referencias

* [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml) — `VISTA_ABIERTO --> VISTA_ABIERTO : crearComponente()`
* [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/segundaPropuesta.puml) — `crearComponente ..> editarVista : <<extend>>`
* [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml) — `Vista "*" --> "*" Componente : se compone de`; atributos de `Componente`: tipo, denominación; `Componente en la Vista { orden de visualización }`; Tipo de componente: formulario, contacto