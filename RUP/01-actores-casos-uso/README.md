<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Actores y casos de uso

Quién usa el gestor web y qué objetivos tiene cada actor.

Los diagramas de contexto están en [Modelo del dominio → Diagramas de contexto](/RUP/00-modelo-del-dominio/README.md#diagramas-de-contexto).

---

## Actores

| Actor | Descripción |
|---|---|
| `Visitante` | Entra en la web pública sin iniciar sesión: navega por países, directorios y vistas, acepta las cookies, cambia de idioma y rellena formularios. |
| `UsuarioNoLogueado` | Todavía no ha iniciado sesión en el gestor; solo puede `iniciarSesion()`. |
| `Editor` | Inicia sesión, navega la estructura, cambia el contenido de las vistas y consulta las versiones. |
| `Administrador` | Hereda lo del Editor y además crea y elimina la estructura, edita las vistas y sus componentes, y publica y restaura versiones. |

---

## Iteración final

Carpeta: [`iteracionFinal/`](/RUP/01-actores-casos-uso/iteracionFinal)

<div align="center">

| Propuesta 1 | Propuesta 2 |
| :-: | :-: |
| ![Propuesta 1](/RUP/01-actores-casos-uso/iteracionFinal/actoresCasosUsoGestorWebPublicar-final.svg) | ![Propuesta 2](/RUP/01-actores-casos-uso/iteracionFinal/actoresCasosUsoGestorWebPanel-v2.svg) |
| <sup><i>[Fuente](/modelosUML/01-casos-de-uso/casosDeUso.puml)</i></sup> | <sup><i>[Fuente](/modelosUML/01-casos-de-uso/segundaPropuesta.puml)</i></sup> |

</div>

---

## Primeras iteraciones

Carpeta: [`primerasIteraciones/`](/RUP/01-actores-casos-uso/primerasIteraciones)

| Iteración | Imagen | Fuente |
|---|---|---|
| Primera | [svg](/RUP/01-actores-casos-uso/primerasIteraciones/primeraIteracion.svg) | [puml](/modelosUML/01-casos-de-uso/primeraIteracion.puml) |
| Segunda | [svg](/RUP/01-actores-casos-uso/primerasIteraciones/actoresCasosUso-%20segunda%20iteracion.svg) | [puml](/modelosUML/00-modelo-del-dominio/segundaIteraci%C3%B3n.puml) |
| Segunda, versión 2 | [svg](/RUP/01-actores-casos-uso/primerasIteraciones/segunaIteracion-version2.svg) | [puml](/modelosUML/01-casos-de-uso/segundaIteracion-version2.puml) |
