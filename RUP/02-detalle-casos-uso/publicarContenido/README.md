<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > publicarContenido()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación publicarContenido](./publicarContenido.svg)|
|-|
|<div align=right><sup>Código fuente: [publicarContenido.puml](./publicarContenido.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Dejar publicado en la web pública el Contenido de la Vista que se necesite en cada momento: el Administrador elige qué Contenido publica y el resto sigue como borrador|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Contenido y versiones|
|**Precondición**|Sesión abierta como Administrador, en `VISTA_ABIERTO`|
|**Garantía de éxito**|`VISTA_ABIERTO`: el Contenido seleccionado queda publicado|
|**Relación**|Ninguna: asociación directa `Administrador -- publicarContenido`|

</div>

## Escenario

**Escenario principal**

1. El Administrador solicita publicar Contenido.
2. El Sistema presenta los datos actuales de la Vista y el listado de Componentes de la Vista con Contenido sin publicar, con idioma y versión.
3. El Administrador selecciona el Contenido y solicita publicar.
4. El Sistema presenta el Contenido publicado.

**Extensiones**

Ninguna.

## Trazabilidad con el modelo del dominio

- `Vista` → `Componente` → `Contenido`: se publica el Contenido de cada Componente, no la Vista.
- El Contenido tiene `Versiones`: el listado muestra la versión que se va a publicar.

## Notas de diseño

- Sustituye a `publicarVista()`: «Se publica Contenido. La Vista es una plantilla y no se publica» (decisión acordada con el clientes).
- Se elige Contenido a Contenido: solo se publica lo seleccionado, lo demás no cambia.
- Mismo estilo que `editarVista()`: sin `<<choice>>` ni cancelación, autotransición sobre `VISTA_ABIERTO`.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml): `VISTA_ABIERTO --> VISTA_ABIERTO : publicarContenido()`
- [Diagrama de actores y casos de uso](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Administrador -- publicarContenido`
- [editarVista()](/RUP/02-detalle-casos-uso/editarVista/README.md): mismo estado de origen y mismo listado de Componentes