# affine_sample

A two-armed torso as URDF, made for trusty's `examples/python/affine/articulation.py`.

`affine_sample.urdf`: 13 links, a root and on each side three shoulder links, an elbow link
and two wrist links, joined by 12 revolute joints with angle and speed limits. Every link's
visual and collision geometry is boxes, cylinders, spheres or a capsule, so the file needs
no meshes, and every link has a mass.

License: CC BY 4.0, the repository's own (see the root README).
