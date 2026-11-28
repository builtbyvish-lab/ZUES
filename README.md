<div align="center">

# Z U E S

**Intelligent video direction. Human realism. Creative control.**

An open-source video direction skill developed and maintained by [VishLabs](https://github.com/builtbyvish-lab).

![Version](https://img.shields.io/badge/version-2.2.0-6366f1?style=flat-square)
[![License](https://img.shields.io/badge/license-MIT-18181b?style=flat-square)](LICENSE)
![Type](https://img.shields.io/badge/type-agent%20skill-18181b?style=flat-square)
![Mode](https://img.shields.io/badge/mode-prompt%20only-18181b?style=flat-square)

[Quick start](#quick-start) · [Architecture](docs/architecture.md) · [Examples](examples/README.md) · [Contributing](CONTRIBUTING.md)

</div>

---

## Overview

ZUES turns creative briefs into structured video-generation prompts through modular guidance for cinematic direction, capture realism, physical continuity and human performance. It is an instruction skill, not a trained model, renderer or API client. Prompt-only use requires no additional generation API key; host assistants and renderers have separate requirements.

VishLabs is a personal open-source project. ZUES combines its own shot-planning workflow with modular guidance for turning creative ideas into coherent, physically grounded video prompts.

## Design principles

- Start with the intended visual event, not a stack of style keywords.
- Track what changes and what must stay consistent.
- Describe observable performance and physical interactions.
- Adapt only to verified target capabilities.

## Capabilities

| Domain | Focus |
| --- | --- |
| Cinematic direction | Composition, camera, optics, lighting |
| Capture realism | Documentary and incidental recording aesthetics |
| Human performance | Facial expression, gaze, body mechanics, gestures, dialogue, 3D planning |
| Product direction | Material fidelity, geometry, logo preservation |
| Sequence planning | Shot lists, continuity locks, edit plans |
| Quality review | Instruction-based anatomy, physics and compatibility checks |

## Architecture

```mermaid
flowchart TD
    A[Creative brief] --> B[Interpret intent and constraints]
    B --> C[Route: Cinema / Capture / Product / Sequence]
    C --> D[Shot record and timeline]
    D --> E[Relevant reference modules]
    E --> F[Human performance layer if applicable]
    F --> G[Compile for target model]
    G --> H[Preflight and continuity review]
    H --> I[Prompt, settings and warnings]
```

This diagram describes the instruction workflow, not executable inference. See [architecture](docs/architecture.md).

## Quick start

```bash
git clone https://github.com/builtbyvish-lab/ZUES.git zues
```

Install the folder in your host's supported skill location using the [installation guide](docs/installation.md).

**Example request:** Use ZUES to design an eight-second cinematic close-up of someone recognizing a friend. Preserve facial identity, use a subtle expression transition, and return a prompt only.

## Repository layout

```text
ZUES/
├── SKILL.md          # Skill entry point
├── references/      # Cinematic, director, realistic, human
├── docs/            # Technical documentation
├── examples/        # Illustrative prompts
├── tests/           # Manual acceptance scenarios
├── compliance/     # License inventory and review records
├── licenses/        # Third-party license texts
├── NOTICE.md        # Attribution and license scope
├── LICENSE          # Project license
├── .github/         # Contributor templates
├── CHANGELOG.md
└── VALIDATION.md
```

## Documentation

| Guide | Purpose |
| --- | --- |
| [Installation](docs/installation.md) | Local setup |
| [Architecture](docs/architecture.md) | Routing and module boundaries |
| [Usage](docs/usage.md) | Briefs and revisions |
| [Compatibility](docs/compatibility.md) | Host and renderer limitations |
| [Examples](examples/README.md) | Practical scenarios |
| [Validation](VALIDATION.md) | Testing scope |

## Contributing and licensing

Contributions are welcome. See our [contribution guidelines](CONTRIBUTING.md) and [MIT license](LICENSE), subject to the [third-party notices](NOTICE.md). See the [licensing review](compliance/LICENSE_AUDIT.md) for scope and unresolved items.

---

<div align="center">

**VishLabs** · Research. Build. Open-source.

</div>
