# CRM interno de Revolution Digital

🇪🇸 Español · [🇬🇧 English](README.en.md) · [🇮🇹 Italiano](README.it.md)

Panel interno privado que Revolution Digital S.A.C. construyó para **su propia operación**: blog, investigación de mercado, contenido en redes y seguimiento de proyectos en un solo lugar.

> **Proyecto propio de la empresa, no trabajo para un cliente.** Es una herramienta interna. No se ofrece como producto ni como servicio.
> **Todas las capturas usan datos ficticios** (nombres como «Cliente Demo Alfa»). No hay datos reales de personas, clientes ni de la investigación.
> **El código no es público** y este repositorio no lo incluye.

## Qué hace

Cada punto existe en el panel y está cubierto por el código del CRM.

| Módulo | Qué permite |
|---|---|
| **Blog** | Artículos con campos SEO, estados de revisión (por revisar, borrador, aprobado, publicado, descartado), riesgo y revisión legal, idiomas enlazados e importación y exportación a Markdown para la web. |
| **Investigación** | Recibe las respuestas de una encuesta de la web en el momento en que se envían, calcula el cribado, permite exportar a CSV y Excel y borra los datos personales vencidos. |
| **Proyectos y tareas** | Proyectos con fases, roles por proyecto (responsable, colaborador, observador), vista «Mi trabajo» con tareas retrasadas y bloqueadas, y semáforo de salud del proyecto. |
| **Clientes** | Cartera de clientes enlazada a los proyectos. |
| **Redes sociales** | Calendario de piezas con estados de aprobación. |
| **Seguridad y control** | Verificación en dos pasos obligatoria con aplicación de autenticación, cinco roles, registro de actividad y lista cerrada de valores en los formularios de investigación. |

## Capturas

Datos ficticios, panel en modo oscuro.

| | |
|---|---|
| ![Proyectos](screenshots/01-proyectos.png) | ![Mi trabajo](screenshots/02-mi-trabajo.png) |
| ![Artículos del blog](screenshots/03-articulos-blog.png) | ![Investigación](screenshots/04-investigacion-respuestas.png) |
| ![Redes sociales](screenshots/05-redes-calendario.png) | ![Clientes](screenshots/06-clientes.png) |

## Tecnología

Laravel 13 y Filament 5 (PHP 8.3 o superior). Fuente: `composer.json` del CRM.

## Lo que este proyecto no es

- No es un sistema de facturación ni un ERP, y no se integra con SUNAT.
- No es un CRM de ventas con embudo de oportunidades.
- No tiene una demo pública con acceso: se muestra con capturas.

## Estado

Panel en uso interno por Revolution Digital. Algunas funciones (bandeja de mensajes de contacto, registro de la investigación, sincronización del blog) se activan solo con claves configuradas en el servidor y están apagadas por defecto.

---

© Revolution Digital S.A.C. Todos los derechos reservados. Las capturas y los textos no se pueden reutilizar sin permiso.
