# MTHDS Site

This is the documentation site for the MTHDS open standard.

## Project Setup

- **Framework**: MkDocs with Material theme, versioned with mike
- **Python env**: `.venv` (managed by uv)
- **Build/serve**: `make docs` (serve locally), `make docs-check` (strict build)
- **Install deps**: `make install`

## Editorial Rules (from docs-strategy.md)

### Tone and Voice

- **Standard-focused**: Write "MTHDS defines..." not "We built..."
- **Example-led**: Every concept introduced with a concrete `.mthds` or `METHODS.toml` snippet first, explanation second
- **No marketing speak**: No superlatives, no hype, no feature comparisons positioning MTHDS as "better"
- **Active voice, imperative for instructions**: "Create a file named `method.mthds`."
- **Third-person for implementations**: "A compliant runtime must validate..." / "The reference implementation (Pipelex) handles this by..."

### The Pipelex Boundary

Pipelex is the maintainer and reference implementation. It appears ONLY in:

- The footer (already in `overrides/main.html`)
- The About section (as maintainer and reference implementation)
- "For Implementers" section (with "reference implementation" framing)
- The Tooling section (the VS Code extension is named "Pipelex", `plxt` is distributed with Pipelex)
- The core error registry's list of registered extension prefixes, `extension_prefixes` in `docs/spec/openapi/mthds-error-registry.yaml` and its JSON snapshot, and the table the generated Error Codes page (Reference) renders from it, which name the `pipelex` prefix and its owner as they name every registered prefix and its owner. Nothing else in the registry or its pages names Pipelex: no core entry, family or template names an implementation.

