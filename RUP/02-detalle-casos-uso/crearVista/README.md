<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > crearVista()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación crearVista](./crearVista.svg)|
|-|
|<div align=right><sup>Código fuente: [crearVista.puml](./crearVista.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Crear una Vista nueva en el Directorio abierto y poder empezarla con los Componentes de otra Vista ya vinculados para no montarla Componente a Componente|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Estructura|
|**Precondición**|Sesión abierta como Administrador, en `DIRECTORIOS_ABIERTO` (Vista propia del País) o en `PAISES_ABIERTO` (Vista del Directorio raíz)|
|**Garantía de éxito**|`VISTA_ABIERTO`: la Vista creada, con los Componentes de la Vista de partida ya vinculados si se eligió una|
|**Relación**|Ninguna: asociación directa `Administrador -- crearVista`|

</div>

## Escenario

**Escenario principal**

1. El Administrador solicita crear una Vista.
2. El Sistema permite introducir el nombre y el título de la Vista y presenta la selección de una Vista de partida, que es opcional.
3. El Administrador introduce el nombre y el título, selecciona la Vista de partida si quiere y solicita crear.
4. El Sistema presenta la Vista creada.

**Extensiones**

Ninguna.

## Trazabilidad con el modelo del dominio

- `Vista` → `Componente`: la Vista nueva puede empezar con los mismos Componentes que otra Vista.
- `Componente` → `Contenido`: los Componentes de la Vista de partida quedan vinculados (compartidos, no copiados), así que su Contenido es el mismo en las dos Vistas. Para algo distinto, la Vista nueva usa un Componente propio.
- Una Vista de la raíz la pueden usar todos los países; una Vista del país es la que usa un país cuando necesita algo distinto.

## Notas de diseño

- Desde `PAISES_ABIERTO` se crea una Vista del Directorio raíz, que pueden usar todos los países; desde `DIRECTORIOS_ABIERTO`, una Vista propia de ese país.
- Se pide solo lo imprescindible (nombre y título); el resto se completa después con `editarVista()`.
- **Regla**: el nombre es obligatorio y no puede repetirse.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml): `DIRECTORIOS_ABIERTO --> VISTA_ABIERTO : crearVista()` y `PAISES_ABIERTO --> VISTA_ABIERTO : crearVista()`
- [Diagrama de actores y casos de uso](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Administrador -- crearVista`
- [editarVista()](/RUP/02-detalle-casos-uso/editarVista/README.md): donde se completa la Vista después de crearla
- [abrirVista()](/RUP/02-detalle-casos-uso/abrirVista/README.md): llega al mismo estado, `VISTA_ABIERTO`