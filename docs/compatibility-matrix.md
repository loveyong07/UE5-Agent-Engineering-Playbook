# Compatibility Matrix

This matrix records only what was tested or directly observed. Blank or unknown values are not implied to be compatible.

## Unreal Engine 5.9.0 — CL 61469031

| Area | Finding | Status | Scope / limitation |
|---|---|---|---|
| Python Root Component access | `get_root_component()` raised `AttributeError` in the tested editor context; later read-only property paths returned `DefaultSceneRoot` | Evidence pending | Exact working member expressions must be recovered before publishing runnable code |
| Blueprint SCS vs. Actor attachment | SCS parent declarations did not guarantee successful instance attachment | Verified with limitations | One FBX Scene Import Blueprint sample |
| Static child / Movable root | Six direct static child components had no actual Attach Parent under the Movable root | Verified with limitations | Specific imported Blueprint composition |
| Derived Static root | Changing only the derived Blueprint root Mobility to Static restored attachment | Verified with limitations | Editor assembly and cold save/reopen only |
| Interchange FBX To-Level route | FBX support was documented as experimental; `ToLevel` route flag affected the standard import path | Verified with limitations | Route discovery and one legacy importer sample |
| Legacy FBX Scene Import | `FbxSceneImportFactory` was invoked for the tested single-sample import | Verified with limitations | No batch-import claim |
| Yaw 0 coordinate basis | Observed mapping matched `C0` and did not match the target coordinate contract | Verified with limitations | One sample; site placement remains unresolved |
| Historical Yaw 180 static calibration | Static world-baked calibration matched `C180` | Verified with limitations | Does not prove Blueprint Scene Import Yaw 180 |
| Static-root Blueprint Yaw 180 adapter | C1S passed a single-sample UE Editor static-placement test | Verified with limitations | Pivot verified; no PIE/runtime, Cook, Package, Reimport, or site-placement claim |
| Unit scale | A 1×1×1 mesh-local ruler combined with component scale 100 produced an assembled 100 cm ruler | Verified with limitations | Do not use the mesh bare or apply conversion twice |
| Normals | `Import Normals` preserved source normals; UE recomputed tangents with MikkTSpace | Verified with limitations | Source tangents not validated |
| AssetImportData vs. scene options | Per-asset metadata fields differed from the scene-level factory option values | Observed, unresolved | Reimport behavior not tested |
| Reimport | Not tested | Unverified | No safety claim |
| Runtime / PIE transform behavior | Not tested in these cases | Unverified | Editor-level result only |
| Cook / Package / Build | Not tested | Unverified | No shipping claim |

## Environment details still needed

The initial publishable summaries do not preserve all toolchain details. Before adding cross-version claims, capture:

- Exact Blender version and build.
- Exact FBX exporter version and settings.
- Windows edition and build.
- Enabled Unreal plugins and versions.
- Project-level import settings.
- Whether the test uses a clean project or an existing project.

## Interpretation

A `Verified with limitations` entry means only that the exact test scope passed. It is not a general compatibility guarantee.
