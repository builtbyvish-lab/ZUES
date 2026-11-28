# ZUES v1.1.0
Human Realism update (2026-11-28), based on the supplied v1.0.0. This is an instruction skill, not trained model weights or a video generator.

## Installation (Windows PowerShell, Codex)
Extract the archive, then copy the `zues` directory to your chosen agent's skill directory. Example for a Codex setup that recognizes `$HOME/.agents/skills`:

```powershell
Expand-Archive -Path .\ZUES-v1.1.0.zip -DestinationPath .\ZUES -Force
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Copy-Item .\ZUES\zues "$HOME\.agents\skills\" -Recurse -Force
```
Confirm the skill directory for your installed client before copying. Restart/reload the client if needed. For a normal chat, supply SKILL.md as instructions and attach references as needed.

Example: “Use ZUES to produce an 8-second photorealistic luxury garment campaign, vertical, image-to-video, preserve the logo.”
Example: “Use ZUES to write a natural phone recording of a rainy street; generic model, prompt only.”

No API clients or original install scripts are bundled. The skill performs instruction-based preflight; it does not implement or run the upstream automated validators. Provider compatibility and rendered quality have not been tested.

## Human Realism update
Five routed references cover facial performance, body mechanics, acting and speech, technical 3D planning and preflight. No external API keys are required for prompt-only use. A host assistant and any separately chosen renderer have their own requirements. See CHANGELOG.md and provenance/HUMAN-REALISM.md.

Try: “Use ZUES to write an 8-second close-up of a person recognizing a friend, realistic expression progression, prompt only.” Or: “Use ZUES to plan a person standing up and picking up a mug, emphasizing weight transfer and contact.”
