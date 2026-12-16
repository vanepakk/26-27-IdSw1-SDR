<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > abrirVista()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/editor.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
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
|**Actor**|`Editor` (lo hereda `Administrador`)|
|**Objetivo**|Abrir una Vista para trabajar su Contenido: ver sus Componentes y el Contenido de cada uno, publicado y sin publicar|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Contenido y versiones|
|**Precondición**|Sesión abierta, en `DIRECTORIOS_ABIERTO`, `PAISES_ABIERTO` (Vistas del Directorio raíz) o `VERSIONES_ABIERTO`|
|**Garantía de éxito**|`VISTA_ABIERTO`: la Vista abierta, con el Contenido publicado y sin publicar de sus Componentes|
|**Relación**|Ninguna: asociación directa `Editor -- abrirVista`|

</div>

## Escenario

**Escenario principal**

1. El Editor o el Administrador solicita abrir una Vista.
2. El Sistema presenta los Componentes de la Vista en su orden de visualización, con el Contenido de cada uno, publicado y sin publicar, por Idioma.
3. El Sistema presenta como hueco por rellenar los Componentes vacíos, y qué otras Vistas comparten cada Componente.

**Extensiones**

Ninguna.

## Trazabilidad con el modelo del dominio

- `Vista` → `Componente` → `Contenido`: dentro de la Vista se ve el Contenido de sus Componentes; la Vista en sí es solo la plantilla.
- `Componente en la Vista { orden de visualización }`: el orden en que se presentan.
- `Contenido "1" -- "1..*" Versión : tiene` y `Versión ..> Estado`: se ve qué está publicado y qué no.
- Un `Componente` puede estar en varias Vistas: por eso se ve qué otras Vistas lo comparten.

## Notas de diseño

- **El Visitante no abre la Vista:** la Vista es la plantilla del gestor. El Visitante ve el Contenido publicado desde el Directorio o Subdirectorio (`DIRECTORIOS_ABIERTO`), sin la Vista.
- No se presentan «datos de la Vista»: lo que interesa al abrirla es el Contenido, publicado y sin publicar.
- Primitiva de navegación: sin `<<choice>>` ni postcondición sobre ninguna entidad.

## Referencias

- [Diagrama de contexto del Editor](/modelosUML/00-modelo-del-dominio/editor.puml) y [del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml): `DIRECTORIOS_ABIERTO --> VISTA_ABIERTO : abrirVista()`, `PAISES_ABIERTO --> VISTA_ABIERTO : abrirVista()` y `VERSIONES_ABIERTO --> VISTA_ABIERTO : abrirVista()`
- [Diagrama de actores y casos de uso](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Editor -- abrirVista`
- [publicarContenido()](/RUP/02-detalle-casos-uso/publicarContenido/README.md): sale de `VISTA_ABIERTO`, el estado al que lleva este caso de uso
