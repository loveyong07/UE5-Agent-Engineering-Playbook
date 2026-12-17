# UE59-COORD-001 — Blender–FBX–Unreal Coordinate Basis Mismatch

**Status:** `VERIFIED_WITH_LIMITATIONS`  
**Environment:** Unreal Engine 5.9.0, CL 61469031  
**Sample count:** 1 imported scene plus a historical static calibration

## Coordinate contract

The source coordinate vector is:

```text
Source / Geo = (E, N, H), in metres
```

The target Unreal coordinate contract is:

```text
UE = (X, Y, Z) = 100 × (N, E, H), in centimetres
```

The factor of 100 is the metre-to-centimetre conversion. The axis order and signs must be treated separately from the unit conversion.

## Observed mappings

The tested Yaw 0 import matched:

\[
C_0 =
\begin{bmatrix}
0 & -1 & 0 \\
-1 & 0 & 0 \\
0 & 0 & 1
\end{bmatrix}
\]

A historical static Yaw 180 calibration matched:

\[
C_{180} =
\begin{bmatrix}
0 & 1 & 0 \\
1 & 0 & 0 \\
0 & 0 & 1
\end{bmatrix}
\]

The target contract is `C180`, not `C0`.

Define:

\[
S = \operatorname{diag}(-1,-1,1)
\]

Then:

\[
C_{180} = S C_0 = C_0 S
\]

`S` is a proper 180-degree rotation around the Z axis (`det(S) = +1`). Both `C0` and `C180` have determinant `-1`, reflecting the axis-basis conversion.

## Numerical checks recorded

- Blender-to-FBX world-matrix maximum element difference: approximately `1.5625e-7`.
- PH01 Yaw 0 world-vertex maximum error: approximately `4.6871e-7 cm`.
- Historical static Yaw 180 calibration maximum readback error: approximately `7.7119e-6 cm`.

These values describe the tested sample and the stated comparison methods. They are not universal importer tolerances.

## Important distinction: historical calibration vs. Blueprint adapter

The historical Yaw 180 result was a static world-baked calibration. It does **not** prove that the legacy Blueprint Scene Import workflow can natively apply a Yaw 180 import rotation.

A candidate approach was proposed: keep the already tested Yaw 0 Blueprint import and apply an outer 180-degree Z rotation around the verified scene origin. That candidate requires its own Editor-level test. It must not be described as passed until the actual Blueprint instance, attachment graph, transforms, geometry, normals, and save/reopen state are measured.

## Site placement remains separate

A correct coordinate basis does not establish the real-world placement of a scene. A local-to-site transform still requires sufficient independent control points, including non-collinear horizontal anchors and height evidence.

## Known limitations

- One imported scene sample.
- Blueprint Scene Import Yaw 180 adapter not verified here.
- Runtime behavior not verified.
- Site placement not established.
- No claim of general compatibility across Blender, FBX exporter, or UE versions.

## Public reference

[FBX Import Options Reference — UE 5.9](https://dev.epicgames.com/documentation/en-us/unreal-engine/fbx-import-options-reference-in-unreal-engine)
