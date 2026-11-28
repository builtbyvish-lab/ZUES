# ZUES — AI Video Production Prompting Skill

**Realism-first direction. Human behavior. Reference fidelity.**

An open-source agent skill by [VishLabs](https://github.com/builtbyvish-lab) for text-to-video and image-to-video prompt engineering.

![Version](https://img.shields.io/badge/version-2.4.0-6366f1?style=flat-square)
[![License](https://img.shields.io/badge/license-MIT-18181b?style=flat-square)](LICENSE)

## What it does

- Plans camera movement, framing, optics and lighting.
- Describes believable facial performance, body mechanics and object contact.
- Preserves identity, geometry and continuity across shots.
- Produces structured video prompts, shot lists and revision guidance.
- Prioritizes material truth, motivated camera movement and distinctive concepts through a [mandatory realism-first quality gate](references/quality/realism-first.md).

ZUES is a strictly text-only prompt authoring skill. Creative briefs and reference images are inputs for prompt writing; ZUES does not automatically generate, edit or render images, videos or audio. It requires a compatible assistant; rendering is separate. Portable prompts can be adapted to target video models such as Veo, Kling, Runway and Seedance where available. Native integrations and rendering performance are unverified.

## Quick start

```bash
git clone https://github.com/builtbyvish-lab/ZUES.git zues
```

Load [SKILL.md](SKILL.md) and the relevant reference modules into your assistant, or install the complete directory using its supported skill-loading procedure. See [installation](docs/installation.md).

**Try:** Use ZUES to create an eight-second cinematic portrait in which a person recognizes a friend. Preserve facial identity and describe a natural expression transition. Return a prompt only.

## Architecture

```mermaid
flowchart TD
    A[Creative brief] --> B[SKILL.md: orchestration]
    B --> C[Core: shot plan and scene ledger]
    C --> D[Domain guidance]
    D --> E[Cinematography]
    D --> F[Realism]
    D --> G[Human performance]
    E --> H[Model handoff]
    F --> H
    G --> H
    H --> I[Realism-first quality gate]
    I --> J[Prompt and settings]
    I -. revision .-> C
```

The diagram describes an assistant instruction workflow, not an executable pipeline.

## Example

**Input:** A person picks up a coffee mug.

**Structured prompt:** Medium-wide locked shot. The person shifts their weight onto planted feet, reaches toward the mug, closes their fingers around its handle, and lifts it smoothly. Maintain consistent identity, object geometry, hand contact and light direction.

See [prompt comparisons](examples/prompt-comparison.md), [cinematic portrait](examples/cinematic/portrait.md), [product film](examples/product/garment.md) and [3D walk cycle](examples/3d-animation/walk-cycle.md). These are illustrative text examples, not rendered benchmarks.

## Project layout

| Path | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Entry point |
| [references/](references/) | Core planning, cinematography, realism, performance, models and quality |
| [examples/](examples/) | Sample prompts and plans |
| [tests/](tests/) | Manual acceptance criteria |
| [docs/](docs/) | Installation and licensing records |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [CHANGELOG.md](CHANGELOG.md).

MIT for original material where rights permit; see [NOTICE.md](NOTICE.md) and [licensing](docs/licensing.md) for third-party terms and unresolved review items.
