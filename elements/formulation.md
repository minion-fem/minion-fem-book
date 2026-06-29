---
title: "Element Formulation"
---

# Element Formulation

Finite elements approximate a continuous field with nodal degrees of freedom and shape functions. The same idea appears across solid and structural elements, but each element family chooses a different kinematic description.

All standard isoparametric elements share the same starting point: physical coordinates and displacements are interpolated from nodal values,

$$
\mathbf{x}(\boldsymbol{\xi}) = \sum_I N_I(\boldsymbol{\xi})\mathbf{x}_I,
\qquad
\mathbf{u}(\boldsymbol{\xi}) = \sum_I N_I(\boldsymbol{\xi})\mathbf{u}_I.
$$

The Jacobian maps derivatives in the parent domain to derivatives in physical space:

$$
\mathbf{J} = \frac{\partial N}{\partial \boldsymbol{\xi}}\mathbf{x},
\qquad
\frac{\partial N}{\partial \mathbf{x}} =
\mathbf{J}^{-1}
\frac{\partial N}{\partial \boldsymbol{\xi}}.
$$

The strain-displacement matrix collects the kinematic assumptions of the element. For solid elements it maps nodal translations to continuum strain components. For structural elements it maps reduced section or line kinematics to generalized strain measures such as axial strain, curvature, shear strain, or torsion.

## Element families

MinionFem separates element formulations into two broad families:

- [Solid Elements](solid.md) discretise a continuum body directly. They include 3D continuum elements and 2D plane-stress or plane-strain idealisations.
- [Structural Elements](structural.md) reduce the continuum to line or section behavior. They include truss and beam elements.

This separation keeps the common finite-element machinery visible while making the assumptions of each element family explicit.
