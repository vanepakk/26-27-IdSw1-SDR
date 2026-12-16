<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > desvincularVista()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación desvincularVista](./desvincularVista.svg)|
|-|
|<div align=right><sup>Código fuente: [desvincularVista.puml](./desvincularVista.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Hacer que un `Subdirectorio`, o el `Directorio` como vista principal, deje de mostrar una `Vista`, sin eliminarla|
|**Tipo**|Primario|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Estructura|
|**Precondición**|`DIRECTORIOS_ABIERTO`|
|**Garantía de éxito**|La `Vista` deja de mostrarse en ese `Subdirectorio` o como vista principal de este `País`; sigue existiendo y en los demás `País` que la usan|
|**Garantía mínima**|Si no hay Vistas vinculadas o se cancela, no cambia nada|
|**Origen**|[Minuta de la sesión 3](/docs/minutas/sesion03.md)|

</div>

## Escenario

**Escenario principal**

1. El Administrador solicita desvincular Vista.
2. El Sistema presenta la Vista principal del Directorio, las Vistas que muestra cada Subdirectorio y los otros Países que usan cada una, y permite solicitar desvincular.
3. El Administrador selecciona un Subdirectorio o la vista principal, selecciona la Vista y solicita desvincular.
4. El Sistema presenta el Directorio sin la Vista vinculada.

**Extensiones**

- 2a. No hay Vistas vinculadas: el Sistema lo presenta. Fin, sin cambios.
- 3a. El Administrador solicita cancelar. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `Subdirectorio "*" -- "*" Vista : muestra`: se quita el enlace.
- `Directorio -- "0..1" Vista : tiene como principal`: si se desvincula la principal, el Directorio se queda sin ella hasta vincular otra.

## Notas

- **Lo contrario:** [`vincularVista()`](/RUP/02-detalle-casos-uso/vincularVista/README.md).
- **No elimina:** para borrar la Vista está [`eliminarVista()`](/RUP/02-detalle-casos-uso/eliminarVista/README.md), que solo se puede si ya no está vinculada.
- Ejemplo: Argentina deja de usar la Vista común de un Máster para vincular su Vista propia.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml): `DIRECTORIOS_ABIERTO --> DIRECTORIOS_ABIERTO : desvincularVista()`
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Administrador -- desvincularVista`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
