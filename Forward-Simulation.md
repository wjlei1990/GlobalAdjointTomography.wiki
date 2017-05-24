This page contains details about launching the forward simulation.

Software requirements includes:
  * SPECFEM3D_GLOBE: solver for running forward simulation
  * seisforward: for simple job management

## 1. Preparation
1. **Prepare data**
   * CMTSOLUTION for each earthquake event
   * STATIONS for each earthquake event
   * input model file(if use model not in SPECFEM pacakge)

1. **Compile SPECFEM and run mesher**
   1. compile SPECFEM: `bin/xmeshfem3d` and `bin/xspecfem3D` should be generated. 
   1. Run the mesh to generate the mesh file based on your model choice.

## 2. Launch forward simulation**