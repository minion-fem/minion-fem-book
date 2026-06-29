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

The central idea is projection. A truss does not use the full continuum strain tensor; it asks how much relative motion occurs along the member axis.

For a straight member between reference node positions $\mathbf{X}_1$ and $\mathbf{X}_2$, the reference length and the unit axial direction are

$$
L = \lVert \mathbf{X}_2 - \mathbf{X}_1 \rVert,
\qquad
\mathbf{t} = \frac{\mathbf{X}_2 - \mathbf{X}_1}{L}.
$$

In a small-strain setting, the axial strain is the relative nodal displacement projected onto the member direction and normalised by length,

$$
\varepsilon = \frac{(\mathbf{u}_2 - \mathbf{u}_1)\cdot \mathbf{t}}{L}.
$$

This is a single scalar strain measure. Written compactly, $\varepsilon = \mathbf{B}\,\mathbf{d}$, where the strain-displacement operator $\mathbf{B}$ contains the direction cosines of $\mathbf{t}$ scaled by $1/L$ and $\mathbf{d}$ gathers the nodal translations.

The cross-section and material model turn that scalar strain into an axial stress $\sigma$ (or axial force $N = A\,\sigma$). The element internal force and tangent then follow from virtual work. In principle,

$$
\delta W_\text{int} = \int_0^L \sigma\, \delta\varepsilon\, A\, dx
\;\;\Longrightarrow\;\;
\mathbf{f}_\text{int} = \int_0^L A\, \mathbf{B}^T \sigma \, dx,
\qquad
\mathbf{K} = \int_0^L A\, \mathbf{B}^T E_t\, \mathbf{B}\, dx,
$$

with $E_t$ the tangent modulus of the material. These integrals are the general statement; the evaluated element arrays depend on the interpolation and quadrature chosen for each element type.

## T3D2 and T3D3

T3D2 is the two-node linear truss. On the natural coordinate $\xi \in [-1, 1]$ its shape functions are

$$
N_1 = \tfrac{1}{2}(1-\xi),
\qquad
N_2 = \tfrac{1}{2}(1+\xi).
$$

Their gradient is constant, so the axial strain is constant for a straight member under a linear displacement field, and a single integration point is sufficient.

T3D3 is the three-node quadratic truss. With end nodes $1, 2$ and mid-node $3$, the shape functions are

$$
N_1 = \tfrac{1}{2}\xi(\xi - 1),
\qquad
N_2 = \tfrac{1}{2}\xi(\xi + 1),
\qquad
N_3 = 1 - \xi^2 .
$$

The mid-node allows a richer displacement variation along the member, so axial strain varies along the element and two integration points are used. MinionFem uses end-mid-end ordering for this element family.

## Mass and frequency analysis

For frequency analysis, a truss element contributes both stiffness and inertia. The consistent mass follows the same virtual-work idea as the stiffness,

$$
\mathbf{M} = \int_0^L \rho A\, \mathbf{N}^T \mathbf{N}\, dx,
$$

where $\mathbf{N}$ collects the shape functions. A lumped mass replaces this with a diagonal approximation that distributes the total member mass $\rho A L$ to the nodes. T3D2 uses a lumped mass concept, while T3D3 uses a consistent mass concept. The important modeling point is that the mass follows the reduced line-element view: inertia is distributed along the structural member, not through a full 3D volume mesh.

## Large deformation

T3D2 supports a nonlinear-geometry path. Here the strain is measured from the changing member length. With current length $l$ and reference length $L$, the axial stretch is $\lambda = l / L$, and a finite axial strain measure such as the Green-Lagrange strain is

$$
E = \tfrac{1}{2}\left(\lambda^2 - 1\right).
$$

The tangent then gains a geometric (stress-stiffening) contribution that scales with the current axial force: an already-loaded member responds differently to additional perturbations. The exact tangent assembly is left to the implementation.

## Modeling limits

A truss is a good model when axial load transfer is the intended behavior. It is not a substitute for a beam when rotational continuity, bending stiffness, lateral shear behavior, or torsion matters.
