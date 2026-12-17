# Technical Stack Overview

## Scope

The initial cases come from a controlled 3D content pipeline:

```text
Blender scene
    │
    ▼
FBX export
    │
    ▼
Unreal Engine 5.9 import route
    │
    ├── Interchange FBX path (experimental in UE 5.9)
    │
    └── Legacy FBX Scene Import path
             │
             ▼
       Blueprint Scene Asset
             │
             ▼
       Actor component hierarchy
             │
             ▼
       Static Mesh assets and component transforms
             │
             ▼
       Editor-level verification
```

## Systems involved

| Layer | Responsibility | Important checks |
|---|---|---|
| Blender | Scene hierarchy, object transforms, mesh data, normals | Object transforms, axes, units, mesh-local geometry |
| FBX | Interchange format and scene/node representation | Export options, axis conversion, unit metadata, node hierarchy |
| UE import route | Converts FBX into UE assets | Effective importer/factory, scene options, normal mode |
| Blueprint SCS | Stores component templates and parent relationships | Root node, template hierarchy, Mobility |
| Actor instance | Instantiates components in a level | Actual Root Component, Attach Parent, world/local transforms |
| Static Mesh | Stores mesh-local geometry and render data | Bounds, vertices, normals, tangents, collision |
| Validation layer | Compares source and imported results | Matrix comparisons, geometry metrics, hashes, save/reopen |

## Important separation of concerns

Do not collapse these layers into one assumption:

- The FBX scene hierarchy is not the same thing as the Blueprint SCS hierarchy.
- The Blueprint SCS hierarchy is not proof that an instantiated Actor has the expected Attach Parent.
- Scene-level importer options are not necessarily represented by every per-asset import metadata field.
- A Static Mesh's local bounds are not the same as its final world-space dimensions after component transforms.
- A successful Editor import is not proof of runtime, Cook, or Package compatibility.

## Current environment snapshot

The first batch of cases was tested against:

- Unreal Engine: 5.9.0
- Changelist: 61469031
- Importer: legacy FBX Scene Import for the PH01 single-sample test
- Blender version: not captured in the publishable evidence summary
- FBX exporter version: not captured in the publishable evidence summary
- Operating system build: not captured in the publishable evidence summary

Missing environment details must be added before claiming cross-version or cross-machine reproducibility.
