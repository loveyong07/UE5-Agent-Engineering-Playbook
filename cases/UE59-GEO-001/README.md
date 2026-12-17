# UE59-GEO-001 — Hausdorff Distance vs. Paired-Vertex Maximum

**Status:** `VERIFIED_WITH_LIMITATIONS`  
**Environment:** UE 5.9.0 pipeline report review  
**Sample count:** 1 geometry comparison

## Summary

Two geometry comparison reports showed different maximum distances:

- Bidirectional point-set Hausdorff distance: approximately `259.6323 cm`.
- Same-source-vertex paired maximum distance: approximately `303.6379 cm`.

These values are not contradictory. They measure different things.

## Metric distinction

### Bidirectional Hausdorff distance

This compares the nearest-point distance between two point sets in both directions. It does not require vertex `i` in one mesh to correspond to vertex `i` in the other mesh.

### Paired-vertex maximum

This compares vertices using an explicit source-to-imported vertex correspondence. It is sensitive to vertex ordering and the validity of that correspondence.

The maximum values can differ, especially when the worst point in one metric is not the same point or relationship used by the other metric.

## Practical rule for agents

Before comparing two geometry error values:

1. Identify the metric definition.
2. Confirm whether vertex correspondence is used.
3. Confirm whether the comparison is one-way or bidirectional.
4. Confirm the coordinate space and units.
5. Identify the point or vertex producing the maximum.
6. Do not describe differing metrics as contradictory until the definitions are aligned.

## Known limitations

The reported values are specific to one sample. This case does not establish a universal tolerance for FBX import or mesh validation.
