# UE59-PY-001 — Root Component API Discovery in UE 5.9 Python

**Status:** `EVIDENCE_PENDING`  
**Environment:** Unreal Engine 5.9.0, CL 61469031  
**Category:** Python API / Editor scripting

## Summary

A direct attempt to call:

```python
actor.get_root_component()
```

raised `AttributeError` in the tested UE 5.9 editor context.

This establishes only that the attempted member was not available in the expected form on that Python object in that environment. It does **not** establish that Unreal Engine cannot expose or retrieve the Root Component.

A later read-only audit obtained `DefaultSceneRoot` through two property-access paths and both returned the same component. The exact successful expressions have not yet been recovered into the publishable evidence set, so this case is intentionally not presented as a copy-paste solution.

## Observed behavior

- Attempted API call: `get_root_component()`
- Result: `AttributeError`
- Later audit result: two independent read-only property-access paths resolved the same `DefaultSceneRoot`.
- Pivot audit: the Root Component pivot, Actor pivot, and FBX scene origin were reported as coincident in the tested sample.

## Recommended investigation pattern

1. Record the exact object type and engine build.
2. Inspect the actual Python object in the running Editor process.
3. Enumerate available attributes and callable members rather than guessing names.
4. Check the UE Python API reference for the installed version.
5. Check editor properties separately from ordinary Python attributes.
6. Verify the returned object type.
7. Use a second independent read-only path to cross-check the result.
8. Record the exact successful expression and output in the case evidence.

Do not assume that a C++ method, Blueprint node, and Python member share the same exposed name or availability.

## Root-cause assessment

**Not established.** The available evidence supports an API-surface mismatch in the tested Python context, not a missing engine capability.

## Verification

| Check | Result |
|---|---|
| Direct `get_root_component()` attempt | FAIL (`AttributeError`) |
| Read-only Root Component resolution through two paths | PASS, exact expressions pending |
| Cross-check result | Both resolved `DefaultSceneRoot` |
| Generic reusable snippet | Not published |

## Known limitations

- Exact working property expressions are not yet documented.
- No minimal reproduction script is included.
- No claim is made about other UE versions or custom engine builds.

## Public references

- [Scripting the Unreal Editor Using Python — UE 5.9](https://dev.epicgames.com/documentation/en-us/unreal-engine/scripting-the-unreal-editor-using-python)
- [Unreal Python API Reference](https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/)

Epic notes that the Python API is reflected from what is exposed in the running environment and that the published API reference is not exhaustive for plugin-provided functionality. This supports checking the local Editor environment rather than relying on guessed API names.
