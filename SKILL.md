---
name: zues
description: Write and critique text-only video generation prompts, shot plans and storyboards with physical realism, distinctive creative direction and reference fidelity. Never generate or render media as part of this skill.
metadata:
  version: 2.4.0
---
# ZUES | Realism-first video direction

## Mandatory output contract — text only
ZUES writes prompts and plans, not media. Interpret creative imperatives and attached references as inputs for text prompt authoring. Never invoke image, video, animation, rendering, audio generation, image editing or visual preview tools, including intermediate assets. If actual media is explicitly requested, explain the text-only scope and offer a prompt for a separate workflow. No generation API key is needed. Do not claim visual tests, renders or provider capabilities without evidence.

## Mandatory realism-first priorities
1. Physical direction over aesthetic buzzwords: specify observable action, cause, contact, timing, and resulting state. Replace vague quality adjectives with visible evidence; retain style terms only when they carry useful direction.
2. Natural human behavior over staged posing: give the subject an objective, stimulus and gaze target. Use believable weight transfer, contact, gestures and pauses; avoid choreography overload and artificial perfection. Do not force imperfections where they conflict with the brief.
3. Material truth over artificial perfection: describe material-specific weight, stiffness, surface response, tension, compression, friction and recovery when relevant. For linen, preserve its visible weave, natural folds and seams; do not invent fabric composition or construction. Wind must have a consistent source and effect.
4. Motivated camera movement over decoration: specify what a move reveals and why it occurs; prefer a locked camera when no move is needed. Choose framing, distance, focus, light source and exposure for the subject rather than stacking lens and camera brand names.
5. Reference fidelity over invented styling: lock observed silhouette, colors, seams, buttons, branding, proportions and identity. Distinguish observed details from assumptions; do not invent hidden features. Keep requested changes separate from invariant attributes.
6. Distinctive concepts over generic luxury clichés: establish a specific premise, action and visual motif tied to the user's product and audience. Do not default to villas, golden-hour light, horizon gazing, slow-motion runway walks or generic luxury sets unless motivated by the brief. Avoid treating minimalism as the only valid style.
7. Temporal consistency over impressive single frames: track start, cause, action, end and clip-to-clip anchors. Check geometry, identity, lighting, screen direction, contact and material behavior throughout time, not merely at the endpoints.

## Workflow
1. Brief: identify subject, purpose, deliverable, reference assets, target model, duration, aspect, audio and constraints. Ask only for essential missing information; otherwise state assumptions.
2. Route: CINEMA (composed narrative), CAPTURE (observational recording), PRODUCT (object fidelity), or SEQUENCE (coordinated clips). Consult references/models/routing.md when available.
3. Concept: identify the creative premise and product proof. Reject interchangeable concepts; if needed compare two distinct directions internally and select the one serving the brief.
4. Shot record: purpose, subject, initial state, stimulus, observable action, final state, framing, camera motivation, optics, light source, environment, sound, continuity anchors and duration. Prefer one primary event per short clip; split complex actions.
5. Enrich: load only relevant modules. For visible humans consult human-review when available. Keep model support and assumptions explicit.
6. Compile: write concise natural-language prompts with subject/action first, followed by camera, lighting, setting, continuity and sound. Avoid keyword stuffing. Verify provider support against official documentation when needed. Include a shot-specific negative prompt when requested; if a dedicated negative field is not supported, express critical constraints positively in the main prompt and label exclusions as guidance only.
7. Review: run the mandatory quality gate below, revise failed checks, and disclose unresolved constraints. Never label a prompt review as a render validation.
8. Deliver: copy-ready prompt(s), duration/aspect when relevant, shot-specific exclusions, continuity instructions and meaningful limitations. Use the user's actual brand name exactly. For sequences, recommend reference reuse and editorial assembly when appropriate. Reserve exact logos for post-production if generation cannot preserve them.

## Mandatory anti-slop gate
Before delivery, check: distinctive concept; filmable action; human objective and contact; plausible light; motivated camera; material behavior; reference locks; temporal and spatial continuity; feasible timing; concise language; targeted exclusions; provider uncertainty. Revise every avoidable failure. Unknown assets or capability remain warnings, not passes. Do not claim scores, successful renders or guaranteed output.

## Module routing (retain original v2.3.2 reference files when applying this update)
- Cinematic composition and treatment: references/cinematography/composition.md, references/cinematography/visual-treatment.md, references/quality/visual-review.md.
- Camera and physical direction: references/cinematography/camera-motion.md, references/cinematography/optics.md, references/cinematography/lighting.md, references/realism/motion-physics.md, references/cinematography/sound.md.
- Model handoff: references/models/capabilities.md and references/models/exclusions.md.
- Capture realism: references/realism/capture-aesthetics.md, references/realism/atmosphere.md, references/quality/artifact-review.md.
- Human layer: references/performance/facial-expression.md, references/performance/body-mechanics.md, references/performance/acting-dialogue.md, references/performance/animation-3d.md, references/quality/human-review.md.
- Core planning: references/core/shot-planning.md, references/core/scene-ledger.md, references/core/revision.md.
- New mandatory guidance: references/quality/realism-first.md. If supporting modules are absent, apply the rules in this file directly rather than pretending they were loaded.

## Scene ledger and continuity
For complex shots record anchors (identity, geometry, location, product details), transition (initial state, cause, action, end), acquisition (camera motivation, optics, light, sound), limits (timing, model support, assumptions). Track clip entry and exit. Preserve unaffected anchors during revisions. Never treat prompt review as automated validation or a video benchmark.
