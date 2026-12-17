# Case Index

| ID | Subsystem | Symptom / finding | Status |
|---|---|---|---|
| [UE59-PY-001](UE59-PY-001/README.md) | Python API | Root Component getter attempt raises `AttributeError` | Evidence pending |
| [UE59-BP-001](UE59-BP-001/README.md) | Blueprint / Mobility | Static components fail to attach under a Movable root in an imported Blueprint instance | Verified with limitations |
| [UE59-FBX-001](UE59-FBX-001/README.md) | FBX importer | Distinguishing Interchange and legacy FBX Scene Import routes | Verified with limitations |
| [UE59-COORD-001](UE59-COORD-001/README.md) | Coordinate systems | Blender–FBX–UE axis mapping differs by import orientation | Verified with limitations |
| [UE59-COORD-002](UE59-COORD-002/README.md) | Coordinate systems / Blueprint adapter | Static-root Blueprint outer Yaw 180° placement | Verified with limitations |
| [UE59-SCALE-001](UE59-SCALE-001/README.md) | Units / transforms | Mesh-local bounds and component scale produce different final dimensions | Verified with limitations |
| [UE59-NORMAL-001](UE59-NORMAL-001/README.md) | Normals / tangents | Import Normals preserves normals while tangents are recomputed | Verified with limitations |
| [UE59-FBX-002](UE59-FBX-002/README.md) | Import metadata | Per-asset AssetImportData does not mirror scene-level options | Observed, unresolved |
| [UE59-GEO-001](UE59-GEO-001/README.md) | Geometry validation | Hausdorff distance and paired-vertex maximum are different metrics | Verified with limitations |

## Search terms for agents

`RootComponent`, `get_root_component`, `Mobility`, `AttachParent`, `SCS`, `FbxSceneImportFactory`, `Interchange`, `ToLevel`, `ForceFrontXAxis`, `ImportRotation`, `C0`, `C180`, `Yaw 180`, `Static Root`, `MikkTSpace`, `ImportNormals`, `AssetImportData`, `unit scale`, `Hausdorff`.
