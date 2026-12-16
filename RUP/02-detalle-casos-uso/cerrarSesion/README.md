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
|**Actor**|`Editor`, `Administrador`|
|**Objetivo**|Terminar la sesión en el gestor|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Acceso|
|**Precondición**|`PAIS_ABIERTO`, con sesión iniciada|
|**Garantía de éxito**|La sesión termina y se pasa a `SESION_CERRADA`|
|**Garantía mínima**|Si se cancela, la sesión sigue en `PAIS_ABIERTO`|
|**Origen**|[Minuta de la sesión 2](/docs/minutas/sesion02.md) §5, usuarios y roles|

</div>

## Escenario

**Escenario principal**

1. El actor solicita cerrar sesión.
2. El Sistema presenta solicitud de confirmación.
3. El actor solicita confirmar.
4. El Sistema presenta el acceso al gestor sin sesión.

**Extensiones**

- 3a. El actor solicita cancelar. Fin: la sesión sigue en `PAIS_ABIERTO`.

## Trazabilidad con el modelo del dominio

- `Administrador --|> Editor`: los dos cierran sesión igual.

## Referencias

- [Diagrama de contexto del Editor](/modelosUML/00-modelo-del-dominio/editor.puml): `PAIS_ABIERTO --> SESION_CERRADA : cerrarSesion()`
- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml)
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
