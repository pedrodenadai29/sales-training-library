# Sales Training Library

[Português (Brasil)](README.pt-BR.md) · [Automated checks](https://github.com/pedrodenadai29/sales-training-library/actions) · [Visual portfolio](https://github.com/pedrodenadai29/pedrodenadai29/blob/main/docs/portfolio-previews.md)

## Overview

Local web application for organizing training content by topic, subtopic and video. This public demonstration starts with an empty catalog and excludes internal commercial materials.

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

The original Portuguese documentation is preserved in [README.pt-BR.md](README.pt-BR.md), including additional configuration details and limitations.
