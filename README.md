<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Detalle_de_casos_de_uso-24292e?style=flat)](/RUP/02-detalle-casos-uso/README.md)

</div>

# 26-27-IdSw1-SDR · Reorganización web de FUNIBER

## Índice

1. [Modelo del dominio](#1-modelo-del-dominio)
2. [Diagramas de contexto](#2-diagramas-de-contexto)
3. [Actores y casos de uso](#3-actores-y-casos-de-uso)
4. [Priorización](#4-priorización)
5. [Detalle de los casos de uso](#5-detalle-de-los-casos-de-uso)
6. [Minutas](#6-minutas)
7. [Estructura del repositorio](#7-estructura-del-repositorio)
8. [Uso de inteligencia artificial](#8-uso-de-inteligencia-artificial)
9. [Sobre el proyecto](#9-sobre-el-proyecto)

---

## 1. Modelo del dominio

Conceptos del negocio con el vocabulario de la clienta.

| Diagrama | Qué muestra |
|---|---|
| [Diagrama de clases](/RUP/00-modelo-del-dominio/README.md#diagrama-de-clases) | Bloques FUNIBER (cómo funciona hoy) y GESTOR-WEB (la solución) |
| [Diagramas de estados](/RUP/00-modelo-del-dominio/README.md#diagramas-de-estados) | Ciclo de vida de Publicación, Obra cultural y Versión |
| [Diagramas de flujo](/RUP/00-modelo-del-dominio/README.md#diagramas-de-flujo) | Publicación de contenido y adaptación de la oferta por país |

---

## 2. Diagramas de contexto

Estados del sistema y casos de uso que llevan de uno a otro, para cada actor.

**[Ver los diagramas de contexto](/RUP/00-modelo-del-dominio/README.md#diagramas-de-contexto)**: general, Administrador, Editor y Visitante.

---

## 3. Actores y casos de uso

Quién usa el sistema y qué objetivos tiene.

**[Ver actores y diagrama de casos de uso](/RUP/01-actores-casos-uso/README.md)**: Visitante, UsuarioNoLogueado, Editor y Administrador.

---

## 4. Priorización

Orden en que se abordan los casos de uso y criterios empleados.

*Pendiente.*

---

## 5. Detalle de los casos de uso

Un diagrama de estados y una ficha por caso de uso (precondición, garantías, escenario y trazabilidad con el modelo del dominio).

**[Ver el detalle de los casos de uso](/RUP/02-detalle-casos-uso/README.md)**

---

## 6. Minutas

Reuniones de requisitado con la clienta.

| Sesión | Fecha | Tema |
|---|---|---|
| [Sesión 1](/docs/minutas/sesion01.md) | 26/10/2026 | Primer acercamiento a FUNIBER |
| [Sesión 2](/docs/minutas/sesion02.md) | 25/11/2026 | Dudas y propuesta del gestor web |
| [Sesión 3](/docs/minutas/sesion03.md) | 15/12/2026 | Publicación del contenido, vistas compartidas e idiomas |

---

## 7. Estructura del repositorio

```text
26-27-IdSw1-SDR/
├── README.md
├── AI-uso.md
├── RUP/                         imágenes (.svg) y fichas
│   ├── 00-modelo-del-dominio/   clases, estados, flujo y contexto
│   ├── 01-actores-casos-uso/    diagrama de casos de uso
│   └── 02-detalle-casos-uso/    una carpeta por caso de uso
├── modelosUML/                  fuentes PlantUML (.puml)
│   ├── 00-modelo-del-dominio/
│   └── 01-casos-de-uso/
└── docs/
    ├── minutas/                 reuniones con la clienta
    └── evidencias/              iteraciones anteriores
```

---

## 8. Uso de inteligencia artificial

Se documenta en [AI-uso.md](/AI-uso.md).

---

## 9. Sobre el proyecto

FUNIBER quiere **unificar su web** bajo funiber.org, con un directorio por país, y **disponer de un gestor web** con el que su personal técnico edite componentes y contenido.

| Clienta | Organización | Grupo | Asignatura |
|---|---|---|---|
| Lucía Terán | [FUNIBER](https://www.funiber.org/) | Grupo 3 | Ingeniería del Software I · Universidad Europea del Atlántico · 2026–2027 |