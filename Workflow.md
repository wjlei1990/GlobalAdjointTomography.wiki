This is the introduction to the workflow of adjoint tomography. There are several blocks in the workflow:
  1. forward simulation
  2. seismic data processing
  3. adjoint simulation
  4. post-processing
  5. go to step 1 until converge

# 1. Forward simulation
The forward simulation generates the synthetic seismograms based on the starting model. For one forward simulation , the input files includes:
  * CMTSOLUTION
  * STATIONS file(for that event)
  * model file

Set the `SIMULATION_TYPE=1` and `SAVE_FORWARD=true` in the `DATA/PAR_FILE`
After the simulation is done, you should be able to get synthetic seismogram and forward wavefield saved on the disk.

### 1.1 Checkpoints
On Titan, you should check not only the existence of output files, also the stability of forward simulation by checking the `OUTPUT_FILES/output_solver.txt` file. This validation function is already included in the package of `seisforward` by calling `seisforward-validate_jobs`.

# 2. Data processing.
The data processing is using observed and the synthetic waveform, generated from the forward simulation, get the adjoint source files.

### 2.1 Workflow description
The detailed data processing workflow includes:
  1. signal processing on the observed seismogram
  2. signal processing on the synthetic seismogram
  3. window selection
  4. measurements in windows
  5. filtering windows based on the measurements
  6. create weights on windows(filtered ones)
  7. create raw adjoint sources(on filtered windows)
  8. combine adjoint sources from different category based on the raw adjoint source and window weights.
  9. generate `STATIONS_ADJOINT` file for each event.

Most of the methods are already implemented in the `pypaw`. Only the adjoint stations conversion is not there yet(it is now some scripts I write, which hasn't been included in the workflow management tools).

### 2.2 Checkpoints
There are a few checkpoints which you need to pay attention to:
  * After filtering the windows, you should check carefully the statistics of measurements and windows, make sure the outliers are eliminated after this stage.
  * This is a global operation between step 5 and 6, which you need to determine the category weighting using all the windows generate for this iteration. Make sure you **STOP** here and calculate the category weightings.
  * For some events, if there is no windows selected for a period band(window file empty dictionary, as `{}`), you may see the workflow regard those jobs as failure. You need check carefully whether it is due to the failure or none windows.

# 3. Adjoint simulation.
The adjoint simulation uses the adjoint source, generated from the data processing stage, to calculate the kernels(misfit gradients).
The input files you needed at this stage:
  1. Adjoint sources files
  2. `STATIONS_ADJOINT` for each event
  3. forward wavefield saved on the disk(from forward simulation stage)

Launch the adjoint simulation and it usually takes about 25-35 minutes to run for each event on Titan using the current resolution.

### 3.1 Checkpoints
After the simulation is done, you should check both the `kernels.bp` file and `OUTPUT_FILES/output_solver.txt`, as stated in the forward simulation.

# 4. Postprocessing
The postprocessing stage will take the kernels as inputs, generate the model update.

The input files are:
  * kernels: each event will have a kernel, from the adjoint simulation stage.
  * event weighting files: to balance the geometric distribution of earthquakes.

### 1. Workflow description:
  1. calculate the earthquake source: condition number of weightings as hyper-parameter
  1. Sum all the kernels using the source weighting file.
  1. Smooth the summed kernels: smoothing length as the hyper-parameter
  1. Precondition on the smoothed kernel: precondition condition number as the hyperparameter
  1. Calculate the update direction based on the optimization algorithm
  1. Update the model using a few step-length, say 
  1. Use line search to determine the optimal step length
  1. update the model.

Compared to other blocks, the post-processing is the least computational-intensive one(if not considering the line search). After we summed all the kernels, we only need to deal with one kernel file. But this is the step that involves a lot of human interaction. Specifically, in each step, you will choose the hyper-parameter and visually check the kernels(convert them into vtk files and plot them in the `paraview`).

The line search step is very similar to the forward simulation. You just use a subset of events and various models(with different step length) to do the forward simulation. There is no need to save the forward wavefield since only the seismogram will be used.

Workflow of line search:
  1. Generate models with different perturbations, common choices are 0.25%, 0.5%, 0.75% and 1.0%.
  1. Pick a subset of events
  1. launch the forward simulation to generate seismograms.
  1. make measurements on those seismograms using on the same windows in the forward simulation.
  1. measure the misfit on different step length using the same weighting in the forward simulation.
  1. pick the model with minimum overall misfit.

The forward simulation launch and data processing is already implemented in `seisforward` and `pypaw`. Once you get the model with minimum misfit, you can get into the next iteration.

### 4.2 Checkpionts
1. Visually check the model update make sense.
2. Plot the line search misfit change.

 