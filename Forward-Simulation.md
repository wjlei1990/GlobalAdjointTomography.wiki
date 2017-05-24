This page contains details about launching the forward simulation.

Software requirements includes:
  * SPECFEM3D_GLOBE: solver for running forward simulation
  * seisforward: for simple job management

## 1. Preparation
1. **Prepare input data**
   * CMTSOLUTION for each earthquake event
   * STATIONS for each earthquake event
   * input model file(if use model not in SPECFEM pacakge)

1. **Compile SPECFEM**
    * Check the `DATA/Par_file` to make sure every flag is correct.
    * Compile SPECFEM

    You will get executable, `bin/xmeshfem3d` and `bin/xspecfem3D` after success compilation.

1. **Generate mesh**
   1. Run the mesh to generate the mesh file based on your model choice

## 2. Launch forward simulation

   In this step, we used the `seisflow` to help us manage the forward simulation running on Titan. Note that even the `seisforward` should be installed and run on RHEA but job should be launched on Titan. Example for launching the M18 is located at: `/ccs/proj/geo111/wenjie/AdjointTomography/M18/forward_simulation/seisforward`. You can find some docs in `run.bash` file.

   It is **critical** to run the validator at the end of simulation, checking the output seismogram file and `OUTPUT_FILES/output_solver.txt` is valid. Sometimes the simulation will finish but there will `NAN` values generated during the calculation. Thus, it is important to parse the `output_solver.txt` files and make sure the simulation is stable.

The forward simulation will take about 8-10 minutes on 256 resolution and 100 minutes simulation. After the forward simulation, you will get synthetic seismogram files for each event.
