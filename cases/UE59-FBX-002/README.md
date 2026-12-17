# UE59-FBX-002 — Scene Import Options vs. Per-Asset Import Metadata

**Status:** `OBSERVED_UNRESOLVED`  
**Environment:** Unreal Engine 5.9.0, CL 61469031  
**Import path:** Legacy FBX Scene Import  
**Sample count:** 1 imported scene

## Summary

The tested scene-level importer and the imported Static Mesh assets exposed different values for similarly named conversion settings.

Observed values:

| Scope | Field | Readback |
|---|---|---|
| Live scene factory | `ForceFrontXAxis` | `True` |
| Per-asset `AssetImportData` | `force_front_x_axis` | `False` |
| Per-asset `AssetImportData` | `convert_scene_unit` | `False` |

This is an observed metadata difference. The evidence does not establish whether the per-asset fields are stale, scoped differently, defaulted independently, or intentionally not a full record of the scene-level operation.

## Why this matters

An automation agent must not assume that the per-asset `AssetImportData` fields are a complete audit record of every effective scene-level import option.

Likewise, it must not infer the exact scene import behavior from a single Static Mesh asset's metadata.

## Recommended investigation

1. Record the live importer/factory class.
2. Read effective options from the live scene importer before import.
3. Record the imported asset's `AssetImportData` separately.
4. Compare the two scopes without assuming they are semantically identical.
5. Test Reimport in a disposable copy before making any claim about repeatability.
6. Preserve the original scene and assets.

## Current conclusion

**Observed, unresolved.** No fix is proposed in this case.

## Known limitations

- The root cause of the metadata difference is unknown.
- Single-asset Reimport behavior is untested.
- No recommendation is made to edit `AssetImportData` fields manually.

## Public reference

[FBX Import Options Reference — UE 5.9](https://dev.epicgames.com/documentation/en-us/unreal-engine/fbx-import-options-reference-in-unreal-engine)
