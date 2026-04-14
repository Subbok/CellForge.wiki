# Writing Typst Templates

CellForge exports notebooks to PDF using [Typst](https://typst.app). You can
create custom templates that control the layout, fonts, and styling of the
exported document.

---

## Quick start

1. Create a `.typ` file with `{{content}}` where notebook cells go
2. Upload it via **Settings → PDF Export Templates → Upload template**
3. Export any notebook → select your template → fill in variables → export

## Minimal template

```typst
#set page(paper: "a4", margin: 2cm)
#set text(font: "New Computer Modern", size: 11pt)

{{content}}
```

`{{content}}` is replaced with the compiled notebook body (code blocks,
outputs, markdown, charts, etc.).

## Variables

Define a `#let config = (...)` block with string fields — each becomes
an editable field in the export dialog:

```typst
#let config = (
  author: "",
  course: "",
  date: "{{today}}",
)

= #config.course
_by #config.author — #config.date_

{{content}}
```

Special placeholders:
- `{{today}}` → current date in `DD.MM.YYYY` format
- `{{title}}` → first `# Heading` from the notebook

### Asset variables

If a template variable name contains `logo`, `image`, or `asset`,
the export dialog renders a file picker (dropdown of images uploaded as
template assets) instead of a plain text field. The variable value is
set to the selected filename (e.g. `"logo.png"`).

```typst
#let config = (
  logo: "",        // ← shows file picker in export dialog
  author: "",      // ← shows text input
)

#if config.logo != "" {
  #image(config.logo, height: 2cm)
}
```

## Assets (images, fonts)

Templates can include asset files. When uploading, select both the `.typ`
file and any assets (images, custom fonts). They'll be stored together
in the template directory.

Reference them by filename in your template:

```typst
#image("logo.png", height: 2.5cm)
```

## Template with title page

```typst
#let config = (
  title: "",
  author: "",
  date: "{{today}}",
)

#set page(margin: 2.5cm)
#set text(font: "New Computer Modern", size: 11pt)

// Title page
#align(center)[
  #v(1fr)
  #text(size: 24pt, weight: "bold")[#config.title]
  #v(1cm)
  #text(size: 14pt)[#config.author]
  #v(1fr)
  #text(size: 11pt)[#config.date]
]
#pagebreak()

// Content
#set par(justify: true)
{{content}}
```

## How notebook content is converted

| Notebook element | Typst output |
|---|---|
| Markdown headings | `= Heading`, `== Subheading` |
| Code cells | ` ```python ... ``` ` fenced blocks |
| Text output | Styled block with blue left border |
| Error output | Red-bordered block |
| Images (PNG) | `#image("img_N.png")` |
| Images (SVG) | `#image("img_N.svg")` |
| `cf.bar/line/pie/hbar` charts | SVG images |
| `cf.stat` | Compact Typst block |
| `cf.callout` | Colored bordered block |
| `cf.progress` | Text line with percentage |
| `cf.diagram` | SVG images (flow/sequence) |
| `cf.mermaid` | Source code block (can't render server-side) |
| Math (`$...$`) | Typst math syntax |
| Tables | Typst `#table(...)` |

## Built-in templates

CellForge ships two built-in templates:

- **blank** — minimal A4 setup, no title page
- **lab-report** — Polish academic lab report with optional logo,
  configurable course/author/date, header/footer

Built-in templates are refreshed on every server start from the embedded
copies in the binary. To customize, duplicate them under a new name.

## Template directory structure

Templates live in `~/.config/cellforge/templates/`:

```
templates/
├── blank/
│   └── template.typ
└── lab-report/
    ├── template.typ
    └── logopcz_z_logo_wiisi.png
```

Each template is a directory containing `template.typ` plus any assets.
