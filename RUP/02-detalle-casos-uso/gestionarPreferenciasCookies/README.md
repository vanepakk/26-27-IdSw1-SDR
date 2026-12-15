
<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > gestionarPreferenciasCookies()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/visitante.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación gestionarPreferenciasCookies](./gestionarPreferenciasCookies.svg)|
|-|
|<div align=right><sup>Código fuente: [gestionarPreferenciasCookies.puml](./gestionarPreferenciasCookies.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Visitante`|
|**Objetivo**|Consultar y modificar las preferencias de cookies de la web pública|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Precondición**|`DIRECTORIOS_ABIERTO`|
|**Garantía de éxito**|Las preferencias seleccionadas quedan guardadas y aplicadas|
|**Garantía mínima**|Si se cancela, se conservan las preferencias anteriores y se sigue en `DIRECTORIOS_ABIERTO`|

</div>

## Escenario

**Escenario principal**

1. El Visitante solicita gestionar sus preferencias de cookies.
2. El Sistema presenta las preferencias actuales, las categorías de cookies y su finalidad, diferenciando las necesarias de las opcionales.
3. El Sistema permite aceptar todas las cookies, rechazar las opcionales o personalizar las preferencias.
4. El Visitante selecciona la configuración deseada.
5. El Sistema permite guardar o cancelar la configuración.
6. El Visitante confirma las preferencias seleccionadas.
7. El Sistema guarda y aplica la configuración de cookies, confirma el resultado y permite continuar navegando.

**Extensiones**

- 4a. El Visitante acepta todas las cookies: se seleccionan todas las categorías disponibles.
- 4b. El Visitante rechaza las cookies opcionales: se mantienen únicamente las necesarias.
- 4c. El Visitante personaliza las preferencias: se seleccionan las categorías deseadas.
- 6a. El Visitante cancela la configuración: el Sistema conserva las preferencias anteriores. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `Visitante`: actor que establece las preferencias de cookies.
- Las preferencias de cookies no modifican la estructura de Directorios, Subdirectorios ni Vistas.

## Notas de diseño

- Las cookies necesarias se mantienen independientemente de las preferencias seleccionadas.
- Las cookies opcionales se aplican según la configuración confirmada por el Visitante.
- El caso de uso es una autotransición de `DIRECTORIOS_ABIERTO`.

## Referencias

- [Diagrama de contexto del Visitante](/modelosUML/00-modelo-del-dominio/visitante.puml): `DIRECTORIOS_ABIERTO --> DIRECTORIOS_ABIERTO : gestionarPreferenciasCookies()`
- [Diagrama de actores y casos de uso](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Visitante -- gestionarPreferenciasCookies`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