Pipelex does NOT appear in: the landing page, the Language section, the Package System section, the Specification (beyond the registry's prefix list above), the CLI Reference, or the Guides.

### Terminology (must be consistent across all pages)

- **bundle**: A `.mthds` file (not "file" or "module")
- **concept code**: The identifier for a concept (e.g., `JokeIdea`)
- **pipe code**: The identifier for a pipe (e.g., `generate_joke`)
- **domain code**: The identifier for a domain (e.g., `jokes`)
- **bare reference**: Unqualified name resolved within the bundle
- **domain-qualified**: `domain.Name` syntax
- **package-qualified**: `alias->domain.Name` syntax

### Technical Constants (verified against codebase)

- `MTHDS_STANDARD_VERSION` = `"10.0.0"` — the standard version and this repo's release version are one number. `docs/spec/versioning.md` is the rule; `make version-check` enforces it. Never restate the number in a new page without adding a reading to `scripts/check_versions.py`, or it will go stale the way the previous `"1.0.0"` did.
- `PROTOCOL_VERSION` = `"2.1.0"` — the HTTP runner protocol, versioned on its own cadence, independently of the standard version.
- `RESERVED_DOMAINS` = `{"native", "mthds", "pipelex"}`
- `NATIVE_PACKAGE_ADDRESS` = `"__native__"`
- Native concepts: the built-in native concepts (Dynamic, Text, Image, Document, Audio, Html, TextAndImages, Number, YesNo, Choice, Rating, Date, Time, Page, JSON, SearchResult, Transcript, TranscriptSegment, Anything, Composite)
- Pipe types: operators (PipeLLM, PipeStructure, PipeFunc, PipeImgGen, PipeExtract, PipeSearch, PipeJudge, PipeTranscribe, PipeSpeechGen, PipeCompose) + controllers (PipeBatch, PipeCondition, PipeParallel, PipeSequence)
- Concept field types: text, list, dict, integer, boolean, number, date, datetime, time, concept
- Template categories: basic, expression, html, markdown, mermaid, llm_prompt, img_gen_prompt

### Versioning

The standard version **is** this repo's release version — one number, cut per `docs/spec/versioning.md`. The HTTP protocol version is separate and moves on its own cadence.

- Every `## [vX.Y.Z]` changelog heading carries `**MTHDS standard X.Y.Z · MTHDS Protocol A.B.C**` on the line below it; work in progress accumulates under `## [Unreleased]` with `**Next release: vX.Y.Z · MTHDS standard X.Y.Z · MTHDS Protocol A.B.C**`.
- `make version-check` (run by `make docs-check`, and by the `changelog-check` and `version-check` workflows) compares every place either number is written and fails on disagreement. Add a reading to `scripts/check_versions.py` whenever a new page states one of them.
- Headings published before `v2.0.0` are left as they were; do not retrofit version lines onto them.

## MkDocs Configuration — Available Features

The `mkdocs.yml` configures specific plugins and markdown extensions. Use these features when writing pages — but do not use features that are NOT configured.

### Markdown Extensions (available)

| Extension | What it enables | Syntax example |
|-----------|----------------|----------------|
| `admonition` | Callout boxes | `!!! note "Title"` / `!!! tip` / `!!! warning` |
| `pymdownx.details` | Collapsible admonitions | `??? note "Click to expand"` / `???+ note "Open by default"` |
| `pymdownx.tabbed` | Content tabs | `=== "Tab 1"` / `=== "Tab 2"` (with `alternate_style: true`) |
| `attr_list` | CSS classes & attributes on elements | `{ .md-grid .cards }`, `{ .annotate }` |
| `md_in_html` | Markdown inside HTML blocks | `<div markdown>` ... `</div>` |
| `pymdownx.highlight` | Code syntax highlighting (Pygments) | ` ```toml ` / ` ```python ` / ` ```bash ` |
| `pymdownx.superfences` | Fenced code blocks + **mermaid diagrams** | ` ```mermaid ` for diagrams |
| `pymdownx.snippets` | File includes | `--8<-- "CONTRIBUTING.md"` (base path: repo root) |
| `pymdownx.blocks.caption` | Figure captions | `/// caption` blocks |
| `pymdownx.emoji` | Emoji via twemoji | `:material-check:`, `:octicons-alert-16:` |
| `meta` | YAML front matter | `title:`, `description:` at top of page |
| `sane_lists` | Stricter list parsing | Requires consistent indentation |

### Extensions NOT configured (do not use)

- `pymdownx.tasklist` — no checkbox lists
- `pymdownx.arithmatex` — no math/LaTeX

### Plugins (available)

| Plugin | What it does |
|--------|-------------|
| `search` | Full-text search |
| `meta-manager` | Default metadata from `.meta.yml` files |
| `glightbox` | Lightbox for images (click to zoom) |
| `privacy` | Downloads external assets locally (GDPR) and applies `links_attr_map` (e.g., `target: _blank` on external links) |
| `llmstxt-md` | Generates `llms.txt` for LLM-friendly content — nav sections must be updated when adding pages |
| `neoteroi.mkdocsoad` | Renders OpenAPI documents into pages via `OAD` include tags (the protocol page's route reference; styles in `docs/stylesheets/neoteroi-oad.css`, template overrides in `docs/templates/oad/`) |

### Hooks

| Hook | What it does |
|------|-------------|
| `scripts/error_registry_pages.py` | Generates `errors/index.md` and one page per code of the core error registry from `docs/spec/openapi/mthds-error-registry.yaml` (see `docs/CLAUDE.md`, "The Error Registry and Its Generated Pages") |

### Theme Features (from `mkdocs.yml` theme config)

- `navigation.tabs` + `navigation.tabs.sticky` — top-level nav sections render as tabs
- `navigation.sections` — left sidebar groups pages under section headers
- `navigation.footer` — prev/next links in footer
- `navigation.top` — back-to-top button
- `content.code.copy` — copy button on code blocks

### MkDocs Markdown Rules

- Always add a blank line before any bullet lists or numbered lists
- Use `toml` as the code block language for `.mthds` and `METHODS.toml` snippets
- Use Material grid cards syntax (`attr_list` + `md_in_html`) for the landing page entry points
- Mermaid diagrams use ` ```mermaid ` fenced blocks (supported via `superfences` custom fence)
- File includes use `--8<-- "path"` syntax (base path is repo root, `check_paths: true` is on — missing files will fail the build)
- Ensure all internal links use relative paths between docs pages
- After making changes, always run `make docs-check` to verify the build passes with `--strict`
- When adding or moving pages, update BOTH the `nav:` section AND the `llmstxt-md` plugin `sections:` in `mkdocs.yml`
- `make docs-check` runs `mkdocs build --strict` — any warning (broken links, missing nav targets) becomes a build error

## General Rules

- **Do not reinvent the wheel.** Before writing custom JS, CSS, or template overrides, always search for an existing MkDocs plugin or Material theme feature that solves the problem. Only write custom code if no plugin or built-in option exists.

## Existing Files (do not overwrite)

These files already exist and should not be replaced:

- `docs/404.html` — root-level 404 fallback for GitHub Pages (standalone, not part of MkDocs build)
- `docs/overrides/404.html` — versioned MkDocs 404 override (extends main.html, owns noindex + visible content)
- `docs/CNAME` — domain configuration
- `docs/images/favicon-32.png` — favicon (32px, browser tab)
- `docs/images/favicon-128.png` — favicon (128px, default + Chrome shortcuts)
- `docs/images/favicon-180.png` — Apple Touch Icon (180px, iOS home screen)
- `docs/images/favicon-192.png` — favicon (192px, Android/PWA)
- `docs/overrides/main.html` — OpenGraph meta tags
- `docs/stylesheets/general.css` — custom color theme
- `docs/stylesheets/mermaid.css` — mermaid diagram styles
- `docs/.meta.yml` — default metadata
- `docs/changelog.md`, `docs/license.md` — existing content pages
- `docs/contributing.md` — repo contribution guide (uses snippet include `--8<-- "CONTRIBUTING.md"`)
- `docs/about/contributing.md` — contributing to the MTHDS *standard* (standalone content, different purpose)

