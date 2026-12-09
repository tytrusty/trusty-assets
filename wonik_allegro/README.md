# wonik_allegro

The Allegro Hand v3 by Wonik Robotics, left and right, as URDF.

Source: the `wonik_allegro` folder of
[newton-assets](https://github.com/newton-physics/newton-assets), which bundles the
Allegro Hand Description. License: BSD-2-Clause, Copyright (c) 2016, SimLab, see
[LICENSE](LICENSE).

- `urdf/allegro_hand_description_left.urdf`: left hand, 16 joints
- `urdf/allegro_hand_description_right.urdf`: right hand, 16 joints
- `meshes/`: the 13 STL meshes these two files reference

Trimmed from the newton-assets folder: USD. Mesh paths were rewritten from
`package://wonik_allegro/` to relative `../` paths.

Each link's `<inertial>` keeps only its mass. The inertia tensors, from SimLab's
`allegro_hand_ros_v4` xacro, are not physical: in 13 of each hand's 21 links the largest
principal moment exceeds the sum of the other two. Their centres of mass are dropped with
them. A simulator then takes each link's centre of mass and inertia from its collision
shape, as MuJoCo Menagerie's `wonik_allegro` does.
