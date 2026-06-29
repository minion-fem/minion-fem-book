---
title: "Truss Elements"
---

# Truss Elements

Truss elements model slender members that carry axial force along their centerline. They do not carry bending moment, transverse shear, or torsion. This makes the formulation compact, but it also means the model is only appropriate when axial behavior dominates.

## Degrees of freedom

MinionFem truss elements use translational degrees of freedom only:

$$
[u_x,\ u_y,\ u_z]
$$

at each node. There are no rotational DOFs. The element direction is determined from the nodal geometry, and the displacement field is interpreted through that direction.

## Axial kinematics

The central idea is projection. A truss does not use the full continuum strain tensor; it asks how much relative motion occurs along the member axis. In a small-strain setting, the axial strain is obtained from the displacement variation along the element direction.

This gives a scalar strain measure. The cross-section and material model then turn that scalar strain into axial stress or axial force. In the weak form, this axial response produces the element internal force and tangent contribution.

## T3D2 and T3D3

T3D2 is the two-node linear truss. Its interpolation is simple and its axial strain is constant for a straight member under a linear displacement field.

T3D3 is the three-node quadratic truss. It adds a mid-node, which allows a richer displacement variation along the member. MinionFem uses end-mid-end ordering for this element family.

## Mass and frequency analysis

For frequency analysis, a truss element contributes both stiffness and inertia. T3D2 uses a lumped mass concept, while T3D3 uses a consistent mass concept. The important modeling point is that the mass follows the same reduced line-element view as the stiffness: inertia is distributed along the structural member, not through a full 3D volume mesh.

## Large deformation

T3D2 supports a nonlinear-geometry path. The theory is based on measuring stretch from the changing member length and accounting for the way current axial force affects the tangent response. This is the same physical idea behind stress stiffening: an already-loaded member responds differently to additional perturbations.

T3D3 does not currently support NLGEOM in MinionFem.

## Modeling limits

A truss is a good model when axial load transfer is the intended behavior. It is not a substitute for a beam when rotational continuity, bending stiffness, lateral shear behavior, or torsion matters.
