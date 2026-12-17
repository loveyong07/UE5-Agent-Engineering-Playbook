---
name: ue5-agent-engineering-playbook
description: Search and apply evidence-backed Unreal Engine, Blender, FBX, Blueprint, transform, and import-pipeline troubleshooting cases. Use before proposing fixes for matching symptoms.
---

# UE5 Agent Engineering Playbook Skill

Use this skill when troubleshooting Unreal Engine, Blender, FBX, Blueprint component attachment, importer routing, coordinate conversion, scale, normals, tangents, or geometry validation.

## Procedure

1. Read the repository `README.md` and `AGENTS.md`.
2. Inspect the current engine version, changelist, importer route, plugin state, and relevant asset/component properties.
3. Search `cases/INDEX.md` for matching symptoms.
4. Read the candidate case's `case.json` and `README.md`.
5. Classify the match as exact, partial, or no match.
6. Separate observed facts from inferred root causes.
7. Prefer read-only checks and minimal reproductions.
8. Use a derived asset or disposable project for write tests.
9. Verify only the scope actually authorized and executed.
10. Report evidence, status, and limitations.

## Safety rules

- Never overwrite source assets as a first-line troubleshooting step.
- Do not assume a Blueprint SCS tree proves actual Actor attachment.
- Do not infer effective scene importer settings from per-asset metadata alone.
- Do not apply unit conversion twice.
- Do not treat a historical static calibration as proof of a different import route.
- Do not claim runtime, Cook, Package, or production compatibility from an Editor-only test.
- Ask before Reimport, batch migration, runtime testing, Cook, Package, or Build.
