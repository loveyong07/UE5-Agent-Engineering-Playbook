# UE59-FBX-001 — Interchange vs. Legacy FBX Scene Import

**Status:** `VERIFIED_WITH_LIMITATIONS`  
**Environment:** Unreal Engine 5.9.0, CL 61469031  
**Sample count:** 1 actual legacy scene import

## Summary

UE 5.9 supports an experimental Interchange FBX path, including an experimental FBX Import Into Level route. A workflow labelled "Import Into Level" should not be assumed to identify the backend importer by itself.

A controlled route check established that the standard workflow entered the legacy FBX Scene Import dialog when the relevant Interchange FBX To-Level route was disabled while FBX Interchange support remained enabled.

The later single-sample import confirmed an actual `FbxSceneImportFactory` invocation.

## Route selection evidence

The tested state was:

```text
Interchange.FeatureFlags.Import.FBX.ToLevel = False
Interchange.FeatureFlags.Import.FBX         = True
```

The standard Import Into Level workflow then entered the traditional FBX Scene Import interface.

## Actual single-sample import

The subsequent PH01 test recorded one call to `FbxSceneImportFactory` and read back the effective factory configuration:

| Setting | Observed value |
|---|---|
| Output type | Blueprint Asset |
| `ForceFrontXAxis` | `True` |
| `TransformVertexToAbsolute` | `False` |
| `ImportRotation` | `0°` |
| `ToLevel` | `False` |
| FBX route flag | `True` |

The B2 route-selection test itself was canceled before importing. The actual import evidence came from the later single-sample PH01 test.

## Recommended agent procedure

1. Record the engine version and enabled plugins.
2. Record the relevant Interchange feature flags.
3. Identify the actual factory or pipeline invoked.
4. Read back effective import options from the live importer instance.
5. Do not infer the importer from the UI label alone.
6. Record whether the test was only a route-selection test or an actual import.

## Known limitations

- Verified only in UE 5.9.0 CL 61469031.
- One actual scene import.
- No batch-import validation.
- No claim that the legacy route or these flags behave identically in other UE versions.
- Per-asset Reimport behavior is not covered by this case.

## Public reference

[Importing Assets Using Interchange — UE 5.9](https://dev.epicgames.com/documentation/en-us/unreal-engine/importing-assets-using-interchange-in-unreal-engine)

Epic's UE 5.9 documentation describes FBX support through Interchange as experimental and documents the `Interchange.FeatureFlags.Import.FBX` and `Interchange.FeatureFlags.Import.FBX.ToLevel` controls.
