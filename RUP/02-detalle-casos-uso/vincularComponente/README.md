<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > vincularComponente()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación vincularComponente](./vincularComponente.svg)|
|-|
|<div align=right><sup>Código fuente: [vincularComponente.puml](./vincularComponente.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Añadir a la `Vista` un `Componente` que ya existe, compartido y no duplicado|
|**Tipo**|Secundario; extiende a [`editarVista()`](/RUP/02-detalle-casos-uso/editarVista/README.md)|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Edición de la vista|
|**Precondición**|`VISTA_ABIERTO`|
|**Garantía de éxito**|El `Componente` queda compartido entre las `Vista`, no duplicado|
|**Garantía mínima**|Si no hay Componentes por vincular o se cancela, no cambia nada y se vuelve a `VISTA_ABIERTO`|
|**Origen**|[Minuta de la sesión 3](/docs/minutas/sesion03.md)|

</div>

## Escenario

**Escenario principal**

1. El Administrador solicita vincular Componente.
2. El Sistema presenta los Componentes que no están en esta Vista, con su tipo, su denominación y las Vistas que ya lo usan, y los Países que usan la Vista abierta.
3. El Administrador selecciona uno, introduce el orden de visualización en esta Vista y solicita vincular.
4. El Sistema presenta la Vista con el Componente en ese orden.

**Extensiones**

- 2a. No hay Componentes sin vincular: el Sistema lo presenta. Fin, sin cambios.
- 3a. El Administrador solicita cancelar. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `Vista "*" -- "*" Componente : se compone de`, con la clase asociación `Componente en la Vista { orden de visualización }`.
- `Directorio raíz "0..1" -- "*" Vista : tiene como base`: el Componente puede venir de una Vista del Directorio raíz.

## Notas

- **Extensión de `editarVista()`** (`vincularComponente ..> editarVista : <<extend>>`): en el contexto es, como `editarVista()`, una autotransición de `VISTA_ABIERTO`.
- **Vista compartida:** si varios Países usan la Vista abierta, el Componente llega a todos; por eso el Sistema los presenta antes de vincular.
- Ejemplo: crear un Componente en una Vista del Directorio raíz que no usa ningún País y vincularlo solo a la Vista propia de Argentina.
- **Orden de visualización:** es de cada Vista, no del Componente (clase `Componente en la Vista`). Así el mismo Componente puede ir en un sitio distinto, o no aparecer, según la Vista: en el Directorio raíz se decide qué se ve en cada sitio.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml): `VISTA_ABIERTO --> VISTA_ABIERTO : vincularComponente()`
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `vincularComponente ..> editarVista : <<extend>>`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
