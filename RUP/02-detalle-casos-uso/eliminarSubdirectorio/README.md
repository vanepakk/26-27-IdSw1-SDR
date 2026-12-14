<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > eliminarSubdirectorio()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación eliminarSubdirectorio](./eliminarSubdirectorio.svg)|
|-|
|<div align=right><sup>Código fuente: [eliminarSubdirectorio.puml](./eliminarSubdirectorio.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Quitar un apartado interno del `Directorio` de un `País`|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Estructura|
|**Precondición**|`DIRECTORIOS_ABIERTO`, con al menos un Subdirectorio|
|**Garantía de éxito**|El Directorio ya no tiene ese Subdirectorio; las Vistas que mostraba siguen existiendo|
|**Garantía mínima**|Si se cancela, no cambia nada|
|**Requisitos no funcionales**|La eliminación no se puede deshacer|

</div>

## Escenario

**Escenario principal**

1. El Administrador selecciona un Subdirectorio y solicita eliminarlo.
2. El Sistema presenta nombre y ruta del Subdirectorio, las Vistas que muestra y advertencia de eliminación (las Vistas no se eliminan), y permite solicitar confirmar o cancelar eliminación.
3. El Administrador solicita confirmar eliminación.
4. El Sistema presenta el Directorio actualizado, sin el Subdirectorio.

**Extensiones**

- 3a. El Administrador solicita cancelar eliminación. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `Directorio "1" -- "*" Subdirectorio : contiene` (composición).
- `Subdirectorio "*" -- "*" Vista : muestra`: las Vistas sobreviven al Subdirectorio.

## Notas de diseño

- No hay bloqueo: nada depende estructuralmente de un Subdirectorio en el modelo del dominio.
- Colores: verde éxito, azul cancelación.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml): `DIRECTORIOS_ABIERTO --> DIRECTORIOS_ABIERTO : eliminarSubdirectorio()`
- [Diagrama de actores y casos de uso](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Administrador -- eliminarSubdirectorio`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
