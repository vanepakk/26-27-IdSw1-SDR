<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>


# 26-27-IdSw1-SDR · Reorganización web de FUNIBER

**Unificación de la web por países y gestor web de contenidos**

*Universidad Europea del Atlántico · Ingeniería del Software I · Curso 2026–2027 · Grupo 3*

| Clienta | Organización | Rama de trabajo |
|---|---|---|
| Lucía Terán | [FUNIBER](https://www.funiber.org/) | `grupo-3` |

---

## Índice

- [Descripción del proyecto](#descripción-del-proyecto)
- [Minutas](#minutas)
- [Modelo del dominio](#modelo-del-dominio)
- [Diagramas de estados](#diagramas-de-estados)
- [Diagramas de flujo](#diagramas-de-flujo)
- [Actores y casos de uso](#actores-y-casos-de-uso)
- [Priorización](#priorización)
- [Prototipos](#prototipos)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Uso de inteligencia artificial](#uso-de-inteligencia-artificial)

---

## Descripción del proyecto

**FUNIBER** trabaja en becas, programas de máster y formación universitaria en varios países. Su web actual es demasiado rígida para hacer cambios, y cada país tiene su propio dominio (funiber.es, funiber.pt…), que compite en posicionamiento con el principal.

El proyecto recoge los requisitos para:

> **Unificar la web** bajo funiber.org, con un directorio por país.
>
> **Disponer de un gestor web** con el que el personal técnico edite componentes y contenidos.

El trabajo se organiza en dos bloques:

- **FUNIBER:** describe cómo funciona actualmente la organización.
- **GESTOR-WEB:** describe la solución propuesta.

---

## Minutas

Minutas de las reuniones de requisitado: temas tratados, vocabulario del dominio y dudas pendientes. Índice en [docs/minutas](/docs/minutas/README.md).

| Sesión | Fecha | Objetivo |
|---|---|---|
| [Sesión 1](/docs/minutas/sesion01.md) | 26/10/2026 | Primer acercamiento al problema y al contexto de FUNIBER |
| [Sesión 2](/docs/minutas/sesion02.md) | 25/11/2026 | Aclaración de dudas y propuesta del gestor web |

---

## Modelo del dominio

Conceptos del negocio expresados con el vocabulario de la clienta. Todo el detalle en [RUP/00-modelo-del-dominio](/RUP/00-modelo-del-dominio/README.md).

| Contenido | Descripción |
|---|---|
| [Primer esbozo](/docs/evidencias/primeraAproximacion/primeraIteracion.md) | Planteamiento inicial del modelo del dominio |
| [Modelo del estado actual](/docs/evidencias/README.md#estructura-existente-modelo-del-estado-actual-funiber) | Bloque FUNIBER: iteraciones del modelo actual |
| [Modelo final del estado actual](/docs/evidencias/estructuraExistente/propuestaActual/modelo-dominio-final.svg) | Iteración final del modelo actual |
| [Modelo de la solución](/docs/evidencias/README.md#estructura-existente-propuesta-de-solución-gestor-web) | Bloque GESTOR-WEB: propuesta del gestor web |
| [Modelo por bloques](/RUP/00-modelo-del-dominio/README.md#diagrama-de-clases) | Integración de ambos bloques |
| [Modelo con atributos](/RUP/00-modelo-del-dominio/DiagramaDeClases-PropuestaSolucionDividida/ModeloDeDominioAtributos.svg) | Modelo del dominio con sus atributos |
| Glosario | Pendiente de incorporar |

---

## Diagramas de estados

Ciclo de vida de las entidades principales del dominio.

| Entidad | Bloque |
|---|---|
| [Publicación](/RUP/00-modelo-del-dominio/diagramaDeEstados/diagramaEstadosPublicacion.svg) | FUNIBER |
| [Obra cultural](/RUP/00-modelo-del-dominio/diagramaDeEstados/diagramaEstadosObra-cultural.svg) | FUNIBER |
| [Versión](/RUP/00-modelo-del-dominio/diagramaDeEstados/diagramaEstadosVersion.svg) | GESTOR-WEB |

---

## Diagramas de flujo

Procesos del gestor web descritos paso a paso.

| Proceso | Bloque |
|---|---|
| [Publicación de contenido](/RUP/00-modelo-del-dominio/diagramaDeFlujo/publicacionContenido.svg) | GESTOR-WEB |
| [Adaptación de la oferta académica por país](/RUP/00-modelo-del-dominio/diagramaDeFlujo/adaptaci%C3%B3nOfertaAcad%C3%A9micaPorPa%C3%ADs.svg) | GESTOR-WEB |

---

## Actores y casos de uso

Identificación de los actores que utilizan el sistema y los objetivos de cada uno. Todo el detalle en [RUP/01-actores-casos-uso](/RUP/01-actores-casos-uso/README.md).

| Contenido | Descripción |
|---|---|
| [Diagramas de contexto](/RUP/00-modelo-del-dominio/README.md#diagramas-de-contexto) | Casos de uso disponibles para Administrador, Editor y Visitante |
| [Actores y casos de uso](/RUP/01-actores-casos-uso/README.md) | Actores del gestor web y casos de uso de cada uno |
| Casos de uso detallados | Pendiente de completar |

---

## Priorización

Orden en que se abordan los casos de uso y criterios empleados.

Pendiente de incorporar.

---

## Prototipos

Bocetos de las interfaces correspondientes a los casos de uso.

Pendiente de incorporar.

---

## Estructura del repositorio

```text
26-27-IdSw1-SDR/
├── README.md
├── AI-uso.md
├── RUP/                                   → README.md
│   ├── 00-modelo-del-dominio/             → README.md
│   │   ├── DiagramaDeClases-PropuestaSolucionDividida/
│   │   ├── diagramaDeEstados/
│   │   ├── diagramaDeFlujo/
│   │   └── diagramasDeContexto/
│   └── 01-actores-casos-uso/              → README.md
│       ├── contexto/
│       ├── iteracionFinal/
│       └── primerasIteraciones/
├── modelosUML/                            → README.md
│   ├── 00-modelo-del-dominio/
│   └── 01-casos-de-uso/
└── docs/                                  → README.md
    ├── minutas/                           → README.md
    └── evidencias/                        → README.md
```

Las imágenes (`.svg`) están en `RUP/` y sus fuentes (`.puml`) en `modelosUML/`. Cada carpeta marcada con README tiene su índice.

---

## Uso de inteligencia artificial

El uso de herramientas de inteligencia artificial durante el desarrollo del proyecto se documenta en [AI-uso.md](/AI-uso.md).
