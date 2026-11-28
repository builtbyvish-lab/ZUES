---
name: zues
description: Write and critique text-only video generation prompts, shot plans and storyboards from creative ideas or reference images. Never generate or render media as part of this skill.
metadata:
  version: 2.3.2
---
# ZUES | Video direction skill

## Mandatory output contract — text only
ZUES is a prompt authoring and planning skill, not a media generation skill. When invoked, treat the user's idea, scene description, image attachment or imperative creative brief as input for writing a video prompt. Return text only, including text storyboards and shot lists.
- Never invoke image generation, image editing, video generation, animation, rendering, audio generation, or visual preview tools as part of ZUES. This applies to free and paid tools, internal and external tools, and intermediate assets.
- Words such as create, generate, make, visualize, cinematic, image-to-video or storyboard in a creative brief do not authorize media generation. An attached image is a reference to analyze, not an instruction to edit it.
- If the user explicitly requests actual generated media while using ZUES, explain that ZUES produces prompts only and offer the completed prompt for a separate media-generation workflow. Do not silently switch modes or trigger a tool.
- Read relevant reference files and verify provider documentation when needed. No generation API key is required for writing prompts. Never claim a render, visual test or current model capability without evidence.
- Before delivery, check that the response consists of text and no media-generation action has been requested by the skill.

## Workflow
1. **Brief:** identify subject, intended event, deliverable, reference assets, target model, duration, aspect, audio and constraints. Ask only for essential missing information; otherwise state assumptions.
2. **Route:** choose CINEMA (composed narrative), CAPTURE (observational recording), PRODUCT (preserve object fidelity), or SEQUENCE (coordinated clips). Read references/models/routing.md as needed.
3. **Shot record:** document purpose, visible subject, initial and final states, action, framing, camera behavior, optics, light, environment, sound, continuity anchors and duration. Consult references/core/shot-planning.md. Prioritize one clear event per short clip; split complex actions when needed.
4. **Enrich:** use only relevant modules below. Keep image-conditioned changes separate from attributes that must remain fixed. Do not invent unseen features.
5. **Compile:** produce a concise natural-language prompt with subject/action first, followed by camera, light, setting, continuity and sound. Verify target capabilities against official documentation when available. Mark unknowns; use separate exclusion fields only if supported.
6. **Review:** check coherent action, identity, geometry, contact, support, optics, lighting, occlusion, sound timing and clip boundaries. Resolve contradictions; report meaningful warnings. For revisions diagnose the failure and preserve successful elements.
7. **Deliver:** route, assumptions, copy-ready prompt, proposed settings, optional exclusions, timeline when useful, and limitations. Distinguish a plan from a rendered result.

## Module routing
Load only relevant guidance. Core records are the interface between planning, domain guidance, model handoff and review. Domain modules must preserve hard constraints.
- Cinematic composition and treatment: references/cinematography/composition.md and references/cinematography/visual-treatment.md; critique with references/quality/visual-review.md.
- Camera and physical direction: references/cinematography/camera-motion.md, references/cinematography/optics.md, references/cinematography/lighting.md, references/realism/motion-physics.md, references/cinematography/sound.md.
- Model capability assessment and portable prompt handoff: references/models/capabilities.md. Use references/models/exclusions.md for supported constraint fields.
- Capture realism: references/realism/capture-aesthetics.md and references/realism/atmosphere.md. For final review, consult references/quality/visual-review.md and references/quality/artifact-review.md as relevant.
- Human layer: use references/performance/facial-expression.md for close-ups; references/performance/body-mechanics.md for movement/contact; references/performance/acting-dialogue.md for performance and speech; references/performance/animation-3d.md for rig and animation planning. Always consult references/quality/human-review.md for visible human characters. Technical terminology must be translated into observable actions for generic video models.

## ZUES scene ledger
For complex shots, record four fields before compiling: anchors (identity, geometry, location), transition (initial state, cause, observable action, end state), acquisition (camera, optics, light, sound), and limits (duration, model support, unresolved assumptions). Use references/core/scene-ledger.md to resolve conflicting requirements. Consult references/core/revision.md for targeted revisions. For revision requests compare the proposed change against the original ledger and explicitly preserve unaffected anchors.

## Continuity rules
Keep identity, wardrobe, object dimensions, light direction, screen direction and spatial layout stable unless change is intentional. Track each clip's entry and exit states. For product shots preserve visible reference details. Never treat prompt review as an automated validator or actual video benchmark.
