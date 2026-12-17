# Claim and Publication Policy

## Do not overclaim novelty

A problem encountered in one project is not automatically a new engine bug. Public issue trackers, private support cases, forums, and internal reports may contain related findings.

Use these labels:

- `Observed in our test environment`
- `Reproduced in the stated environment`
- `Related to a public issue`
- `No exact public match found in the sources searched as of <date>`
- `Root cause not established`

Avoid:

- `The world's first discovery`
- `Never documented anywhere`
- `Unreal Engine is broken`
- `Fixed permanently`

unless unusually strong evidence supports the claim.

## Separate engine behavior from pipeline behavior

A failure may be caused by:

- Expected engine constraints.
- Importer defaults.
- Project configuration.
- Version-specific API exposure.
- Data authored in Blender.
- FBX translation behavior.
- Incorrect assumptions in an automation script.
- Interactions among multiple layers.

State which layer was observed and which layer remains uncertain.

## Protect source projects

Public cases should use synthetic or minimal reproduction assets. Do not publish:

- Original production project files.
- Private Blender masters.
- Original FBX exports from a private project.
- Private source references or review packs.
- Local absolute paths.
- Usernames, tokens, credentials, or firewall configuration.
- Site-specific coordinates or proprietary location data.

## Public issue references

A related issue must be described precisely. Do not imply that it is the same reproduction unless the trigger conditions and affected code path match.
