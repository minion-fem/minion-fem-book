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

## Beam kinematics

A beam reduces the displacement of a material point to centerline motion plus a rigid rotation of the cross-section. For bending in one local plane, the axial displacement of a point at section offset $y$ is, in principle,

$$
u(x, y) = u_0(x) - y\,\theta(x),
$$

where $u_0$ is the centerline axial displacement and $\theta$ is the section rotation. From this reduction the element carries a small set of generalized strains rather than a full strain tensor:

$$
\varepsilon = \frac{d u_0}{dx}
\quad\text{(axial)},
\qquad
\kappa = \frac{d\theta}{dx}
\quad\text{(curvature)},
$$

$$
\gamma = \frac{d w}{dx} - \theta
\quad\text{(transverse shear)},
\qquad
\varphi' = \frac{d\phi}{dx}
\quad\text{(twist rate)}.
$$

The shear measure $\gamma$ is the distinguishing feature of a Timoshenko beam: it allows the section rotation $\theta$ to differ from the slope $dw/dx$. The Euler-Bernoulli limit is recovered by enforcing $\gamma = 0$, so that $\theta = dw/dx$ and $\kappa = d^2 w / dx^2$.

## Section behavior

The beam section condenses a three-dimensional cross-section into generalized properties such as area, bending inertias, torsional resistance, and shear-related quantities. The element then relates each generalized strain to a generalized stress resultant. In principle these constitutive relations read

$$
N = EA\,\varepsilon,
\qquad
M = EI\,\kappa,
\qquad
V = k\,GA\,\gamma,
\qquad
T = GJ\,\varphi',
$$

with $N$ the axial force, $M$ the bending moment, $V$ the transverse shear, $T$ the torque, and $k$ the shear correction factor. This is the central modeling tradeoff: the element does not resolve the full stress field over the section, but it carries the section-level quantities that dominate slender-member behavior.

## From weak form to element arrays

Collecting the generalized strains as $\boldsymbol{\epsilon} = \mathbf{B}\,\mathbf{d}$, where $\mathbf{d}$ gathers the nodal DOFs, and the section response as a generalized modulus $\mathbf{D} = \operatorname{diag}(EA,\ EI,\ kGA,\ GJ,\ \ldots)$, virtual work gives the element stiffness in principle as

$$
\mathbf{K} = \int_0^L \mathbf{B}^T \mathbf{D}\, \mathbf{B}\, dx .
$$

The evaluated blocks depend on the interpolation, the shear treatment, and the quadrature each element uses, and are not reproduced here.

## Local beam frame

A beam formulation needs a local frame: one axis follows the beam centerline, and the other two describe the section directions. The section orientation is not a cosmetic detail; it defines which bending plane is associated with which section inertia.

The element is formed in this local frame and then rotated to the global system. With an orthonormal triad assembled into a rotation matrix $\mathbf{R}$, and a block-diagonal transformation $\mathbf{T}$ that applies $\mathbf{R}$ to each translational and rotational triple, the contribution in the global frame follows conceptually as

$$
\mathbf{K}_\text{global} = \mathbf{T}^T \mathbf{K}_\text{local}\,\mathbf{T}.
$$

When the beam axis and the chosen section-orientation reference become nearly parallel, the triad is ill-defined. A robust implementation must detect that case instead of silently constructing an unstable basis.

## B31, B32, and B33

B31 and B32 are Timoshenko-style beam elements in MinionFem. They retain the shear strain $\gamma$, which matters for shorter or deeper beams where the Euler-Bernoulli assumption $\gamma = 0$ becomes too restrictive.

B33 is a two-node beam element whose static response is organized around axial behavior, torsion, and bending in the two section planes. Each contribution comes from the corresponding generalized strain and section modulus above, and the local-frame view keeps them separated. The detailed stiffness blocks are part of the implementation and are not published here.

## Distributed beam loads

A uniform line load $\mathbf{q}$ acts along the structural member. Conceptually, the solver expresses the global load in the local beam frame, distributes its work consistently to the element DOFs, and assembles the contribution into the global equations. The work-equivalent forces follow in principle from

$$
\mathbf{f} = \int_0^L \mathbf{N}^T \mathbf{q}\, dx,
$$

with the same shape functions used for the displacement field, after which the result is rotated back to the global frame. MinionFem supports global PX, PY, and PZ beam line-load labels; the resulting distributed-force expressions themselves belong to the implementation.

## Output

B33 can report axial strain and stress output. Axial recovery is direct: the axial strain gives the axial force $N = EA\,\varepsilon$, and dividing by the area gives the mean axial stress $\sigma = N / A$. Bending stress recovery is a separate, richer topic, because it varies linearly through the section, $\sigma_\text{bend} = M\,y / I$, and depends on where in the cross-section the stress is evaluated.

## Modeling limits

Beam elements are efficient when section-level behavior is sufficient. They are not a substitute for solid elements when local three-dimensional stress gradients, contact patches, thick-section effects, or detailed cross-section warping dominate the response.
