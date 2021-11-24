Current status

The 'version' column indicates the tag with the last modification.

| Geometry| version | com |
|----------|--|--|
| Basics volumes | 0.2.3 | Box, Cons, Polyhedra, Sphere, Trap, Tubs [doc](https://gam-gate.readthedocs.io/en/latest/user_guide.html#volumes) and [code](https://github.com/dsarrut/gam-gate/tree/master/gam_gate/geometry)|
| Materials | 0.2.3| `add_material_database('./data/GateMaterials.db')` see [test007_volumes.py](https://gitlab.in2p3.fr/opengamgate/gam-tests/-/blob/master/src/test007_volumes.py)
| Voxelized volumes | 0.2.3 | Read from mhd, generic pixel value to material conversion. See [test009_voxels.py](https://gitlab.in2p3.fr/opengamgate/gam-tests/-/blob/master/src/test009_voxels.py)
| Boolean vol | 0.2.3 | Working. See [test016_bool_volumes.py](https://gitlab.in2p3.fr/opengamgate/gam-tests/-/blob/master/src/test016_bool_volumes.py).
| STL vol| | not yet
| Motion | | not yet