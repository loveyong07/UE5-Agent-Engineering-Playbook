# UE59-NORMAL-001 — FBX Source Normals and Tangent Generation

**Status:** `VERIFIED_WITH_LIMITATIONS`  
**Environment:** Unreal Engine 5.9.0, CL 61469031  
**Import path:** Legacy FBX Scene Import  
**Sample count:** 1

## Summary

The legacy FBX Scene Import UI used `Compute Normals` as its observed default in the tested workflow.

For the source-normal preservation test, the import option was explicitly set to:

```text
Normal Import Method = Import Normals
Normal Generation Method = MikkTSpace
```

In this mode, the source normals were imported while tangents were computed by the engine.

## Verification

The PH01 sample recorded:

| Check | Result |
|---|---|
| Face-corner normals read back | 219 / 219 |
| Maximum angular difference | Approximately `1.21 × 10⁻⁶°` |
| Source normals preserved | PASS |
| Tangents recomputed by UE | Yes, MikkTSpace |
| Source tangents preserved | Not tested |

## Practical rule

Do not treat these options as interchangeable:

- `Compute Normals`: the engine computes normals and tangents.
- `Import Normals`: normals are imported; tangents are computed by the engine.
- `Import Normals and Tangents`: normals and tangents are imported.

If source normals matter, read back the effective option from the actual importer instance and verify the imported normals. Do not rely only on the dialog's default state.

## Known limitations

- One sample only.
- Source tangent preservation is unverified.
- The test does not establish identical shading across all meshes or material setups.

## Public reference

[FBX Import Options Reference — UE 5.9](https://dev.epicgames.com/documentation/en-us/unreal-engine/fbx-import-options-reference-in-unreal-engine)

Epic's documentation describes the distinction between `Compute Normals`, `Import Normals`, and `Import Normals and Tangents`.
