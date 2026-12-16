<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > abrirPanelGestor()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/editor.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación abrirPanelGestor](./abrirPanelGestor.svg)|
|-|
|<div align=right><sup>Código fuente: [abrirPanelGestor.puml](./abrirPanelGestor.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Editor` (lo hereda `Administrador`)|
|**Objetivo**|Volver al panel del gestor (`PAIS_ABIERTO`), punto de partida de todo lo que se hace dentro del gestor|
|**Tipo**|Primario, esencial|
|**Nivel**|Subfunción|
|**Paquete**|Panel del gestor › Acceso|
|**Precondición**|Sesión abierta como Editor o Administrador, en `PAISES_ABIERTO`|
|**Garantía de éxito**|`PAIS_ABIERTO`: panel del gestor con acceso al Directorio raíz y a cerrar sesión|
|**Relación**|`<<extend>>` de `iniciarSesion()` con la condición "credenciales válidas"|

</div>

## Escenario

**Escenario principal**

1. El Editor solicita volver al panel del gestor.
2. El Sistema presenta el panel del gestor: acceso al Directorio raíz y a cerrar sesión.

**Extensiones**

Ninguna.

## Trazabilidad con el modelo del dominio

- Sin entidad del dominio detrás: es navegación.

## Notas de diseño

- Primitiva de navegación: sin `<<choice>>` ni postcondición sobre ninguna entidad.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml) y [Diagrama de contexto del Editor](/modelosUML/00-modelo-del-dominio/editor.puml): `PAISES_ABIERTO --> PAIS_ABIERTO : abrirPanelGestor()`
- [Diagrama de actores y casos de uso](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Editor -- abrirPanelGestor`
- [iniciarSesion()](/RUP/02-detalle-casos-uso/iniciarSesion/README.md): caso base al que extiende
