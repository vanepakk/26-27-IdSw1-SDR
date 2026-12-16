<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > despublicarContenido()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación despublicarContenido](./despublicarContenido.svg)|
|-|
|<div align=right><sup>Código fuente: [despublicarContenido.puml](./despublicarContenido.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Retirar un `Contenido` de la web sin perderlo, para poder volver a publicarlo|
|**Tipo**|Primario|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Contenido y versiones|
|**Precondición**|`VISTA_ABIERTO`|
|**Garantía de éxito**|El `Contenido` deja de verse en la web. Se conservan su texto, sus traducciones y su historial, y se puede volver a publicar|
|**Garantía mínima**|Si no hay Contenido publicado o se cancela, no cambia nada y se vuelve a `VISTA_ABIERTO`|
|**Origen**|[Minuta de la sesión 3](/docs/minutas/sesion03.md) (minuta 2, §3: estados publicado y no publicado)|

</div>

## Escenario

**Escenario principal**

1. El Administrador solicita despublicar Contenido.
2. El Sistema presenta el Contenido publicado de la Vista, por Componente e Idioma.
3. El Administrador selecciona un Contenido.
4. El Sistema presenta el Contenido, los Países donde dejará de verse y las traducciones afectadas, y permite solicitar confirmar o cancelar.
5. El Administrador solicita confirmar.
6. El Sistema presenta el Contenido como no publicado.

**Extensiones**

- 2a. La Vista no tiene Contenido publicado: el Sistema lo presenta. Fin, sin cambios.
- 3a, 5a. El Administrador solicita cancelar. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `Versión ..> Estado { publicado, no publicado }`; en el diagrama de estados de Versión, `Publicado --> NoPublicado : el Administrador despublica`.
- `Contenido "*" -- "0..1" Contenido : traduce a`.

## Notas

- **Traducciones:** al despublicar un original se despublican también sus traducciones. Al despublicar una traducción, solo ella, y ese Idioma deja de ofrecerse en la página.
- Ejemplo: retirar un grado que este año no se oferta y volver a publicarlo el siguiente.
- Hace falta porque, sin él, lo publicado solo deja de verse si se publica otra Versión encima o se elimina, y eliminar no se puede deshacer.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml): `VISTA_ABIERTO --> VISTA_ABIERTO : despublicarContenido()`
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `despublicarContenido -- Administrador`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
- [Diagrama de estados de Versión](/modelosUML/00-modelo-del-dominio/diagramaEstadosVersion.puml)
