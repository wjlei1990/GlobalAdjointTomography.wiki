This is the introduction to the workflow of adjoint tomography. There are several blocks in the workflow:
  1. forward simulation
  2. seismic data processing
  3. adjoint simulation
  4. post-processing
  5. go to step 1 until converge

### Forward simulation
The forward simulation generates the synthetic seismograms based on the starting model. For one forward simulation , the input files includes the CMTSOLUTION, STATIONS file(for that event), model file. After the simulation is done, you should be able to synthetic seismogram and forward wavefield saved on the disk.
