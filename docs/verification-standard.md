# Verification Standard

## Verification levels

| Level | Name | Minimum evidence |
|---|---|---|
| V0 | Observation | Error, warning, or unexpected state captured in a named environment |
| V1 | Reproduction | Documented steps trigger the same behavior again |
| V2 | State inspection | Relevant object, component, importer, or asset state read directly |
| V3 | Workaround validation | A controlled change passes the stated checks |
| V4 | Persistence validation | Save, close, and cold reopen preserve the result |
| V5 | Runtime validation | PIE or standalone runtime behavior tested |
| V6 | Build validation | Cook / Package / Build tested |
| V7 | Production validation | Broader representative samples and production constraints tested |

A case may pass one level and remain untested at later levels.

## Required evidence

For a stateful Unreal Editor case, prefer:

- Engine version and changelist.
- Importer/factory identity.
- Before and after component hierarchy.
- Actual Attach Parent values.
- Mobility values.
- Relative and world transforms.
- Asset references and mesh-local data where relevant.
- Editor logs.
- Save/reopen results.
- File hashes for locked inputs and changed outputs.

## Result vocabulary

- `PASS`: every check in the explicitly stated test scope passed.
- `PASS WITH LIMITATIONS`: the scoped test passed, but one or more adjacent behaviors remain untested.
- `FAIL`: at least one required check failed.
- `INCONCLUSIVE`: evidence was insufficient to decide.
- `NOT TESTED`: the behavior was not tested.

## Single-sample rule

A single-sample test must be labelled as such. It cannot be generalized to batch imports, unrelated assets, other projects, or other engine versions without additional testing.

## Read-only before write

Start with inspection. If a workaround requires a write, isolate it in a derived copy or disposable test project, record the original state, and preserve a rollback path.
