<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > eliminarComponente()

> |[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
> |-|-|-|-|-|-|-|

<div align=center>

|![Especificación eliminarComponente](./eliminarComponente.svg)|
|-|
|<div align=right><sup>Código fuente: [eliminarComponente.puml](./eliminarComponente.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Borrar un `Componente`, con su `Contenido`, de todas las `Vista` que lo usan, previa confirmación|
|**Tipo**|Primario, esencial; extiende a [`editarVista()`](/RUP/02-detalle-casos-uso/editarVista/README.md)|
|**Nivel**|Objetivo de usuario|
|**Precondición**|`VISTA_ABIERTO`, y la `Vista` tiene algún `Componente`|
|**Garantía de éxito**|El `Componente` y su `Contenido`, con sus `Versión`, desaparecen de todas las `Vista`|
|**Garantía mínima**|Si se cancela, no cambia nada|
|**Origen**|[Minuta de la sesión 2](/docs/minutas/sesion02.md) §5; [Minuta de la sesión 3](/docs/minutas/sesion03.md): Componentes compartidos|

</div>

**Extensión de [`editarVista()`](/RUP/02-detalle-casos-uso/editarVista/README.md)** (`eliminarComponente ..> editarVista : <<extend>>`): se ofrece mientras el `Administrador` edita la `Vista`, y en el diagrama de contexto es, como `editarVista()`, una autotransición de `VISTA_ABIERTO`. `editarVista()` está completo sin esta extensión.

**Componente compartido**: se borra de todas las `Vista` que lo usan (`Vista "*" --> "*" Componente`); por eso el Sistema presenta antes de cuáles desaparecerá y en qué Países. Para quitarlo solo de la `Vista` abierta y que siga en las demás está [`desvincularComponente()`](/RUP/02-detalle-casos-uso/desvincularComponente/README.md).

## Escenario

**Escenario principal**

1. El Administrador solicita eliminar Componente.
2. El Sistema presenta el Componente, la advertencia de eliminación (también se pierde su Contenido, con su historial) y las Vistas y Países de los que desaparecerá, y permite solicitar confirmar o cancelar.
3. El Administrador solicita confirmar.
4. El Sistema presenta la Vista sin el Componente.

**Extensiones**

- 3a. El Administrador solicita cancelar. Fin, sin cambios.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml) -- `VISTA_ABIERTO --> VISTA_ABIERTO : eliminarComponente()`
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/segundaPropuesta.puml) -- `eliminarComponente ..> editarVista : <<extend>>`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml) -- `Vista "*" --> "*" Componente : se compone de`
