# Installation

Clone into a folder named zues. For a host configured to load skills from $HOME/.agents/skills, use PowerShell:

```powershell
git clone https://github.com/builtbyvish-lab/ZUES.git zues
$skills = Join-Path $HOME '.agents/skills'
New-Item -ItemType Directory -Force $skills | Out-Null
$target = Join-Path $skills 'zues'
if (Test-Path $target) { throw 'Back up and remove the existing zues folder before installing.' }
Copy-Item -Path .\zues -Destination $target -Recurse
```

Confirm your host's skill directory before copying. Reload if needed. For ordinary chat, provide SKILL.md and relevant references. Verify the installed entry point and reference paths, then request a prompt-only test. No extra generation API key is needed for this instruction skill. Back up local changes before updates.
