---
description: "Reference for METHODS.toml — the MTHDS package manifest that declares identity, version, dependencies, and exports."
---

# The Manifest

`METHODS.toml` is the package manifest — the identity card and dependency declaration for a package. It is a TOML file at the root of the package directory.

## A First Look

```toml
[package]
name          = "nda_analyzer"
address       = "github.com/acme/legal-tools"
display_name  = "Nda Analyzer"
version       = "0.3.0"
description   = "Legal document analysis and contract review methods."
authors       = ["ACME Legal Tech <legal@acme.com>"]
license       = "MIT"
mthds_version = ">=13.0.0"
main_pipe     = "analyze_nda"

[exports.legal]
pipes = ["classify_document"]

[exports.legal.contracts]
pipes = ["extract_clause", "analyze_nda", "compare_contracts"]

[exports.scoring]
pipes = ["compute_weighted_score"]
```

This manifest declares a method called `nda_analyzer` hosted at `github.com/acme/legal-tools`, version `0.3.0`. It exports specific pipes from three domains and designates `analyze_nda` as its main entry point.

## The `[package]` Section

The `[package]` section defines the package's identity:

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | The name of the method. Must be `snake_case` (matching `[a-z][a-z0-9_]*`), 2-25 characters. The manifest is the identity — the directory holding the package may carry any name. |
| `address` | Yes | Globally unique identifier. Must follow the hostname/path pattern (e.g., `github.com/org/repo`). |
| `display_name` | No | Human-friendly label for CLI output and registry listings. Cosmetic only — never used as an identifier. Max 128 characters. |
| `version` | Yes | [Semantic version](https://semver.org/) (`MAJOR.MINOR.PATCH`, with optional pre-release and build metadata). |
| `description` | Yes | Human-readable summary of the package's purpose. Must not be empty. |
| `authors` | No | List of author identifiers (e.g., `"Name <email>"`). Default: empty list. |
| `license` | No | [SPDX license identifier](https://spdx.org/licenses/) (e.g., `"MIT"`, `"Apache-2.0"`). |
| `mthds_version` | No | MTHDS standard version constraint. The current standard version is `13.0.0`. |
| `main_pipe` | No | The package's entry-point pipe. Must be listed under a domain in `[exports]`. See [Main Pipe](#main-pipe) below. |
| `exclude` | No | Patterns, in `.gitignore` syntax, naming files to keep out of the package's method tree. See [Exclude](#exclude) below. |
| `categories` | No | The categories the method belongs to, as lowercase slugs (e.g., `["legal", "customer-support"]`). See [Categories](#categories) below. |
| `result_line` | No | A template over the main pipe's output that words a finished run in one line, such as `3 to negotiate · 3 accepted`. Requires `main_pipe`. See [Result Line](../spec/manifest-format.md#result-line). |
| `examples` | No | Files of the package holding example inputs for the main pipe, such as `["examples/mutual-nda.json"]`. Requires `main_pipe`. See [Example Inputs](../spec/manifest-format.md#example-inputs). |

## Package Addresses

The address is the globally unique identifier for a package. It doubles as the fetch location for distribution (see [Distribution](distribution.md)). In a repository hosting several packages, the packages share the repository's `address` and each one's full address is `address + "/" + name` (see [Distribution: Locating a Package Inside a Clone](distribution.md#locating-a-package-inside-a-clone)).

Addresses follow a hostname/path pattern:

```
github.com/acme/legal-tools
github.com/mthds/document-processing
gitlab.com/company/internal-methods
```

The address must start with a hostname (containing at least one dot), followed by a `/`, followed by one or more path segments.

Invalid addresses:

```
legal-tools               # No hostname
acme/legal-tools          # No dot in hostname
```

## Version Format

The `version` field must conform to [Semantic Versioning 2.0.0](https://semver.org/):

```
MAJOR.MINOR.PATCH[-pre-release][+build-metadata]
```

Examples: `1.0.0`, `0.3.0`, `2.1.3-beta.1`, `1.0.0-rc.1+build.42`

## Main Pipe

The `main_pipe` field designates the package's primary entry point — the pipe that runs when a user invokes the package by name or address:

```bash
mthds run method nda_analyzer
mthds run method github.com/acme/legal-tools
```

Both commands above execute the pipe referenced by `main_pipe`.

The value is a `snake_case` pipe code, listed in the `[exports]` of the domain that defines the pipe:

```toml
[package]
main_pipe = "analyze_nda"

[exports.legal.contracts]
pipes = ["analyze_nda"]
```

**Validation rules:**

- The value MUST be a valid `snake_case` pipe code (matching `[a-z][a-z0-9_]*`).
- The value MUST be listed in the `pipes` of a domain under `[exports]`. The listing makes the pipe public and says which domain's pipe the bare code names. A manifest whose `main_pipe` no domain lists is refused.
- Exactly one of the domains listing the code should define a pipe of that code. When none does, or several do, a run that names no pipe is refused (see the [specification](../spec/manifest-format.md#main-pipe)).
- The field is optional. Packages without a `main_pipe` can still be used as libraries — consumers import specific pipes by their qualified names.

## Exclude

Every file in the package's folder travels with the package, except dotfiles, a few defaults such as `__pycache__/`, Python virtual environments and other packages nested inside the folder, and whatever the folder's own `.gitignore` files ignore (see [Package Structure: Method Files](structure.md#method-files)). The `exclude` field keeps more files out of the package without keeping them out of git, such as sample data you keep in the repository but no run needs:

```toml
[package]
name    = "invoice_letters"
address = "github.com/acme/invoice-letters"
version = "1.0.0"
exclude = ["samples/", "*.psd"]
```

Each entry is one pattern written as it would be in a `.gitignore` file, read from the package's root. See [Specification: Exclude](../spec/manifest-format.md#exclude) for the exact rules.

## Categories

The `categories` field declares the categories a method belongs to, like tags, so that a catalog of methods can offer it to a person browsing by category. A method can declare several:

```toml
[package]
name       = "nda_analyzer"
address    = "github.com/acme/legal-tools"
version    = "0.3.0"
categories = ["legal", "compliance"]
```

Each entry is a lowercase slug: letters and digits, with single hyphens between words, such as `customer-support`. Repeating an entry means nothing, and neither does the order.

The standard keeps no list of categories. Each catalog decides which values it knows and ignores the others, so look up the values of the catalog you want to appear in. A tool that does not display categories simply carries them. See [Specification: Categories](../spec/manifest-format.md#categories) for the exact rules.

## The `[dependencies]` Section

Dependencies are covered in detail on the [Dependencies](dependencies.md) page.

## The `[exports]` Section

Exports are covered in detail on the [Exports & Visibility](exports-visibility.md) page.

## See Also

- [Specification: METHODS.toml Manifest Format](../spec/manifest-format.md) — normative reference for all fields and validation rules.
- [Dependencies](dependencies.md) — how to declare and manage dependencies.
- [Exports & Visibility](exports-visibility.md) — how to control which pipes are public.
