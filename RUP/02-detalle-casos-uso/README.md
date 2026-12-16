<div align=right>

[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=github&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_y_casos_de_uso-24292e?style=flat)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Minutas-24292e?style=flat)](/docs/minutas/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat)](/docs/evidencias/README.md) [![](https://img.shields.io/badge/-modelosUML-24292e?style=flat)](/modelosUML/README.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat)](/AI-uso.md)

</div>
# Detalle de los casos de uso

Cada caso de uso tiene su carpeta con la especificación (diagrama de estados `.puml` y su `.svg`) y una ficha `README.md` con precondición, garantías, escenario, extensiones y trazabilidad con el modelo del dominio.

El detalle amplía una transición de los [diagramas de contexto](/RUP/00-modelo-del-dominio/README.md#diagramas-de-contexto): entra y sale por los mismos estados. Verde = éxito, rojo = fallo, azul = cancelación; un fallo termina el caso de uso.

El Visitante no ve la Vista (es la plantilla del gestor): ve el Contenido publicado del Directorio o Subdirectorio abierto (`DIRECTORIOS_ABIERTO`). Por eso `abrirVista()` es solo del Editor y del Administrador.

## Acceso

| Caso de uso | Actor | Especificación |
|---|---|:-:|
| [`iniciarSesion()`](/RUP/02-detalle-casos-uso/iniciarSesion/README.md) | UsuarioNoLogueado | [svg](/RUP/02-detalle-casos-uso/iniciarSesion/iniciarSesion.svg) |
| [`abrirPanelGestor()`](/RUP/02-detalle-casos-uso/abrirPanelGestor/README.md) | Editor, Administrador | [svg](/RUP/02-detalle-casos-uso/abrirPanelGestor/abrirPanelGestor.svg) |
| [`cerrarSesion()`](/RUP/02-detalle-casos-uso/cerrarSesion/README.md) | Editor, Administrador | [svg](/RUP/02-detalle-casos-uso/cerrarSesion/cerrarSesion.svg) |

## Navegación y web pública

| Caso de uso | Actor | Especificación |
|---|---|:-:|
| [`navegar()`](/RUP/02-detalle-casos-uso/navegar/README.md) | Visitante | [svg](/RUP/02-detalle-casos-uso/navegar/navegar.svg) |
| [`gestionarPreferenciasCookies()`](/RUP/02-detalle-casos-uso/gestionarPreferenciasCookies/README.md) | Visitante | [svg](/RUP/02-detalle-casos-uso/gestionarPreferenciasCookies/gestionarPreferenciasCookies.svg) |
| [`abrirDirectorioRaiz()`](/RUP/02-detalle-casos-uso/abrirDirectorioRaiz/README.md) | Todos | [svg](/RUP/02-detalle-casos-uso/abrirDirectorioRaiz/abrirDirectorioRaiz.svg) |
| [`abrirDirectorio()`](/RUP/02-detalle-casos-uso/abrirDirectorio/README.md) | Todos | [svg](/RUP/02-detalle-casos-uso/abrirDirectorio/abrirDirectorio.svg) |
| [`abrirSubdirectorio()`](/RUP/02-detalle-casos-uso/abrirSubdirectorio/README.md) | Todos | [svg](/RUP/02-detalle-casos-uso/abrirSubdirectorio/abrirSubdirectorio.svg) |
| [`cambiarIdioma()`](/RUP/02-detalle-casos-uso/cambiarIdioma/README.md) | Visitante | [svg](/RUP/02-detalle-casos-uso/cambiarIdioma/cambiarIdioma.svg) |
| [`rellenarFormulario()`](/RUP/02-detalle-casos-uso/rellenarFormulario/README.md) | Visitante | [svg](/RUP/02-detalle-casos-uso/rellenarFormulario/rellenarFormulario.svg) |

## Estructura

| Caso de uso | Actor | Especificación |
|---|---|:-:|
| [`crearDirectorio()`](/RUP/02-detalle-casos-uso/crearDirectorio/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/crearDirectorio/crearDirectorio.svg) |
| [`eliminarDirectorio()`](/RUP/02-detalle-casos-uso/eliminarDirectorio/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/eliminarDirectorio/eliminarDirectorio.svg) |
| [`crearSubdirectorio()`](/RUP/02-detalle-casos-uso/crearSubdirectorio/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/crearSubdirectorio/crearSubdirectorio.svg) |
| [`eliminarSubdirectorio()`](/RUP/02-detalle-casos-uso/eliminarSubdirectorio/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/eliminarSubdirectorio/eliminarSubdirectorio.svg) |
| [`crearVista()`](/RUP/02-detalle-casos-uso/crearVista/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/crearVista/crearVista.svg) |
| [`eliminarVista()`](/RUP/02-detalle-casos-uso/eliminarVista/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/eliminarVista/eliminarVista.svg) |
| [`vincularVista()`](/RUP/02-detalle-casos-uso/vincularVista/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/vincularVista/vincularVista.svg) |
| [`desvincularVista()`](/RUP/02-detalle-casos-uso/desvincularVista/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/desvincularVista/desvincularVista.svg) |
| [`crearIdioma()`](/RUP/02-detalle-casos-uso/crearIdioma/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/crearIdioma/crearIdioma.svg) |
| [`vincularIdioma()`](/RUP/02-detalle-casos-uso/vincularIdioma/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/vincularIdioma/vincularIdioma.svg) |

## Edición de la vista

| Caso de uso | Actor | Especificación |
|---|---|:-:|
| [`editarVista()`](/RUP/02-detalle-casos-uso/editarVista/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/editarVista/editarVista.svg) |
| [`crearComponente()`](/RUP/02-detalle-casos-uso/crearComponente/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/crearComponente/crearComponente.svg) |
| [`editarComponente()`](/RUP/02-detalle-casos-uso/editarComponente/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/editarComponente/editarComponente.svg) |
| [`eliminarComponente()`](/RUP/02-detalle-casos-uso/eliminarComponente/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/eliminarComponente/eliminarComponente.svg) |
| [`vincularComponente()`](/RUP/02-detalle-casos-uso/vincularComponente/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/vincularComponente/vincularComponente.svg) |
| [`desvincularComponente()`](/RUP/02-detalle-casos-uso/desvincularComponente/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/desvincularComponente/desvincularComponente.svg) |

## Contenido y versiones

| Caso de uso | Actor | Especificación |
|---|---|:-:|
| [`abrirVista()`](/RUP/02-detalle-casos-uso/abrirVista/README.md) | Editor, Administrador | [svg](/RUP/02-detalle-casos-uso/abrirVista/abrirVista.svg) |
| [`añadirContenido()`](/RUP/02-detalle-casos-uso/añadirContenido/README.md) | Editor | [svg](/RUP/02-detalle-casos-uso/añadirContenido/añadirContenido.svg) |
| [`editarContenido()`](/RUP/02-detalle-casos-uso/editarContenido/README.md) | Editor | [svg](/RUP/02-detalle-casos-uso/editarContenido/editarContenido.svg) |
| [`publicarContenido()`](/RUP/02-detalle-casos-uso/publicarContenido/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/publicarContenido/publicarContenido.svg) |
| [`despublicarContenido()`](/RUP/02-detalle-casos-uso/despublicarContenido/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/despublicarContenido/despublicarContenido.svg) |
| [`eliminarContenido()`](/RUP/02-detalle-casos-uso/eliminarContenido/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/eliminarContenido/eliminarContenido.svg) |
| [`abrirVersiones()`](/RUP/02-detalle-casos-uso/abrirVersiones/README.md) | Editor | [svg](/RUP/02-detalle-casos-uso/abrirVersiones/abrirVersiones.svg) |
| [`restaurarVersion()`](/RUP/02-detalle-casos-uso/restaurarVersion/README.md) | Administrador | [svg](/RUP/02-detalle-casos-uso/restaurarVersion/restaurarVersion.svg) |
