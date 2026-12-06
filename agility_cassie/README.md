# agility_cassie

The Cassie biped by Agility Robotics, as MJCF.

Source: the `agility_cassie` folder of
[MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) at 526cc49, which credits the model to Agility Robotics. License: MIT, Copyright (c) 2022
Agility Robotics, see [LICENSE](LICENSE).

- `mjcf/cassie.xml`: floating base, 10 `<motor>` actuators; the leg linkages are closed
  by `<equality>` constraints
- `meshes/`: the 13 OBJ meshes and the one PNG texture it references

Trimmed from the Menagerie folder: `scene.xml`, the thumbnail, README and CHANGELOG.
Modified: `meshdir` and `texturedir` were rewritten from `assets` to `../meshes`.
