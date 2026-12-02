# Revolution Digital internal CRM

[🇪🇸 Español](README.md) · 🇬🇧 English · [🇮🇹 Italiano](README.it.md)

A private internal panel that Revolution Digital S.A.C. built for **its own operations**: blog, market research, social content and project tracking in one place.

> **The company's own project, not client work.** It is an internal tool. It is not offered as a product or a service.
> **All screenshots use fictitious data** (names such as "Cliente Demo Alfa"). No real people, clients or research data appear.
> **The source code is not public** and is not included in this repository.

## What it does

Every item below exists in the panel and is covered by the CRM's code.

| Module | What it allows |
|---|---|
| **Blog** | Articles with SEO fields, review states (to review, draft, approved, published, discarded), legal risk and review, linked languages, and Markdown import and export for the website. |
| **Research** | Receives survey answers from the website the moment they are sent, computes the screening result, exports to CSV and Excel, and deletes expired personal data. |
| **Projects and tasks** | Projects with phases, per-project roles (owner, collaborator, observer), a "My work" view with overdue and blocked tasks, and a project health indicator. |
| **Clients** | Client list linked to projects. |
| **Social media** | Calendar of posts with approval states. |
| **Security and control** | Mandatory two-step verification with an authenticator app, five roles, an activity log, and closed lists of allowed values in the research forms. |

## Screenshots

Fictitious data, dark mode panel (interface in Spanish).

| | |
|---|---|
| ![Projects](screenshots/01-proyectos.png) | ![My work](screenshots/02-mi-trabajo.png) |
| ![Blog articles](screenshots/03-articulos-blog.png) | ![Research](screenshots/04-investigacion-respuestas.png) |
| ![Social media](screenshots/05-redes-calendario.png) | ![Clients](screenshots/06-clientes.png) |

## Technology

Laravel 13 and Filament 5 (PHP 8.3 or higher). Source: the CRM's `composer.json`.

## What this project is not

- It is not an invoicing system or an ERP, and it has no SUNAT integration.
- It is not a sales CRM with an opportunity pipeline.
- It has no public live demo: it is shown through screenshots.

## Status

In internal use at Revolution Digital. Some features (contact message inbox, research intake, blog sync) are enabled only with keys set on the server and are off by default.

---

© Revolution Digital S.A.C. All rights reserved. Screenshots and text may not be reused without permission.
