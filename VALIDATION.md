# Validation
Passed: all five human reference routes resolve; skill version is 1.1.0; no Python executables are included. Original v1.0.0 files retained except updated README and SKILL.

Manual regression scenarios (expected routing, not executed model tests):
- Close-up smile: face + preflight; preserve facial identity.
- Walking and mug pickup: body + preflight; require support and contact.
- Two-person dialogue: acting-audio + face + preflight; speaker ownership.
- Rigged walk loop: 3d + body + preflight; verify rig and loop boundaries.
- Product-only shot: existing PRODUCT route; no human layer.

No agent runtime or video renderer was invoked; visual realism improvements are intended, not benchmarked.

## 1.2.0 validation scope
Documentation and structure update. Existing instruction behavior and reference paths retained. See tests/ for proposed manual acceptance criteria. No new agent runtime or rendering benchmark executed.
