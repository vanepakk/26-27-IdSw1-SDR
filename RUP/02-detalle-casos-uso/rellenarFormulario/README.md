<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Gestor web FUNIBER > rellenarFormulario()

|[🏠️](/README.md)|[DdC](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/visitante.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
|-|-|-|-|-|-|-|

<div align=center>

|![Especificación rellenarFormulario](./rellenarFormulario.svg)|
|-|
|<div align=right><sup>Código fuente: [rellenarFormulario.puml](./rellenarFormulario.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Visitante`|
|**Objetivo**|Pedir información a FUNIBER rellenando el `Formulario de información` publicado en el `Directorio` o `Subdirectorio` abierto|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Paquete**|Web pública|
|**Precondición**|`DIRECTORIOS_ABIERTO`, y el `Directorio` o `Subdirectorio` abierto muestra un `Componente` de tipo `formulario` con `Contenido` publicado|
|**Garantía de éxito**|Queda registrado el `Formulario de información` con su fecha de solicitud|
|**Garantía mínima**|Si falta un dato, no es válido o se cancela, no se envía nada y se sigue en `DIRECTORIOS_ABIERTO`|
|**Origen**|[Minuta de la sesión 2](/docs/minutas/sesion02.md) §3, captación de alumnos y formularios|

</div>

## Escenario

**Escenario principal**

1. El Visitante solicita rellenar el Formulario de información.
2. El Sistema presenta solicitud de nombre de contacto, correo electrónico, teléfono de contacto y consulta, y permite solicitar enviar.
3. El Visitante introduce los datos y solicita enviar.
4. El Sistema presenta confirmación de envío.

**Extensiones**

- 4a. Falta un dato o no es válido: el Sistema presenta mensaje de rechazo. Fin, no se envía; se reintenta invocando de nuevo el caso de uso.
- 3a. El Visitante solicita cancelar. Fin, sin cambios.

## Trazabilidad con el modelo del dominio

- `Usuario --> Formulario de información : rellena`.
- `Componente ..> Tipo de componente { formulario }`.

## Notas

- **El Visitante no ve la Vista:** el formulario es Contenido publicado de un Componente de tipo formulario; el Visitante lo ve y lo rellena desde el Directorio o Subdirectorio, sin abrir la Vista.

## Referencias

- [Diagrama de contexto del Visitante](/modelosUML/00-modelo-del-dominio/visitante.puml): `DIRECTORIOS_ABIERTO --> DIRECTORIOS_ABIERTO : rellenarFormulario()`
- [Modelo del dominio](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)
