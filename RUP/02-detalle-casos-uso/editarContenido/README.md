<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > editarContenido()

> |[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/editor.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
> |-|-|-|-|-|-|-|

<div align=center>

|![Especificación editarContenido](./editarContenido.svg)|
|-|
|<div align=right><sup>Código fuente: [editarContenido.puml](./editarContenido.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Editor` (lo hereda `Administrador`)|
|**Objetivo**|Cambiar el `Contenido` de un `Componente` de la `Vista` abierta, sin publicarlo; cada cambio deja una `Versión` nueva en el historial|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|

</div>

**Inclusión de [`crearVersion()`](/RUP/02-detalle-casos-uso/crearVersion/README.md)** (`editarContenido ..> crearVersion : <<include>>`): ocurre siempre, al solicitar guardar. En la especificación aparece como el subestado `crearVersion()`; su flujo está en su propia ficha. El cambio queda sin publicar: publicarlo es una decisión aparte del `Administrador`.

## Referencias

- [Diagrama de contexto del Editor](/modelosUML/00-modelo-del-dominio/editor.puml) -- `VISTA_ABIERTO --> VISTA_ABIERTO : editarContenido()`
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/casosDeUso.puml) -- `Editor -- editarContenido` y `editarContenido ..> crearVersion : <<include>>`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml) -- `Vista "*" --> "*" Componente : se compone de`, `Componente --> Contenido : contiene`, `Editor --> Contenido : cambia`; atributos de `Contenido`: texto, idioma, título, formato
- [Flujo de publicación de contenido](/modelosUML/00-modelo-del-dominio/publicacionContenido.puml) -- "Seleccionar el Componente de la Vista que contiene el Contenido", "Editor o Administrador cambia el Contenido del Componente", "Guardar el cambio sin publicar"
- [Diagrama de estados de Versión](/modelosUML/00-modelo-del-dominio/diagramaEstadosVersion.puml) -- `[*] --> NoPublicado : el Editor cambia el Contenido`
