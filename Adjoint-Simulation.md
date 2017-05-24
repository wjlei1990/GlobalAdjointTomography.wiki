The adjoint simulation will take the adjoint source and forward wavefield as input, and generate kerenels as output.

## 1. Preparation
The input required at this stage for each event:
   * adjoint source file and `STATIONS_ADJOINT`
   * forward wavefield: saved at the forward stage

You have to **manually** copy adjoint source and station file into the forward job running directory from the data processing directory.

## 2. Launch adjoint simulations
Be sure to modify the `DATA/Par_file` in your job submission directory and job submission script before submit jobs. `SIMULATION_TYPE` and `SAVE_FORWARD` should be reset in the `Par_file`. You can use the same job submission script from the forward simulation, but you need to modify the `walltime`, since adjoint simulation usually takes about 25-35 minutes to finish.

