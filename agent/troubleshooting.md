# Agent Troubleshooting Flow

```text
New UE / Blender / FBX issue
          |
          v
Record exact versions and importer route
          |
          v
Search cases/INDEX.md
          |
          v
Read case.json + full case report
          |
          v
Does the environment match?
     /              \
   Yes              Partial / No
    |                    |
    v                    v
Run read-only       Re-evaluate from
inspection          first principles
    |                    |
    v                    |
Build minimal reproduction
          |
          v
Change one variable in a derived copy
          |
          v
Verify state, transforms, geometry, logs
          |
          v
Save / close / cold reopen if in scope
          |
          v
Report PASS / FAIL / INCONCLUSIVE
and list untested behavior
```

## Minimum diagnostic record

- Engine version and changelist.
- Blender and FBX exporter versions.
- Importer/factory class.
- Import flags and effective options.
- Blueprint SCS hierarchy.
- Actual Actor Root Component.
- Actual Attach Parent for every relevant component.
- Mobility values.
- Local and world transforms.
- Mesh-local bounds and geometry signature.
- Normal/tangent import settings.
- Save/reopen state.
- Test sample count.
