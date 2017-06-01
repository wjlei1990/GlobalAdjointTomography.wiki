Line search

## 1. Workflow

### 1.1 Pick events subset
In the line search, the first thing you need to do is to pick a subset of events. In our inversion, we picked about 10% of the overall events.

To select subset events, you need to make sure:
  * the events are evenly distributed on the globe.
  * the data quality of events should be good. This could be, more of less, determined by the number of windows you picked.

### 1.2 Forward simulation
Launch the forward simulation for each perturbed models.

Workflow:
  1. mesh each perturbed model
  1. setup the directory for line search forward simulation using `seisforwad`
  1. copy all the perturbed models to run directory
  1. launch the forward simulations

An example for setting up:
  * the job script directory(`seisforward`) is: `/ccs/proj/geo111/wenjie/AdjointTomography/M18/line_search/line_search.forward`
  * the running directory for forward simulation is: `/lustre/atlas/proj-shared/geo111/Wenjie/M18_runbase.ls`.

In the forward simulation, you need to set the simulation type to forward simulation and `save_forward` to `false`, because you only need the seismograms to make measurements. 

### 1.3 Make measurements
1. Signal processing on the new synthetic seismograms.
2. Using the existing window to make measurements on observed and synthetic seismogram

An example for setting up:
  * job submission directory(simpy): `/ccs/proj/geo111/wenjie/AdjointTomography/M18/line_search/measurements/simpy`
  * the running directory for data processing is: `/lustre/atlas/proj-shared/geo111/Wenjie/DATA_M18.ls`.

### 1.4 Calculate overall misfit and pick the best model
Using the weights and measurements files to calculate the overall misfit in each category and overall. Pick the model with the smallest overall misfit.

The script to calculated the overall misfit is: `/ccs/proj/geo111/wenjie/AdjointTomography/M18/line_search/measurements/misfit`

### Evaluate the overall performance.
You may want to keep an eye on the overall misfit and the number of windows over iterations. The data and scripts are located in: `/ccs/proj/geo111/wenjie/AdjointTomography/compare_iterations`.