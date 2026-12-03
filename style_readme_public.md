# Style Guide for Public Repository READMEs

Requirements for public repositories, based on `browser-camoufox` and
`browser-chrome` conventions.

## Badge tags (shields.io)

Place under the title heading, before the description, one badge per line:

````markdown
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Image-2496ED?style=flat-square&logo=docker&logoColor=white)](Dockerfile)
[![Browser](https://img.shields.io/badge/Browser-Chromium-0098EA?style=flat-square)](https://www.chromium.org)
[![Buy me a TON](https://img.shields.io/badge/Buy%20me%20a%20TON-0098EA?style=flat-square)](#support)
````

Badges required:

- License (MIT)
- Docker Image (links to `Dockerfile`)
- Tech stack (e.g. Browser-Chromium)
- Buy me a TON (links to `#support`)

## Table of contents

Add `## Table of contents` after the description with anchor links to every
`##` section:

````markdown
## Table of contents

- [Features](#features)
- [Quick Start](#quick-start)
- [Support](#support)
````

Anchors use lowercase heading text, spaces replaced with `-`.

## Support section

End the README with a Support block:

````markdown
## Support

<p align="center">
  <a href="https://tonviewer.com/UQCcbp-mue-7HTjDNQ_ZrKtg-tUxIFu817APmItjXasiBGP3">
    <img src="https://img.shields.io/badge/Buy%20me%20a%20TON-0098EA?style=for-the-badge">
  </a>
</p>

<p align="center">
  If this tool helps you, consider buying me a coffee! ☕
</p>
````

## Linting

Badges and `<p align="center">` exceed the 80-char line limit and use inline
HTML, so the `.markdownlint.json` config must disable those rules:

```json
{
  "MD013": false,
  "MD033": false,
  "MD045": false
}
```
