<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > eliminarVista()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación eliminarVista](./eliminarVista.svg)|
|-|
|<div align=right><sup>Código fuente: [eliminarVista.puml](./eliminarVista.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Eliminar una `Vista` que ya no se usa, desde la lista y sin abrirla|
|**Tipo**|Primario|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Estructura|
|**Precondición**|`DIRECTORIOS_ABIERTO` (Vistas del País) o `PAISES_ABIERTO` (Vistas del Directorio raíz)|
|**Garantía de éxito**|La Vista desaparece; sus Componentes siguen en las demás Vistas que los usan|
|**Garantía mínima**|Si la Vista está en uso o se cancela, no cambia nada y se vuelve al estado de entrada|
|**Origen**|[Minuta de la sesión 2](/docs/minutas/sesion02.md) §5; [Minuta de la sesión 3](/docs/minutas/sesion03.md)|

</div>

## Escenario

**Escenario principal**

1. El Administrador solicita eliminar una Vista de la lista.
2. El Sistema presenta la Vista y advertencia de eliminación, y permite solicitar confirmar o cancelar.
3. El Administrador solicita confirmar.
4. El Sistema presenta la lista de Vistas actualizada.

**Extensiones**

- 2a. La Vista es la principal de un Directorio o está vinculada en otros Países: el Sistema presenta mensaje de bloqueo y cuáles la usan. Fin, sin cambios.
- 3a. El Administrador solicita cancelar. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `Directorio -- "0..1" Vista : tiene como principal`.
- `Subdirectorio "*" -- "*" Vista : muestra`.
- `Directorio raíz "0..1" -- "*" Vista : tiene como base`.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml): `DIRECTORIOS_ABIERTO --> DIRECTORIOS_ABIERTO : eliminarVista()` y `PAISES_ABIERTO --> PAISES_ABIERTO : eliminarVista()`
- [Diagrama de contexto general](/modelosUML/00-modelo-del-dominio/iteracionFinal.puml)
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
