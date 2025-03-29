# Foundations as Metric Spaces in 3D Graphics

In computer graphics and simulation (such as Unreal Engine), the placement, rotation, and scaling of objects is governed by **tensor mathematics** operating within **3D vector spaces**. Each object is modeled not just by its physical form, but by the **metric space** it occupies and defines. This is more than a spatial convenience—it is a hierarchical tensor field.

---

## 1. Vector Spaces and Basis Vectors

Let **V** be a 3-dimensional real vector space, defined over ℝ³. Any point or object in this space can be expressed as a linear combination of basis vectors:

\[
\vec{v} = x\hat{i} + y\hat{j} + z\hat{k}
\]

Where:
- \( \hat{i}, \hat{j}, \hat{k} \) are the orthonormal basis vectors of the global (world) space.
- \( x, y, z \in \mathbb{R} \) represent the scalar components.

---

## 2. Tensors and Metric Spaces

A **tensor** \( T \) in this context is a multilinear map that defines how vectors interact within the space—used to compute quantities like angle, distance, and transformation. The **metric tensor** \( g \) defines the local geometry:

\[
g_{ij} = \vec{e}_i \cdot \vec{e}_j
\]

Where:
- \( \vec{e}_i \) and \( \vec{e}_j \) are the basis vectors at a given point.
- \( g \) captures how space is shaped locally (e.g., flat, sloped, distorted).

In flat Euclidean space, this reduces to the identity matrix.

---

## 3. Local Coordinate Systems

Each object defines its **own local vector space** \( V' \), embedded within its parent space \( V \). This is accomplished by transforming the global basis into a new set of basis vectors:

\[
\vec{v}' = T \vec{v}
\]

Where:
- \( T \in \mathbb{R}^{3 \times 3} \) is the transformation matrix from world space to local space.
- \( \vec{v} \) is a vector in world coordinates.
- \( \vec{v}' \) is the vector in local (foundation-aligned) coordinates.

---

## 4. Foundations as Anchored Metric Spaces

A **foundation** is the definition of a new metric space \( M \subset \mathbb{R}^3 \) with:
- A position vector \( \vec{p}_0 \) (origin of the local space)
- A rotation matrix \( R \in SO(3) \) defining orientation
- A scale tensor \( S \in \mathbb{R}^{3 \times 3} \) defining stretch/shear
- A composite transform \( F = T \cdot R \cdot S \)

The foundation's transform sets the **local frame**:

\[
\vec{x}' = F(\vec{x} - \vec{p}_0)
\]

Any entity placed “on” the foundation operates within this local metric space \( M \), meaning it:
- Inherits terrain conformance (via normal projection)
- Aligns its own basis to the foundation's
- Defines **its own nested space** for attachments or children

---

## 5. Nesting of Metric Spaces

Each foundation acts recursively:

\[
M_0 \to M_1 \to M_2 \to \dots \to M_n
\]

Where each \( M_k \) defines a subspace via its local transform. This allows hierarchical spatial reasoning, such as:
- Crop tiles aligned to a foundation
- Buildings nested in terrain-aligned bases
- Modular placements in a curved world

Each level contains its own **metric space**, defined by its basis vectors and transformation tensor.

---

## Summary

In real-time 3D engines:
- Every object **defines** a metric space
- Foundations **anchor** new vector spaces to terrain
- Local spaces are implemented through **tensor transforms**
- Nested spaces form a recursive structure of basis-relative objects

This tensor-based abstraction enables seamless nesting, terrain-conformance, and modular construction in complex 3D environments.
