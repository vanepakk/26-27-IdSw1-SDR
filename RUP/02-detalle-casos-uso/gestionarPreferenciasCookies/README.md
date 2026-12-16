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
|**Objetivo**|Decidir qué cookies acepta al entrar en la web|
|**Tipo**|Secundario|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Web pública|
|**Precondición**|`PAISES_ABIERTO` o `DIRECTORIOS_ABIERTO`|
|**Garantía de éxito**|Quedan guardadas las preferencias del Visitante y se sigue en el mismo estado|
|**Garantía mínima**|Si se cancela, no cambia nada|
|**Origen**|Decisión del equipo (no sale de las minutas)|

</div>

## Escenario

**Escenario principal**

1. El Visitante solicita gestionar preferencias de cookies.
2. El Sistema presenta las categorías de cookies y su estado, y permite solicitar guardar.
3. El Visitante introduce sus preferencias y solicita guardar.
4. El Sistema presenta las preferencias guardadas.

**Extensiones**

- 3a. El Visitante solicita cancelar. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- Sin clase en el modelo del dominio: es un requisito de la web pública, no un concepto de FUNIBER.

## Referencias

- [Diagrama de contexto del Visitante](/modelosUML/00-modelo-del-dominio/visitante.puml): `PAISES_ABIERTO --> PAISES_ABIERTO : gestionarPreferenciasCookies()` y `DIRECTORIOS_ABIERTO --> DIRECTORIOS_ABIERTO : gestionarPreferenciasCookies()`
