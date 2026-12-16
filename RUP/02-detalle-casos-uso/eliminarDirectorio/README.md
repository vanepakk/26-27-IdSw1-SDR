<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > eliminarDirectorio()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación eliminarDirectorio](./eliminarDirectorio.svg)|
|-|
|<div align=right><sup>Código fuente: [eliminarDirectorio.puml](./eliminarDirectorio.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Quitar del Directorio raíz el `Directorio` de un `País`, siempre que no tenga `Subdirectorio`s y no sea el único|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Estructura|
|**Precondición**|`PAISES_ABIERTO`, con al menos un Directorio|
|**Garantía de éxito**|El Directorio y su País dejan de existir, con sus Vistas propias; las Vistas del Directorio raíz y las compartidas se quedan. La lista de Directorios queda actualizada|
|**Garantía mínima**|Si está bloqueado o se cancela, no cambia nada|
|**Requisitos no funcionales**|La eliminación no se puede deshacer|

</div>

## Escenario

**Escenario principal**

1. El Administrador selecciona un Directorio y solicita eliminarlo.
2. El Sistema presenta información del Directorio (País, Idioma por defecto y ruta), las Vistas propias del País y advertencia de eliminación, y permite solicitar confirmar o cancelar eliminación.
3. El Administrador solicita confirmar eliminación.
4. El Sistema presenta la lista de Directorios actualizada.

**Extensiones**

- 1a. El Directorio tiene Subdirectorios: el Sistema presenta mensaje de bloqueo con sus Subdirectorios. Fin, sin cambios.
- 1b. El Directorio no tiene Subdirectorios pero es el único del Directorio raíz: el Sistema presenta mensaje de que el Directorio raíz necesita al menos un Directorio. Fin, sin cambios.
- 3a. El Administrador solicita cancelar eliminación. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `Directorio "1" -- "*" Subdirectorio : contiene` (composición): origen del bloqueo 1a.
- `Directorio raíz "1" -- "1..*" Directorio`: origen del bloqueo 1b.
- `País "1" -- "1" Directorio`: al eliminar el Directorio desaparece su País.

## Notas de diseño

- El bloqueo se comprueba al inicio, antes de pedir confirmación.
- Las Vistas propias del País desaparecen con él. Las del Directorio raíz y las compartidas con otros Países se quedan.
- Colores: verde éxito, rojo bloqueo, azul cancelación.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml): `PAISES_ABIERTO --> PAISES_ABIERTO : eliminarDirectorio()`
- [Diagrama de actores y casos de uso](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `Administrador -- eliminarDirectorio`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
