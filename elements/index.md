---
title: "Finite Element"
---

# Finite Element

The finite element method discretises a continuous PDE into a system of algebraic equations by dividing the domain into elements and approximating the solution with piecewise polynomial basis functions. This section covers element formulations from first principles — shape functions, numerical integration, and the modifications needed for large deformation and nearly incompressible materials.

- [Element Formulation](formulation.md) — common interpolation, mapping, and kinematic ideas across element families
- [Solid Elements](solid.md) — C3D, CPS, and CPE continuum elements
- [Structural Elements](structural.md) — reduced line/section elements for truss and beam behavior
- Geometric nonlinearity — Updated Lagrangian, Hughes-Winget stress rotation, geometric stiffness
- [Numerical Integration](integration.md) — Gauss quadrature rules for triangles, quads, tetrahedra, hexahedra
- [Volumetric Locking](locking.md) — why linear hex locks for incompressible materials, and the B-bar fix
