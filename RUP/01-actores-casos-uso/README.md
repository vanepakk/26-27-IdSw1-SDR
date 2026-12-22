<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Actores y casos de uso

Quién usa el gestor web y qué objetivos tiene cada actor.

---

## Actores

| Actor | Descripción |
|---|---|
| `Visitante` | Entra en la web sin iniciar sesión: navega por países, directorios y subdirectorios, gestiona las cookies, cambia de idioma y rellena formularios. También puede iniciar sesión. |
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

---

## Diagramas de contexto

Carpeta: [`contexto/`](/RUP/01-actores-casos-uso/contexto)

### Iteración final

<div align="center">

| Administrador | Editor | Visitante |
| :-: | :-: | :-: |
| ![Administrador](/RUP/01-actores-casos-uso/contexto/iteracionFinal/admin.svg) | ![Editor](/RUP/01-actores-casos-uso/contexto/iteracionFinal/editor.svg) | ![Visitante](/RUP/01-actores-casos-uso/contexto/iteracionFinal/visitante.svg) |
| <sup><i>[Fuente](/modelosUML/01-casos-de-uso/contexto/administrador.puml)</i></sup> | <sup><i>[Fuente](/modelosUML/01-casos-de-uso/contexto/editor.puml)</i></sup> | <sup><i>[Fuente](/modelosUML/01-casos-de-uso/contexto/visitante.puml)</i></sup> |

</div>

### Iteraciones anteriores

| Iteración | Diagrama | Imagen | Fuente |
|---|---|---|---|
| 1 | General | [svg](/RUP/01-actores-casos-uso/contexto/primeraIteracion/DiagramaDeContexto000.svg) | [puml](/modelosUML/01-casos-de-uso/contexto/DiagramaDeContexto000.puml) |
| 1 | Administrador | [svg](/RUP/01-actores-casos-uso/contexto/primeraIteracion/DiagramaDeContexto001-ActorAdministrador.svg) | [puml](/modelosUML/01-casos-de-uso/contexto/DiagramaDeContexto001-ActorAdministrador) |
| 1 | Editor | [svg](/RUP/01-actores-casos-uso/contexto/primeraIteracion/DiagramaDeContexto001-ActorEditor.svg) | [puml](/modelosUML/01-casos-de-uso/contexto/DiagramaDeContexto001-ActorEditor.puml) |
| 1 | Usuario | [svg](/RUP/01-actores-casos-uso/contexto/primeraIteracion/DiagramaDeContexto001-ActorUsuario.svg) | [puml](/modelosUML/01-casos-de-uso/contexto/DiagramaDeContexto001-ActorUsuario.puml) |
| 2 | General | [svg](/RUP/01-actores-casos-uso/contexto/segundaIteracion/segunda%20iteracion.svg) | [puml](/modelosUML/01-casos-de-uso/contexto/segundaIteracion.puml) |
| 3 | General | [svg](/RUP/01-actores-casos-uso/contexto/terceraIteracion/DiagramaDeContexto000-tercera%20iteracion.svg) | [puml](/modelosUML/01-casos-de-uso/contexto/DiagramaDeContexto000-terceraIteracion.puml) |
| 3 | Administrador | [svg](/RUP/01-actores-casos-uso/contexto/terceraIteracion/diagramaContextoAdministrador-%20tercera%20iteracion.svg) | [puml](/modelosUML/01-casos-de-uso/contexto/diagramaContextoAdministrador-terceraIteracion.puml) |
| 3 | Editor | [svg](/RUP/01-actores-casos-uso/contexto/terceraIteracion/diagramaContextoEditor-%20tercera%20iteracion.svg) | [puml](/modelosUML/01-casos-de-uso/contexto/diagramaContextoEditor-terceraIteracion) |
| 3 | Visitante | [svg](/RUP/01-actores-casos-uso/contexto/terceraIteracion/diagramaContextoVisitante%20-%20tercera%20iteracion.svg) | [puml](/modelosUML/01-casos-de-uso/contexto/diagramaContextoVisitante-terceraIteracion.puml) |
| 4 | General | [svg](/RUP/01-actores-casos-uso/contexto/cuartaIteracion/ultimaIteracion.svg) | [puml](/modelosUML/01-casos-de-uso/contexto/iteracionFinal.puml) |
