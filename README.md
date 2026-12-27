# Offset Shadow Tech Icons

[日本語版 README](./README.ja.md)

A tool-agnostic set of tech icons. Each icon sits on a white rounded tile with a category-colored offset shadow behind it. Standalone SVGs are unlabeled square tiles, so they render the same in Figma, draw.io, Miro, PowerPoint, Google Slides, and GitHub as they do in Excalidraw, without depending on local fonts. The pack also includes container frames for grouping icons in architecture diagrams.

![Preview of all icons](./previews/all.png)

![Preview of architecture container frames](./previews/containers.png)

**Catalog:** [https://tatemaru.github.io/sketch-tech-icons/](https://tatemaru.github.io/sketch-tech-icons/)  
You can also open the same catalog from this repository at [index.html](./index.html).

## Contents

| Path | Contents |
| --- | --- |
| `svg/<category>/<id>.svg` | Standalone Offset Shadow SVG (377 icons) |
| `svg/containers/<id>.svg` | Standalone architecture container SVG (14 frames) |
| `excalidraw/<category>.excalidrawlib` | Per-category Excalidraw libraries |
| [`excalidraw/containers.excalidrawlib`](./excalidraw/containers.excalidrawlib) | Container frame library |
| [`excalidraw/all.excalidrawlib`](./excalidraw/all.excalidrawlib) | Library with every icon and container frame |
| `previews/` | Per-category and full contact-sheet previews |
| `manifest.json` | Categories, icons, and relative paths |
| [`index.html`](./index.html) | Static catalog with search, category filters, and SVG copy/download |

### Library downloads

- [All icons and containers (`all.excalidrawlib`)](./excalidraw/all.excalidrawlib)
- [Container frames (`containers.excalidrawlib`)](./excalidraw/containers.excalidrawlib)

Category libraries:

- [General](./excalidraw/general.excalidrawlib) (`general`)
- [Languages & Frameworks](./excalidraw/languages.excalidrawlib) (`languages`)
- [Web Servers, Proxies & Messaging](./excalidraw/web-middleware.excalidrawlib) (`web-middleware`)
- [Databases, Caches & Search](./excalidraw/databases.excalidrawlib) (`databases`)
- [Containers, CI/CD & Observability](./excalidraw/devops-infra.excalidrawlib) (`devops-infra`)
- [Cloud Platforms & Core Services](./excalidraw/cloud.excalidrawlib) (`cloud`)
- [AWS](./excalidraw/aws.excalidrawlib) (`aws`)
- [Google Cloud](./excalidraw/gcp.excalidrawlib) (`gcp`)
- [Azure](./excalidraw/azure.excalidrawlib) (`azure`)
- [Operating Systems](./excalidraw/os.excalidrawlib) (`os`)
- [SaaS & Tools](./excalidraw/saas-tools.excalidrawlib) (`saas-tools`)
- [AI / LLM / ML](./excalidraw/ai-ml.excalidrawlib) (`ai-ml`)

## Categories

| ID | Contents | Count | Shadow color |
| --- | --- | ---: | --- |
| `general` | General | 20 | `#cbd5e1` |
| `languages` | Languages & Frameworks | 40 | `#74c0fc` |
| `web-middleware` | Web Servers, Proxies & Messaging | 32 | `#63e6be` |
| `databases` | Databases, Caches & Search | 35 | `#ffc078` |
| `devops-infra` | Containers, CI/CD & Observability | 36 | `#d0bfff` |
| `cloud` | Cloud Platforms & Core Services | 12 | `#99e9f2` |
| `aws` | AWS | 85 | `#ffb4a2` |
| `gcp` | Google Cloud | 22 | `#c7d2fe` |
| `azure` | Azure | 22 | `#99f6e4` |
| `os` | Operating Systems | 18 | `#d9f99d` |
| `saas-tools` | SaaS & Tools | 19 | `#fecdd3` |
| `ai-ml` | AI / LLM / ML | 36 | `#f5d0fe` |
| `containers` | Containers | 14 | `#cbd5e1` |

## Usage

### Excalidraw

1. Open [Excalidraw](https://excalidraw.com/)
2. In the library panel, choose **Load library**
3. Select [`excalidraw/all.excalidrawlib`](./excalidraw/all.excalidrawlib) or a category file

Imported icons include the white tile, category-colored shadow, line glyph, and label. Load [`excalidraw/containers.excalidrawlib`](./excalidraw/containers.excalidrawlib) for container frames, then resize them on the canvas.

### Figma

1. Drag and drop `svg/<category>/<id>.svg` onto the canvas
2. Scale as needed. The SVG stays editable as vectors
3. If you need a label, add a text layer in Figma

### draw.io / diagrams.net

1. Use **File → Import**, or drop the SVG onto the canvas
2. Place it as a shape and connect it with connectors

### Miro

Drop the SVG file onto the board, or upload it as an image.

### PowerPoint / Google Slides

1. Insert `svg/<category>/<id>.svg` onto the slide
2. In PowerPoint, you can use **Convert to Shape** after inserting to adjust color and size further
3. Standalone SVGs contain no text, so slide font settings will not break labels

### GitHub / Markdown

```md
![PHP](./svg/languages/php.svg)
```

## GitHub Pages

Browse the catalog at [https://tatemaru.github.io/sketch-tech-icons/](https://tatemaru.github.io/sketch-tech-icons/).

If you publish this directory as the repository root (or `/docs`), `index.html` becomes the catalog site. Every link is relative, so the catalog also works from a subpath such as `https://<user>.github.io/<repo>/`. Search matches icon names, IDs, and categories, plus aliases such as `k8s` and `pg`. Search state can be shared with `?q=` and `?category=`.

## License and attribution

- SVG data from **[Simple Icons](https://simpleicons.org/)** is released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Check the package license and each brand's trademarks and guidelines in the [Simple Icons Disclaimer](https://github.com/simple-icons/simple-icons/blob/develop/DISCLAIMER.md). CC0 does not waive trademark rights in brand logos.
- SVGs derived from **[Devicon](https://github.com/devicons/devicon)** are released under the [MIT License](https://github.com/devicons/devicon/blob/master/LICENSE).
- Names and logos such as PHP, Nginx, Apache, MySQL, PostgreSQL, Redis, AWS, and Azure are trademarks of their respective owners. The icons are for identification only and do not imply endorsement or affiliation with those brands.
