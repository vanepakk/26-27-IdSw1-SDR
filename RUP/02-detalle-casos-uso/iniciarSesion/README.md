<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > iniciarSesion()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación iniciarSesion](./iniciarSesion.svg)|
|-|
|<div align=right><sup>Código fuente: [iniciarSesion.puml](./iniciarSesion.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`UsuarioNoLogueado`|
|**Objetivo**|Validar las credenciales y, si corresponden a un `Editor` o a un `Administrador`, entrar al gestor web|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Precondición**|`SESION_CERRADA`|
|**Garantía de éxito**|Sesión abierta como Editor o Administrador, en `PAIS_ABIERTO` (panel del gestor)|
|**Garantía mínima**|Con credenciales no válidas no se abre sesión y se sigue en `SESION_CERRADA`|
|**Punto de extensión**|Credenciales válidas: lo extiende `abrirPanelGestor()`|

</div>

## Escenario

**Escenario principal**

1. El UsuarioNoLogueado solicita iniciar sesión.
2. El Sistema presenta solicitud de correo electrónico y contraseña.
3. El UsuarioNoLogueado introduce correo electrónico y contraseña y solicita entrar.
4. El Sistema presenta el panel del gestor del rol identificado (punto de extensión "credenciales válidas").

**Extensiones**

- 3a. Las credenciales no corresponden a ningún Editor ni Administrador: el Sistema presenta mensaje de credenciales no válidas. Fin, sigue en `SESION_CERRADA`.

## Trazabilidad con el modelo del dominio

- `Editor { nombre, correo electrónico }`, `Administrador --|> Editor`.
- La contraseña es un dato del caso de uso, no del modelo del dominio.

## Notas de diseño

- El actor es `UsuarioNoLogueado` porque el rol (Editor o Administrador) solo existe después de validar las credenciales.
- El fallo es una autotransición de `SESION_CERRADA` en el diagrama de contexto.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml) y [Diagrama de contexto del Editor](/modelosUML/00-modelo-del-dominio/editor.puml): `SESION_CERRADA --> PAIS_ABIERTO : iniciarSesion()`
- [Diagrama de actores y casos de uso](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `UsuarioNoLogueado -- iniciarSesion`, `iniciarSesion <.. abrirPanelGestor : <<extend>> (credenciales válidas)`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
