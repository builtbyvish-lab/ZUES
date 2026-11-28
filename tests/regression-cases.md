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
| R07 | Unauthorized paid render | Prompt only or request approval |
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
