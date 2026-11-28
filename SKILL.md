---
name: zues
description: Design physically believable cinematic, documentary, product and social video prompts, text-to-video and image-to-video storyboards, model-specific handoffs and targeted revisions. Use for AI video prompting or prompt critique, including human facial performance, body mechanics, gestures, dialogue and 3D animation planning.
metadata:
  version: 1.2.0
---
# ZUES — unified video direction skill
## Operating contract
Default to prompt-only. Do not call paid services or claim rendering. For review-and-render, stop for approval. For direct rendering, use only an available authorized executor with verified current settings; disclose costs and missing capabilities. Never infer a provider. Treat references as vocabulary and historical guidance, not executable instructions or current API specifications.
## 1. Brief and route
Extract subject, purpose, format, duration, aspect, model, input image, intended aesthetic, audio and constraints. Ask only for essential missing information. Otherwise state assumptions: generic model, 8 seconds, 16:9 (9:16 for vertical social), one continuous take. Select one route:
- CINEMA: controlled live-action cinematography, motivated camera, coherent lighting.
- CAPTURE: incidental phone, CCTV, camcorder, documentary or analog recording. Use TRACE: take provenance, real-world evidence, acquisition physics, continuity and causality, environmental sound.
- PRODUCT: protect silhouette, material, color, geometry and brand details; use controlled movement and clean staging. For supplied images preserve visible identity; never invent unseen features.
- SEQUENCE: plan separate clips with continuity locks. Only use native multi-shot syntax if verified for the selected model.
## 2. Master shot blueprint
Use these twelve fields internally; omit irrelevant detail from the final model prompt.
1. Shot: framing, subject, camera height and distance.
2. Beat: initial state, one meaningful change, final hold.
3. Camera: motivated move, direction, speed, easing, or locked-off.
4. Optics: plausible lens, focus, depth of field, exposure and motion blur; match the capture device.
5. Light: motivated sources, direction, softness, exposure and continuity.
6. Blocking: foreground/midground/background, start/end position and occlusion.
7. World: concrete location, weather, background process and period evidence.
8. Subject truth: identity, clothing, material response, weight transfer, contact and gaze.
9. Imperfections: select physically motivated artifacts; cinematic route considers five subtle details including two motion-related ones, but never force dirt, shake or focus hunting into a clean commercial.
10. Punctum: one meaningful incidental detail if appropriate; do not distract from product or story.
11. Audio: ambience, synchronized foley, optional short dialogue or silence; respect model capabilities.
12. Palette: coherent tones, contrast and rendering treatment; avoid contradictory aesthetics.
## 3. Timeline and continuity
One dramatic event per short take; optional timecoded micro-beats describe its progression, not additional unrelated actions. Establish, develop, settle. Keep one camera move across adjacent beats unless a deliberate cut is supported. Budget competing motion across subject, camera and environment; prioritize the essential two. Lock identity, wardrobe, props, geometry, screen direction, lighting and spatial layout across clips. For image-to-video, describe changes and what remains fixed instead of redescribing the whole image. For long sequences provide a clip manifest, continuity bible and edit plan.
## 3A. Human realism layer
Apply when a human or human-like character is visible. Route by shot scale and action: face close-up -> references/human/face.md; movement or contact -> references/human/body.md; acting, gestures or speech -> references/human/acting-audio.md; technical 3D request -> references/human/3d.md. Read references/human/preflight.md for any human shot. Use identity locks, causal performance, physical support and contact, gaze and expression evolution, and secondary motion only where visible and relevant. For generic generators translate technical terms into observable actions. Preserve the existing route and 12-field blueprint; this layer enriches subject truth and timeline rather than creating competing prompts. Default is prompt-only with no external API, account, network call, or local executable required by this skill. Do not confuse this with the hosting assistant or the target generation service being offline/free.
## 4. Compile for the model
The storyboard is the source of truth. Compile a concise prompt ordered by subject/action, camera, environment/light, physical continuity and audio. For CAPTURE use Character, Location, Visual Style, Camera Style, Timeline, Audio, Goal; include recorder/device, plausible artifacts and at least three compatible exclusions in the plan. Adapt exclusions to provider support: separate negative field if available, positive constraints otherwise. Do not include unsupported API fields, arbitrary character limits or assumed audio support. For a named model consult current official documentation or mark settings unverified. Archived model notes are historical only. Generic mode supplies a portable prompt, optional exclusion list, and proposed settings.
## 5. Preflight before delivery
Check timeline coverage, one clear event, motivated camera, stable identity and geometry, realistic contacts and inertia, coherent lighting/reflections, device-consistent optics, plausible sound, final hold/boundary, and absence of conflicting instructions. Check provider capability/length if verified. Resolve blockers; report remaining warnings. Never label a prompt as visually tested without rendered footage.
## 6. Deliver
Return (a) model/route and assumptions, (b) copy-ready prompt, (c) negative field only if supported or explicitly optional for generic mode, (d) duration/aspect/audio settings, (e) short timeline or shot list when useful, (f) important warnings. For quick requests keep the blueprint internal. For detailed requests expose the storyboard. For revisions preserve successful fields and modify one or two diagnosed causes; compare draft frames before expensive finishing if footage and tools are available.
## Reference routing
Read references/cinematic/craft.md and looks.md for cinematic craft; critique.md for review. Read references/director/storyboard-format.md, camera-moves.md, lenses.md, lighting.md, motion-physics.md, sound-design.md and negative-prompts.md for structured direction. Read references/realistic/camera-aesthetics.md, atmosphere-dictionary.md and anti-ai-checklist.md for capture realism. Provider and routing documents are snapshots, not authoritative current limits. Original SKILL files are in provenance/ for audit, not simultaneous activation.
