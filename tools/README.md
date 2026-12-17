# Validation Tools

No executable validation tool is included in this initial scaffold.

Planned tool candidates:

- Transform and coordinate-basis validator.
- FBX source/imported vertex comparator.
- Blueprint component attachment and Mobility audit.
- Mesh-local bounds vs. component/world-scale report.
- Normal and tangent comparison utility.
- SHA-256 manifest verifier.

A tool should be added only when its inputs, outputs, supported versions, and validation tests are documented. Prefer small standalone scripts and synthetic fixtures. Do not include scripts that modify project assets unless they have a read-only mode, explicit write mode, and a documented rollback strategy.
