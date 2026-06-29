---
title: "Structural Elements"
---

# Structural Elements

Structural elements reduce a three-dimensional continuum member to a lower-dimensional model. Instead of resolving every stress component throughout the volume, they keep only the generalized deformation modes needed for a class of slender or section-dominated structures.

This reduction is powerful, but it is also an assumption. A structural element is accurate when its retained kinematics match the physics of the member. It is misleading when the omitted deformation modes matter.

## Truss versus beam kinematics

A truss element keeps only axial deformation along its centerline. It is appropriate when the member is pinned or otherwise modeled as carrying axial force without bending moment transfer.

A beam element keeps richer section behavior. It tracks translations and rotations, so it can represent axial deformation, bending, shear effects, and torsion depending on the formulation.

| Family | Main unknowns | Main behavior | MinionFem elements |
|---|---|---|---|
| Truss | translations | axial force | T3D2, T3D3 |
| Beam | translations and rotations | axial, bending, shear, torsion | B31, B32, B33 |

## Why this matters in implementation

The solver infrastructure for structural elements still looks like finite elements: gather nodal DOFs, evaluate element kinematics, compute internal force and tangent contributions, and assemble into global sparse arrays. The difference is that the strain measures are generalized structural strains rather than full continuum strain tensors.

See [Truss Elements](truss.md) and [Beam Elements](beam.md) for the element-family details.
