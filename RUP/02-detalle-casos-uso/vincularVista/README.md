<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > vincularVista()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación vincularVista](./vincularVista.svg)|
|-|
|<div align=right><sup>Código fuente: [vincularVista.puml](./vincularVista.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Hacer que un `Subdirectorio`, o el `Directorio` como vista principal, muestre una `Vista` que ya existe, compartida con los demás Países que la usan|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Estructura|
|**Precondición**|`DIRECTORIOS_ABIERTO`|
|**Garantía de éxito**|La Vista queda vinculada y compartida: un cambio en ella llega a todos los Países que la tienen vinculada|
|**Garantía mínima**|Si no hay Vistas por vincular o se cancela, no cambia nada|
|**Origen**|[Minuta de la sesión 2](/docs/minutas/sesion02.md) §5, componentes y vistas; [Minuta de la sesión 3](/docs/minutas/sesion03.md)|

</div>

## Escenario

**Escenario principal**

1. El Administrador solicita vincular Vista.
2. El Sistema presenta los Subdirectorios del Directorio y la vista principal, las Vistas del Directorio y del Directorio raíz aún no vinculadas, y los Países que ya usan cada una, y permite solicitar vincular.
3. El Administrador selecciona un Subdirectorio o la vista principal, selecciona una Vista y solicita vincular.
4. El Sistema presenta el Directorio con la Vista vinculada.

**Extensiones**

- 2a. No hay Vistas por vincular: el Sistema lo presenta. Fin, sin cambios.
- 3a. El Administrador solicita cancelar. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `Subdirectorio "*" -- "*" Vista : muestra`.
- `Directorio -- "0..1" Vista : tiene como principal`: este caso de uso asigna la vista principal.
- `Directorio raíz "0..1" -- "*" Vista : tiene como base`.

## Notas

- **Vista compartida:** si un País necesita algo distinto, usa una Vista propia (ver `crearVista()` y `vincularComponente()`).
- **Lo contrario:** [`desvincularVista()`](/RUP/02-detalle-casos-uso/desvincularVista/README.md).

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml): `DIRECTORIOS_ABIERTO --> DIRECTORIOS_ABIERTO : vincularVista()`
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/casosDeUso.puml): `vincularVista -- Administrador`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
- [Flujo de adaptación de la oferta académica por país](/modelosUML/00-modelo-del-dominio/adaptaci%C3%B3nOfertaAcad%C3%A9micaPorPa%C3%ADs.puml)
