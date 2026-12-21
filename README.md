# Sales Training Library

![HTML](https://img.shields.io/badge/HTML-16324F?style=flat-square) ![CSS](https://img.shields.io/badge/CSS-096B66?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-365B89?style=flat-square)

[Português (Brasil)](README.pt-BR.md) · [Automated checks](https://github.com/pedrodenadai29/sales-training-library/actions) · [Visual portfolio](https://github.com/pedrodenadai29/pedrodenadai29/blob/main/docs/portfolio-previews.md)

## Overview

Local web application for organizing training content by topic, subtopic and video. This public demonstration starts with an empty catalog and excludes internal commercial materials.

## Worked example

The library organizes short clips around sales tasks. Similar questions can require different procedures depending on the scope of the change.

| Scenario | How to read it |
| --- | --- |
| Discount on one part | Orders → Discounts → Apply an item discount. |
| Discount across an order | Orders → Discounts → Apply a header discount. |

## How do I build a quick reference library?

1. In local administration, choose a storage folder. Create a topic such as **Orders** and a subtopic such as **Discounts**.
2. Add an authorized clip covering one task. In the viewer, search by subject or browse from topic to subtopic to video.
3. Test playback in the intended browser. The empty starter catalog depends on the content and permissions of the selected folder.

## Workflow

```mermaid
flowchart TD
    A["Topic"] --> B["Subtopic"]
    B --> D["Video"]
    C["Search"] --> D
    E["Local folder"] --> D
```

**Explore the code** · [treinamento.html](treinamento.html)

## Features

- Topic/subtopic navigation and search; playback of user-added content.
- Responsive light/dark interface.
- Local administration of topics, subtopics and videos; browser-selected storage folder.
- Administrative session expiry and local hash verification.

## Visual demonstration

![Sales training — empty demonstration library](docs/demo-preview.jpg)

Reviewed local interface without internal training content.

## Technology stack

HTML, CSS, JavaScript and browser file-system/storage capabilities.

## Installation and usage

Open `treinamento.html` in a modern browser. For administration and folder access, use Chrome or Edge in a secure context (localhost or HTTPS). Alternatively, with Python 3 installed:

```bash
python -m http.server 8000
```

Open `http://localhost:8000/treinamento.html`. The public local demonstration account is documented in the Portuguese README; it must not be reused for operational systems.

## Data, security and limitations

The catalog is empty; internal procedures, videos, presentations, pricing, customer and commercial records are not distributed. Include only content authorized for publication. Browser folder permissions and local authentication are not secure multi-user corporate access control.

## Project documentation

[External assets policy](docs/ASSETS_EXTERNOS.md) · [Project context](PROJECT_CONTEXT.md) · [Changelog](CHANGELOG.md) · [Security](SECURITY.md)
