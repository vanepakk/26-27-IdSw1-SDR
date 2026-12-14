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
|**Actor**|Administrador|
|**Objetivo**|Eliminar una `Vista` existente desde el `Directorio` sin abrirla, previa confirmación|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|

</div>

Siguiendo el patrón lista/detalle del diagrama de contexto del Administrador, `eliminarVista()` se ejecuta desde el padre (`DIRECTORIOS_ABIERTO`) sin abrir la `Vista`, por lo que es una autotransición de `DIRECTORIOS_ABIERTO`.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml) — `DIRECTORIOS_ABIERTO --> DIRECTORIOS_ABIERTO : eliminarVista()`
- [Diagrama de contexto general](/modelosUML/00-modelo-del-dominio/iteracionFinal.puml) — `DIRECTORIOS_ABIERTO --> DIRECTORIOS_ABIERTO : eliminarVista()`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml) — `Directorio --> "1" Vista : tiene como principal`; `Subdirectorio "*" --> "*" Vista : muestra`; atributos de `Vista`: nombre, título