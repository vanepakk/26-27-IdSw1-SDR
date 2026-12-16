<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > crearIdioma()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación crearIdioma](./crearIdioma.svg)|
|-|
|<div align=right><sup>Código fuente: [crearIdioma.puml](./crearIdioma.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Administrador`|
|**Objetivo**|Dar de alta un `Idioma` en el gestor para que los `País` puedan ofrecerlo|
|**Tipo**|Primario|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Panel del gestor › Estructura|
|**Precondición**|`PAISES_ABIERTO`|
|**Garantía de éxito**|El `Idioma` existe, pero ningún `País` lo ofrece todavía|
|**Garantía mínima**|Si falta el nombre, ya existe o se cancela, no se crea nada y se vuelve a `PAISES_ABIERTO`|
|**Origen**|[Minuta de la sesión 2](/docs/minutas/sesion02.md) §5: «crea los idiomas a nivel de gestor»|

</div>

## Escenario

**Escenario principal**

1. El Administrador solicita crear Idioma.
2. El Sistema presenta los Idiomas que ya existen y la solicitud de nombre, y permite solicitar crear.
3. El Administrador introduce el nombre y solicita crear.
4. El Sistema presenta la lista con el Idioma nuevo.

**Extensiones**

- 4a. Falta el nombre o el Idioma ya existe: el Sistema presenta mensaje de rechazo. Fin, no se crea.
- 3a. El Administrador solicita cancelar. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `Administrador "1" --> "*" Idioma : crea`.
- `Idioma { nombre }`.

## Referencias

- [Diagrama de contexto del Administrador](/modelosUML/00-modelo-del-dominio/administrador.puml): `PAISES_ABIERTO --> PAISES_ABIERTO : crearIdioma()`
- [Actores y casos de uso (iteración final)](/modelosUML/01-casos-de-uso/segundaPropuesta.puml): `crearIdioma -- Administrador`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
