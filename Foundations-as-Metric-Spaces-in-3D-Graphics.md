Foundations as Metric Spaces in 3D Graphics

In computer graphics and simulation (such as Unreal Engine), the placement, rotation, and scaling of objects is governed by tensor mathematics operating within 3D vector spaces. Each object is modeled not just by its physical form, but by the metric space it occupies and defines. This is more than a spatial convenience—it is a hierarchical tensor field.

1. Vector Spaces and Basis Vectors

Let V be a 3-dimensional real vector space, defined over ℝ³. Any point or object in this space can be expressed as a linear combination of basis vectors:



Where:

 are the orthonormal basis vectors of the global (world) space.

 represent the scalar components.

2. Tensors and Metric Spaces

A tensor  in this context is a multilinear map that defines how vectors interact within the space—used to compute quantities like angle, distance, and transformation. The metric tensor  defines the local geometry:



Where:

 and  are the basis vectors at a given point.

 captures how space is shaped locally (e.g., flat, sloped, distorted).

In flat Euclidean space, this reduces to the identity matrix.

3. Local Coordinate Systems

Each object defines its own local vector space , embedded within its parent space . This is accomplished by transforming the global basis into a new set of basis vectors:



Where:

 is the transformation matrix from world space to local space.

 is a vector in world coordinates.

 is the vector in local (foundation-aligned) coordinates.

4. Foundations as Anchored Metric Spaces

A foundation is the definition of a new metric space  with:

A position vector  (origin of the local space)

A rotation matrix  defining orientation

A scale tensor  defining stretch/shear

A composite transform 

The foundation's transform sets the local frame:



Any entity placed “on” the foundation operates within this local metric space , meaning it:

Inherits terrain conformance (via normal projection)

Aligns its own basis to the foundation's

Defines its own nested space for attachments or children

5. Nesting of Metric Spaces

Each foundation acts recursively:



Where each  defines a subspace via its local transform. This allows hierarchical spatial reasoning, such as:

Crop tiles aligned to a foundation

Buildings nested in terrain-aligned bases

Modular placements in a curved world

Each level contains its own metric space, defined by its basis vectors and transformation tensor.

Summary

In real-time 3D engines:

Every object defines a metric space

Foundations anchor new vector spaces to terrain

Local spaces are implemented through tensor transforms

Nested spaces form a recursive structure of basis-relative objects

This tensor-based abstraction enables seamless nesting, terrain-conformance, and modular construction in complex 3D environments.

