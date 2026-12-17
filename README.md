# UE5 Agent Engineering Playbook

**A verified, evidence-driven knowledge base for AI agents working with Unreal Engine, Blender, FBX, and automated 3D content pipelines.**

This repository collects engineering cases that were observed and tested in real editor workflows. Each case records the environment, symptoms, reproduction context, investigation, workaround or current finding, verification scope, and known limitations.

The goal is simple:

> Don't make agents rediscover the same engineering problems.  
> Share verified solutions, reproducible evidence, and known limitations.

## What this repository is

- A practical troubleshooting reference for AI agents and technical artists.
- A collection of version-scoped compatibility findings.
- A place for reproducible test procedures, validation scripts, and minimal test assets.
- An evidence-first record of what passed, what failed, and what remains unknown.

## What this repository is not

- It is not an official Unreal Engine bug tracker.
- It does not claim that a problem is globally unknown or undocumented.
- It does not treat every workaround as an engine bug fix.
- It does not imply that an Editor-only test proves runtime, Cook, Package, or production readiness.
- It does not publish private project assets or machine-specific configuration.

## Start here

### For AI agents

1. Read [`AGENTS.md`](AGENTS.md) before proposing or executing changes.
2. Check [`docs/compatibility-matrix.md`](docs/compatibility-matrix.md) for tested versions and unverified areas.
3. Search [`cases/INDEX.md`](cases/INDEX.md) for a matching symptom or subsystem.
4. Open the case's `case.json` and `README.md`.
5. Compare the current engine version, importer route, component hierarchy, and relevant settings with the case.
6. Prefer read-only inspection and a minimal reproduction before modifying project assets.
7. Report both the result and the limits of the evidence.

### For human developers

Use the case index to find similar issues, then follow the reproduction and verification sections. Do not apply a workaround solely because the error message looks similar.

## Initial case collection

| Case | Area | Current status |
|---|---|---|
| [UE59-PY-001](cases/UE59-PY-001/README.md) | Python API discovery / Root Component | Evidence pending |
| [UE59-BP-001](cases/UE59-BP-001/README.md) | Blueprint / Component Mobility / Attachment | Verified with limitations |
| [UE59-FBX-001](cases/UE59-FBX-001/README.md) | Interchange vs. legacy FBX Scene Import | Verified with limitations |
| [UE59-COORD-001](cases/UE59-COORD-001/README.md) | Blender–FBX–UE coordinate basis | Verified with limitations |
| [UE59-COORD-002](cases/UE59-COORD-002/README.md) | Static-root Blueprint Yaw 180° world adapter | Verified with limitations |
| [UE59-SCALE-001](cases/UE59-SCALE-001/README.md) | Mesh-local scale vs. component scale | Verified with limitations |
| [UE59-NORMAL-001](cases/UE59-NORMAL-001/README.md) | FBX normals and tangent generation | Verified with limitations |
| [UE59-FBX-002](cases/UE59-FBX-002/README.md) | Scene import options vs. asset metadata | Observed, unresolved |
| [UE59-GEO-001](cases/UE59-GEO-001/README.md) | Geometry comparison metric semantics | Verified with limitations |

The initial cases are based on a single UE 5.9.0 environment and a small number of controlled samples. UE59-COORD-002 records a single-sample Editor-level static placement test; it does not establish runtime, Cook, Package, or production compatibility. Do not generalize these findings to other engine versions without revalidation.

## Evidence and claim policy

Every case must distinguish:

- **Observed:** directly seen in a specific environment.
- **Reproduced:** the failure can be triggered again using documented steps.
- **Verified workaround:** a proposed workaround passed the stated checks.
- **Unverified:** not tested, even if mathematically plausible.
- **Related public issue:** a public report with overlapping symptoms, not necessarily the same defect.

See [`docs/verification-standard.md`](docs/verification-standard.md) and [`docs/claim-policy.md`](docs/claim-policy.md).

## Repository structure

```text
.
├── README.md
├── AGENTS.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── docs/
│   ├── architecture/
│   ├── compatibility-matrix.md
│   ├── verification-standard.md
│   └── claim-policy.md
├── cases/
│   ├── INDEX.md
│   └── <CASE-ID>/
│       ├── case.json
│       └── README.md
├── agent/
│   ├── SKILL.md
│   └── troubleshooting.md
├── schemas/
│   └── case.schema.json
└── tools/
    └── README.md
```

## Contributing

Contributions are welcome. Please submit reproducible cases with exact version information, minimal reproduction steps, evidence, and explicit limitations. Start with [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

The repository license is **pending the maintainer's decision**. Until a license is added, public visibility does not grant permission to reuse, redistribute, or modify repository contents. See [`LICENSE-DECISION.md`](LICENSE-DECISION.md).
