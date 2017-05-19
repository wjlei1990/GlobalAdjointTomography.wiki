This is the introduction to the workflow of adjoint tomography. There are several blocks in the workflow:
  1. forward simulation
  2. seismic data processing
  3. adjoint simulation
  4. post-processing
  5. go to step 1 until converge

## 1. Forward simulation
The forward simulation generates the synthetic seismograms based on the starting model. For one forward simulation , the input files includes:
  * CMTSOLUTION
  * STATIONS file(for that event)
  * model file

Set the `SIMULATION_TYPE=1` and `SAVE_FORWARD=true` in the `DATA/PAR_FILE`
After the simulation is done, you should be able to get synthetic seismogram and forward wavefield saved on the disk.

On Titan, you should check not only the existence of output files, also the stability of forward simulation by checking the `OUTPUT_FILES/output_solver.txt` file. This validation function is already included in the package of `seisforward`.
 