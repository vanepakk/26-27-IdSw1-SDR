<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > cerrarSesion()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/editor.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación cerrarSesion](./cerrarSesion.svg)|
|-|
|<div align=right><sup>Código fuente: [cerrarSesion.puml](./cerrarSesion.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|Editor, Administrador|
|**Objetivo**|Finalizar la sesión activa en el Gestor Web y volver al estado `SESION_CERRADA`|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|

</div>

En los diagramas de contexto del Editor y del Administrador (`Administrador --|> Editor`), `PAIS_ABIERTO` es la entrada del gestor tras iniciar sesión y desde ella se cierra sesión transitando a `SESION_CERRADA`. Si se cancela la confirmación, el actor permanece en `PAIS_ABIERTO`.

## Referencias

- [Diagrama de contexto del Editor](/modelosUML/00-modelo-del-dominio/editor.puml) — `PAIS_ABIERTO --> SESION_CERRADA : cerrarSesion()`
- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml) — `PAIS_ABIERTO --> SESION_CERRADA : cerrarSesion()`
- [Diagrama de contexto general](/modelosUML/00-modelo-del-dominio/iteracionFinal.puml) — `PAIS_ABIERTO --> SESION_CERRADA : cerrarSesion()`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml) — `Administrador --|> Editor`; atributos: nombre, correo electrónico