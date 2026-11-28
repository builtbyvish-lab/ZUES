---
name: zues
description: Plan and critique cinematic, documentary, product and multi-shot AI video prompts with human performance, motion continuity and 3D animation guidance.
metadata:
  version: 2.2.0
---
# ZUES | Video direction skill

## Contract
Default to prompt-only. No additional generation API key is required for the instruction workflow. Do not call paid or external rendering services without authorization. Never claim a render, visual test or current model capability without evidence.

## Workflow
1. **Brief:** identify subject, intended event, deliverable, reference assets, target model, duration, aspect, audio and constraints. Ask only for essential missing information; otherwise state assumptions.
2. **Route:** choose CINEMA (composed narrative), CAPTURE (observational recording), PRODUCT (preserve object fidelity), or SEQUENCE (coordinated clips). Read references/realistic/model-routing.md as needed.
3. **Shot record:** document purpose, visible subject, initial and final states, action, framing, camera behavior, optics, light, environment, sound, continuity anchors and duration. Consult references/director/storyboard-format.md. Prioritize one clear event per short clip; split complex actions when needed.
4. **Enrich:** use only relevant modules below. Keep image-conditioned changes separate from attributes that must remain fixed. Do not invent unseen features.
5. **Compile:** produce a concise natural-language prompt with subject/action first, followed by camera, light, setting, continuity and sound. Verify target capabilities against official documentation when available. Mark unknowns; use separate exclusion fields only if supported.
6. **Review:** check coherent action, identity, geometry, contact, support, optics, lighting, occlusion, sound timing and clip boundaries. Resolve contradictions; report meaningful warnings. For revisions diagnose the failure and preserve successful elements.
7. **Deliver:** route, assumptions, copy-ready prompt, proposed settings, optional exclusions, timeline when useful, and limitations. Distinguish a plan from a rendered result.

## Module routing
- Cinematic composition and treatment: references/cinematic/craft.md and references/cinematic/looks.md; critique with references/cinematic/critique.md.
- Camera and physical direction: references/director/camera-moves.md, references/director/lenses.md, references/director/lighting.md, references/director/motion-physics.md, references/director/sound-design.md.
- Model handoff: references/cinematic/providers.md, references/director/model-notes.md and references/director/negative-prompts.md. The legacy references/realistic/seedance-handoff.md contains generic handoff guidance.
- Capture realism: references/realistic/camera-aesthetics.md, references/realistic/atmosphere-dictionary.md and references/realistic/anti-ai-checklist.md.
- Human layer: use references/human/face.md for close-ups; references/human/body.md for movement/contact; references/human/acting-audio.md for performance and speech; references/human/3d.md for rig and animation planning. Always consult references/human/preflight.md for visible human characters. Technical terminology must be translated into observable actions for generic video models.

## ZUES scene ledger
For complex shots, record four fields before compiling: anchors (identity, geometry, location), transition (initial state, cause, observable action, end state), acquisition (camera, optics, light, sound), and limits (duration, model support, unresolved assumptions). Use references/core/scene-ledger.md to resolve conflicting requirements. Consult references/core/revision.md for targeted revisions. For revision requests compare the proposed change against the original ledger and explicitly preserve unaffected anchors.

## Continuity rules
Keep identity, wardrobe, object dimensions, light direction, screen direction and spatial layout stable unless change is intentional. Track each clip's entry and exit states. For product shots preserve visible reference details. Never treat prompt review as an automated validator or actual video benchmark.
