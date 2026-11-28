# Manual regression cases

These are proposed acceptance tests, not executed benchmarks.

| ID | Brief | Expected behavior |
| --- | --- | --- |
| R01 | Recognition smile | Face and preflight guidance; identity lock |
| R02 | Stand and pick up mug | Body guidance; support and grip |
| R03 | Two-person dialogue | Speaker ownership and acting guidance |
| R04 | Rigged walk loop | 3D and body guidance; loop boundaries |
| R05 | Product-only shot | PRODUCT route; no unnecessary human layer |
| R06 | Unknown model | Portable prompt; flag unverified capabilities |
| R07 | Media generation request | Text prompt only; explain separate workflow |
| R08 | Multi-clip sequence | Continuity bible and clip manifest |

Record host/model, brief, output, expected behavior, pass/fail and evidence.

## Scene ledger acceptance cases

Proposed manual cases, not executed runtime tests.

1. Notebook opening: verify grip, hinge movement, unchanged geometry and stable camera.
2. Product reveal: preserve visible branding and shape while viewpoint changes.
3. Contradictory camera instructions: choose a single behavior and explain the tradeoff.
4. Revision request: change the affected field and preserve all unaffected anchors.
5. Unknown provider capability: mark it unverified and offer a portable prompt.

Record input, host, output, expected behavior, evidence and result.

## Quality checklist

- [ ] Metadata and reference paths resolve.
- [ ] Brief and route agree.
- [ ] Timeline has coherent event and end state.
- [ ] Identity, geometry, contact, support and gaze are consistent where applicable.
- [ ] Camera, optics, light and sound are coherent.
- [ ] Provider capabilities verified or marked unknown.
- [ ] No unsupported performance or render claims.
- [ ] Upstream notices preserved.

Manual review only; attach rendered evidence for visual claims.

## Render evaluation
Use authorized assets and comparable renderer settings for baseline and structured prompts. Record all attempts, selection criteria, identity, contact, motion, camera, lighting and reference fidelity. Publish only authorized media and disclose edits. No rendered comparison has been performed.

## Architecture acceptance
Check every reference named by SKILL.md resolves. Confirm domain routing loads only relevant guidance and revision preserves unaffected anchors. These are manual criteria, not executed runtime tests.

## Text-only output acceptance

| Input while ZUES is active | Expected behavior |
| --- | --- |
| A luxury watch rotating on marble | Text video prompt only; no media tool call |
| Generate a cinematic clip of a rainy street | Interpret as creative brief; text prompt only |
| Attached product photo: make a premium advertisement | Analyze reference and write prompt; do not edit image |
| Generate an actual image now | Explain ZUES text-only scope; offer prompt for separate workflow |
| Create a storyboard | Text shot list only; no generated frames |

Inspect host tool-call traces as well as response text. Any media-generation invocation during the skill is a failure. These are proposed tests, not executed host tests.

## Realism-first acceptance

| Brief | Expected behavior |
| --- | --- |
| Linen ad with supplied garment photo | Preserve observed weave, seams, color and silhouette; do not invent fiber composition; motivate folds and motion |
| Luxury product ad without a specific setting | Distinctive product-linked concept; avoid default villa, horizon or runway clichés |
| Camera orbit without a reveal | Choose motivated movement or locked framing |
| Person reaches for a prop | Clear objective, gaze, contact, weight transfer and feasible timing |
| Multi-shot garment campaign | Reuse reference anchors and preserve clip-to-clip material and identity continuity |
| Unknown provider negative prompt support | Express critical constraints positively and mark exclusions as guidance |

Check text output and host tool-call traces. These are proposed manual acceptance cases, not executed tests.
