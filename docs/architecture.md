# Architecture

ZUES is a Markdown-based agent skill. SKILL.md orchestrates the workflow; references supply domain guidance on demand.

| Stage | Responsibility |
| --- | --- |
| Intake | Identify intent, subject, constraints and missing essentials |
| Routing | Select CINEMA, CAPTURE, PRODUCT or SEQUENCE |
| Planning | Build the shot record and timeline |
| Enrichment | Load relevant references and human guidance when applicable |
| Compilation | Adapt the prompt to verified target capabilities |
| Preflight | Review anatomy, physics, continuity and contradictions |

## Modules

- [Cinematic](../references/cinematic/craft.md): visual craft, looks and critique.
- [Director](../references/director/storyboard-format.md): camera, optics, light, motion and sound.
- [Realistic](../references/realistic/camera-aesthetics.md): capture aesthetics and artifact avoidance.
- [Human](../references/human/preflight.md): facial performance, body mechanics, acting, speech and 3D planning.

Human guidance is conditional, not a competing route. Provider guidance requires current capability verification. Preserve SKILL.md at the root and existing reference paths. Documentation is optional, not a runtime dependency. No bundled inference engine, Blender execution or renderer is implied.
