---
title: "Beam Elements"
---

# Beam Elements

Beam elements model slender members whose cross-sections can translate and rotate. Compared with truss elements, beams retain more structural behavior: axial deformation, bending, shear effects, and torsion.

## Degrees of freedom

MinionFem beam elements use six degrees of freedom per node:

$$
[u_x,\ u_y,\ u_z,\ \theta_x,\ \theta_y,\ \theta_z].
$$

The translational DOFs describe centerline motion. The rotational DOFs describe section orientation. This is what allows a beam to transmit bending and torsional effects.

## Local beam frame

A beam formulation needs a local frame. One axis follows the beam centerline; the other two describe the section directions. The section orientation is not a cosmetic detail: it defines which bending plane is associated with which section inertia.

When the beam axis and section orientation become nearly parallel, the local frame is ill-defined. A robust implementation must detect that case instead of silently constructing an unstable basis.

## Section behavior

The beam section condenses a three-dimensional cross-section into generalized properties such as area, bending inertias, torsional resistance, and shear-related quantities. The beam element then uses those properties to relate generalized strains to generalized stress resultants.

This is the central modeling tradeoff: the element does not resolve the full stress field over the section, but it carries the section-level quantities that dominate slender-member behavior.

## B31, B32, and B33

B31 and B32 are Timoshenko-style beam elements in MinionFem. They retain shear deformation effects, which matters for shorter or deeper beams where Euler-Bernoulli assumptions become too restrictive.

B33 is a two-node beam element with static behavior organized around axial response, torsion, and bending in the two section planes. The documentation should explain those contributions conceptually and describe how the local-frame view separates them. It should not publish closed-form stiffness blocks.

## Distributed beam loads

Uniform line loads are interpreted as loads acting along the structural member. Conceptually, the solver must express a global load in the local beam frame, distribute its work consistently to the element DOFs, and assemble the resulting contribution into the global equations.

The page may mention that MinionFem supports global PX, PY, and PZ beam line-load labels. It should not give equivalent nodal load vectors.

## Output and limitations

B33 can report axial strain and stress output. The documentation should explain why axial recovery is meaningful for a beam member and why bending stress recovery is a separate, richer topic.

B33 mass and frequency analysis are not implemented.

## Modeling limits

Beam elements are efficient when section-level behavior is sufficient. They are not a substitute for solid elements when local three-dimensional stress gradients, contact patches, thick-section effects, or detailed cross-section warping dominate the response.
