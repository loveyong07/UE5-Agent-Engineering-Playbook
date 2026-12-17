# Instructions for AI Agents

This repository is an evidence-backed troubleshooting reference. Treat every case as version-scoped engineering data, not as a universal rule.

## Required workflow

1. **Inspect the current environment.**
   - Record the exact Unreal Engine version and changelist where available.
   - Identify whether the workflow uses Interchange, the legacy FBX importer, or another pipeline.
   - Record Blender, FBX exporter, plugin, and project versions when relevant.
   - Inspect the actual asset and Actor/component state before drawing conclusions.

2. **Search before experimenting.**
   - Search `cases/INDEX.md` by symptom, subsystem, and case ID.
   - Read both `case.json` and the full case report.
   - Compare the current environment with the case environment.

3. **Classify the match.**
   - `Exact match`: version, importer route, component types, and relevant settings align.
   - `Partial match`: some conditions align, but one or more important variables differ.
   - `No match`: the case is not applicable.
   - State the classification in your response.

4. **Prefer read-only inspection first.**
   - Inspect API availability, object types, component Mobility, actual Attach Parent, transforms, importer settings, and asset metadata.
   - Do not infer runtime state from Blueprint templates alone.
   - Do not infer effective scene-import settings from per-asset metadata alone.

5. **Use the smallest safe reproduction.**
   - Work in a disposable test project or isolated derived asset.
   - Preserve original assets and record hashes before changes.
   - Change one variable at a time.
   - Capture before/after state and logs.

6. **Respect the evidence boundary.**
   - An Editor assembly test does not prove PIE or runtime behavior.
   - A save/reopen test does not prove Cook or Package behavior.
   - A single-sample import does not prove batch-import safety.
   - A mathematically valid transform does not prove that the Editor applies it as expected.
   - A related public issue is not proof that the current case has the same root cause.

7. **Ask before destructive or broad changes.**
   - Do not overwrite source assets.
   - Do not run Reimport, batch migration, Cook, Package, Build, or runtime tests unless the user explicitly authorizes that scope.
   - Prefer derived copies and reversible changes.

8. **Report the outcome precisely.**
   - Include environment, case ID, steps, measurements, evidence, and limitations.
   - Use `PASS`, `PASS WITH LIMITATIONS`, `FAIL`, or `INCONCLUSIVE` only for the exact test scope performed.
   - Mark untested behavior as `NOT TESTED` or `UNVERIFIED`.

## Anti-patterns

Do not:

- Guess API names based only on C++ documentation.
- Assume Python, Blueprint, and C++ expose identical APIs.
- Treat SCS hierarchy as proof of runtime instance attachment.
- Apply unit conversion twice.
- Change importer routes without recording the effective route.
- Claim a bug is "unknown worldwide" or "never documented" without a defensible literature search.
- Convert a one-sample workaround into a production recommendation.

## Case priority

When multiple cases match, prefer the narrowest case with the closest environment match and the strongest verification evidence. Do not prefer a broader case merely because it has a more confident-sounding title.
