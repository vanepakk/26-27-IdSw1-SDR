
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

Minutas de las reuniones de requisitado: temas tratados, vocabulario del dominio y dudas pendientes.

| Sesión | Fecha | Objetivo |
|---|---|---|
| [Sesión 1](minutas/sesion01.md) | 26/10/2026 | Primer acercamiento al problema y al contexto de FUNIBER |
| [Sesión 2](minutas/sesion02.md) | 25/11/2026 | Aclaración de dudas y propuesta del gestor web |

---

## Modelo del dominio

Conceptos del negocio expresados con el vocabulario de la clienta.

| Contenido | Descripción |
|---|---|
| [Primer esbozo](modelos/primeraIteracion.md) | Planteamiento inicial del modelo del dominio |
| [Modelo del estado actual](modelos/propuestaActual/) | Bloque FUNIBER: funcionamiento actual de la organización y sus iteraciones |
| [Modelo final del estado actual](modelos/propuestaActual/modelo-dominio-final.svg) | Iteración final del modelo actual |
| [Modelo de la solución](modelos/propuestaSoluci%C3%B3n/) | Bloque GESTOR-WEB: propuesta del gestor web |
| [Modelo por bloques](modelos/propuestaSolucionDividida/) | Integración de ambos bloques |
| [Modelo con atributos](modelos/propuestaSolucionDividida/ModeloDeDominioAtributos.svg) | Modelo del dominio con sus atributos |
| Glosario | Pendiente de incorporar |

---

## Diagramas de estados

Ciclo de vida de las entidades principales del dominio.

| Entidad | Bloque |
|---|---|
| [Publicación](https://github.com/vanepakk/26-27-IdSw1-SDR/blob/feature/diagramas-de-estados/documentos/modeloDeDominio/diagramaDeEstados/diagramaEstadosPublicacion.svg) | FUNIBER |
| [Obra cultural](https://github.com/vanepakk/26-27-IdSw1-SDR/blob/feature/diagramas-de-estados/documentos/modeloDeDominio/diagramaDeEstados/diagramaEstadosObra-cultural.svg) | FUNIBER |
| [Versión](https://github.com/vanepakk/26-27-IdSw1-SDR/blob/feature/diagramas-de-estados/documentos/modeloDeDominio/diagramaDeEstados/diagramaEstadosVersion.svg) | GESTOR-WEB |

Pendiente de integración y reubicación definitiva.

---

## Diagramas de flujo

Procesos del gestor web descritos paso a paso.

| Proceso | Bloque |
|---|---|
| [Publicación de contenido](modelos/diagramaDeFlujo/publicacionContenido.svg) | GESTOR-WEB |
| [Adaptación de la oferta académica por país](modelos/diagramaDeFlujo/adaptaci%C3%B3nOfertaAcad%C3%A9micaPorPa%C3%ADs.svg) | GESTOR-WEB |

---

## Actores y casos de uso

Identificación de los actores que utilizan el sistema y los objetivos de cada uno.

| Contenido | Descripción |
|---|---|
| [Diagramas de contexto](https://github.com/vanepakk/26-27-IdSw1-SDR/tree/feature/diagramas-de-contexto/documentos/modeloDeDominio/diagramasDeContexto) | Casos de uso disponibles para Administrador, Editor y Usuario |
| [Actores y casos de uso](https://github.com/vanepakk/26-27-IdSw1-SDR/blob/feature/priorizar-casos-de-uso/documentos/casosDeUso/actoresCasosUsoGestorWeb.svg) | Actores del gestor web y casos de uso de cada uno |
| Casos de uso detallados | Pendiente de completar |

Los diagramas de contexto se incorporarán a `casos-de-uso/contexto/` tras la integración de la rama correspondiente.

---

## Priorización

Orden en que se abordan los casos de uso y criterios empleados.

- [Propuesta de priorización](https://github.com/vanepakk/26-27-IdSw1-SDR/tree/feature/priorizar-casos-de-uso/documentos/casosDeUso).

Pendiente de integración definitiva.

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
├── minutas/
│   ├── sesion01.md
│   └── sesion02.md
├── modelos/
│   ├── primeraIteracion.md
│   ├── 1erEsbozoMdD.svg
│   ├── propuestaActual/
│   ├── propuestaSolución/
│   ├── propuestaSolucionDividida/
│   ├── diagramaDeEstados/
│   └── diagramaDeFlujo/
└── casos-de-uso/
    └── contexto/
```

La estructura del repositorio y los enlaces del README se mantendrán actualizados conforme avance el proyecto y se incorporen los nuevos entregables.

---

## Uso de inteligencia artificial

El uso de herramientas de inteligencia artificial durante el desarrollo del proyecto se documenta en [AI-uso.md](AI-uso.md).
