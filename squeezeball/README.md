# squeezeball

A tetrahedral ball 1.67 m across (99,997 nodes, 539,181 tets): a soft core inside a
3.5 cm stiff skin.

`squeezeball.npz`:
- `vertices` (99997, 3) float64, m
- `tets` (539181, 4) int32, positively oriented
- `element_part` (539181,) uint8, each tet's index into the part arrays
- `part_names` (2,): `core`, `skin`
- `part_youngs_modulus` (2,) float64, Pa: 4e5, 1e8
- `part_poisson_ratio` (2,) float64: 0.45, 0.45
