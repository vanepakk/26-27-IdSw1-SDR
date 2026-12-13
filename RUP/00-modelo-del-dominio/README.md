<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>

# Modelo del dominio

Conceptos del negocio con el vocabulario de la clienta, en dos bloques: **FUNIBER** (cómo funciona hoy) y **GESTOR-WEB** (solución propuesta).

**Contenido:** [Diagrama de clases](#diagrama-de-clases) · [Diagramas de estados](#diagramas-de-estados) · [Diagramas de flujo](#diagramas-de-flujo) · [Diagramas de contexto](#diagramas-de-contexto)

---

## Diagrama de clases

Carpeta: [`DiagramaDeClases-PropuestaSolucionDividida/`](/RUP/00-modelo-del-dominio/DiagramaDeClases-PropuestaSolucionDividida)

<div align="center">

| Modelo del dominio con atributos |
|:-:|
| ![Modelo del dominio con atributos](/RUP/00-modelo-del-dominio/DiagramaDeClases-PropuestaSolucionDividida/ModeloDeDominioAtributos.svg) |
| <sup><i>Fuente: [ModeloDeDominioAtributos.puml](/modelosUML/00-modelo-del-dominio/ModeloDeDominioAtributos.puml)</i></sup> |

| Transcripción del modelo por bloques |
|:-:|
| ![Transcripción del modelo por bloques](/RUP/00-modelo-del-dominio/DiagramaDeClases-PropuestaSolucionDividida/ModeloDeDominioTranscripcion.svg) |
| <sup><i>Fuente: [ModeloDeDominioTranscripcion.puml](/modelosUML/00-modelo-del-dominio/ModeloDeDominioTranscripcion.puml)</i></sup> |

</div>

---

## Diagramas de estados

Carpeta: [`diagramaDeEstados/`](/RUP/00-modelo-del-dominio/diagramaDeEstados)

<div align="center">

| Publicación · FUNIBER | Obra cultural · FUNIBER | Versión · GESTOR-WEB |
| :-: | :-: | :-: |
| ![Publicación · FUNIBER](/RUP/00-modelo-del-dominio/diagramaDeEstados/diagramaEstadosPublicacion.svg) | ![Obra cultural · FUNIBER](/RUP/00-modelo-del-dominio/diagramaDeEstados/diagramaEstadosObra-cultural.svg) | ![Versión · GESTOR-WEB](/RUP/00-modelo-del-dominio/diagramaDeEstados/diagramaEstadosVersion.svg) |
| <sup><i>[Fuente](/modelosUML/00-modelo-del-dominio/diagramaEstadosPublicacion.puml)</i></sup> | <sup><i>[Fuente](/modelosUML/00-modelo-del-dominio/diagramaEstadosObra-cultural.puml)</i></sup> | <sup><i>[Fuente](/modelosUML/00-modelo-del-dominio/diagramaEstadosVersion.puml)</i></sup> |

</div>

---

## Diagramas de flujo

Carpeta: [`diagramaDeFlujo/`](/RUP/00-modelo-del-dominio/diagramaDeFlujo)

<div align="center">

| Publicación de contenido · GESTOR-WEB |
|:-:|
| ![Publicación de contenido · GESTOR-WEB](/RUP/00-modelo-del-dominio/diagramaDeFlujo/publicacionContenido.svg) |
| <sup><i>Fuente: [publicacionContenido.puml](/modelosUML/00-modelo-del-dominio/publicacionContenido.puml)</i></sup> |

| Adaptación de la oferta académica por país · GESTOR-WEB |
|:-:|
| ![Adaptación de la oferta académica por país · GESTOR-WEB](/RUP/00-modelo-del-dominio/diagramaDeFlujo/adaptaci%C3%B3nOfertaAcad%C3%A9micaPorPa%C3%ADs.svg) |
| <sup><i>Fuente: [adaptaciónOfertaAcadémicaPorPaís.puml](/modelosUML/00-modelo-del-dominio/adaptaci%C3%B3nOfertaAcad%C3%A9micaPorPa%C3%ADs.puml)</i></sup> |

</div>

---

## Diagramas de contexto

Carpeta: [`diagramasDeContexto/`](/RUP/00-modelo-del-dominio/diagramasDeContexto)

### Iteración final

<div align="center">

| General |
|:-:|
| ![General](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/ultimaIteracion.svg) |
| <sup><i>Fuente: [iteracionFinal.puml](/modelosUML/00-modelo-del-dominio/iteracionFinal.puml)</i></sup> |

| Administrador | Editor | Visitante |
| :-: | :-: | :-: |
| ![Administrador](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/admin.svg) | ![Editor](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/editor.svg) | ![Visitante](/RUP/00-modelo-del-dominio/diagramasDeContexto/iteracionFinal/visitante.svg) |
| <sup><i>[Fuente](/modelosUML/00-modelo-del-dominio/administrador.puml)</i></sup> | <sup><i>[Fuente](/modelosUML/00-modelo-del-dominio/editor.puml)</i></sup> | <sup><i>[Fuente](/modelosUML/00-modelo-del-dominio/visitante.puml)</i></sup> |

</div>

### Iteraciones anteriores

| Iteración | Diagrama | Imagen | Fuente |
|---|---|---|---|
| 1 | General | [svg](/RUP/00-modelo-del-dominio/diagramasDeContexto/primeraIteracion/DiagramaDeContexto000.svg) | [puml](/modelosUML/00-modelo-del-dominio/DiagramaDeContexto000.puml) |
| 1 | Administrador | [svg](/RUP/00-modelo-del-dominio/diagramasDeContexto/primeraIteracion/DiagramaDeContexto001-ActorAdministrador.svg) | [puml](/modelosUML/00-modelo-del-dominio/DiagramaDeContexto001-ActorAdministrador) |
| 1 | Editor | [svg](/RUP/00-modelo-del-dominio/diagramasDeContexto/primeraIteracion/DiagramaDeContexto001-ActorEditor.svg) | [puml](/modelosUML/00-modelo-del-dominio/DiagramaDeContexto001-ActorEditor.puml) |
| 1 | Usuario | [svg](/RUP/00-modelo-del-dominio/diagramasDeContexto/primeraIteracion/DiagramaDeContexto001-ActorUsuario.svg) | [puml](/modelosUML/00-modelo-del-dominio/DiagramaDeContexto001-ActorUsuario.puml) |
| 2 | General | [svg](/RUP/00-modelo-del-dominio/diagramasDeContexto/segundaIteracion/segunda%20iteracion.svg) | [puml](/modelosUML/01-casos-de-uso/segundaIteracion.puml) |
| 3 | General | [svg](/RUP/00-modelo-del-dominio/diagramasDeContexto/terceraIteracion/DiagramaDeContexto000-tercera%20iteracion.svg) | [puml](/modelosUML/00-modelo-del-dominio/DiagramaDeContexto000-terceraIteracion.puml) |
| 3 | Administrador | [svg](/RUP/00-modelo-del-dominio/diagramasDeContexto/terceraIteracion/diagramaContextoAdministrador-%20tercera%20iteracion.svg) | [puml](/modelosUML/00-modelo-del-dominio/diagramaContextoAdministrador-terceraIteracion.puml) |
| 3 | Editor | [svg](/RUP/00-modelo-del-dominio/diagramasDeContexto/terceraIteracion/diagramaContextoEditor-%20tercera%20iteracion.svg) | [puml](/modelosUML/00-modelo-del-dominio/diagramaContextoEditor-terceraIteracion) |
| 3 | Visitante | [svg](/RUP/00-modelo-del-dominio/diagramasDeContexto/terceraIteracion/diagramaContextoVisitante%20-%20tercera%20iteracion.svg) | [puml](/modelosUML/00-modelo-del-dominio/diagramaContextoVisitante-terceraIteracion.puml) |
