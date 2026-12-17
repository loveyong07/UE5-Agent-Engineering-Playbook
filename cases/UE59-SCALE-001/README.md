# UE59-SCALE-001 — Mesh-Local Bounds vs. Component Scale

**Status:** `VERIFIED_WITH_LIMITATIONS`  
**Environment:** Unreal Engine 5.9.0, CL 61469031  
**Sample count:** 1 ruler mesh in one Blueprint assembly

## Summary

The tested ruler Static Mesh had local bounds of:

```text
1 × 1 × 1 UE units
```

The Blueprint component applying that mesh had a scale of approximately:

```text
(100, 100, 100)
```

The assembled ruler therefore measured approximately:

```text
100 × 100 × 100 cm
```

The 100× conversion was carried by the Blueprint component transform, not baked into the mesh-local vertices.

## Failure mode to avoid

If an agent extracts the Static Mesh and places it directly into a level without reproducing the component transform, it will not have the same dimensions as the Blueprint assembly.

Applying another 100× conversion on top of the existing component scale can also create a 10,000× result.

## Recommended inspection

Before changing scale or reusing an imported mesh:

1. Inspect the Static Mesh local bounds.
2. Inspect the owning Blueprint component scale.
3. Inspect the Actor/root transform.
4. Calculate the final world-space dimensions.
5. Compare the assembled result against a known ruler or calibration object.
6. Record where the unit conversion is applied: mesh vertices, component transform, Actor transform, or a combination.

## Verification

| Check | Result |
|---|---|
| Mesh-local bounds | `1 × 1 × 1` UE units |
| Component scale | `100 × 100 × 100` |
| Assembled ruler | Approximately `100 × 100 × 100 cm` |
| Unit conversion baked into mesh vertices | No, not in this sample |
| Bare mesh certified for direct reuse | No |

## Known limitations

This is a single-sample finding. Do not assume all imported meshes store unit conversion at the same transform level.
