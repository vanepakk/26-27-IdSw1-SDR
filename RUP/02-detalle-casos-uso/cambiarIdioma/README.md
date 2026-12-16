<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > cambiarIdioma()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/visitante.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación cambiarIdioma](./cambiarIdioma.svg)|
|-|
|<div align=right><sup>Código fuente: [cambiarIdioma.puml](./cambiarIdioma.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Visitante`|
|**Objetivo**|Ver el mismo `Directorio` o `Subdirectorio` en otro `Idioma` que ofrece el `País`|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Web pública|
|**Precondición**|`DIRECTORIOS_ABIERTO`|
|**Garantía de éxito**|El Contenido publicado se presenta en el Idioma elegido, sin cambiar de País ni de Directorio o Subdirectorio|
|**Garantía mínima**|Si se cancela, la página sigue en el Idioma actual|
|**Origen**|[Minuta de la sesión 2](/docs/minutas/sesion02.md) §4 y §5, idiomas; [Minuta de la sesión 3](/docs/minutas/sesion03.md)|

</div>

## Escenario

**Escenario principal**

1. El Visitante solicita cambiar Idioma.
2. El Sistema presenta el Idioma actual y los Idiomas del País con la traducción publicada de todo el Contenido de esta página.
3. El Visitante selecciona un Idioma.
4. El Sistema presenta el Contenido publicado de la página en ese Idioma.

**Extensiones**

- 3a. El Visitante solicita cancelar. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `País "*" -- "1" Idioma : tiene por defecto` y `País "*" -- "*" Idioma : ofrece además`.
- `Contenido "*" -- "0..1" Contenido : traduce a`: un Idioma se ofrece en la página solo si todo su Contenido publicado tiene traducción.

## Notas

- Antes el idioma era atributo del País y cambiar de idioma era pasar al Directorio de otro País. Desde la sesión 3, el País ofrece varios Idiomas y se cambia sin salir de la página.
- **Página:** es el Directorio o Subdirectorio abierto. El Visitante no ve la Vista, solo su Contenido publicado.

## Referencias

- [Diagrama de contexto del Visitante](/modelosUML/00-modelo-del-dominio/visitante.puml): `DIRECTORIOS_ABIERTO --> DIRECTORIOS_ABIERTO : cambiarIdioma()`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
