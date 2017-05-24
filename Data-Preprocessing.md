An example on the pre-processing could be found at: `/ccs/proj/geo111/wenjie/test/simpy` and the running directory is located at `temp/temp/temp`.

software requirements include:
  * `pypaw`: data processing package
  * `simpy`: workflow management

### 1. Preparation
After the forward simulation, you will get all the synthetic seismogram. You need to copy all the synthetic to one directory for future processing using `simpy`.

### 2. Workflow.
The workflow is already stated in the [Overview](https://github.com/wjlei1990/GlobalAdjointTomography/wiki/Workflow#2-data-processing) page. For now, it is good to split the workflow into two parts.

Workflow 1:
  1. signal processing on the observed seismogram
  2. signal processing on the synthetic seismogram
  3. window selection
  4. measurements in windows
  5. filtering windows based on the measurements
  5. (..**stop** here to generate the category weights)

Workflow 2:
  6. create weights on windows(filtered ones)
  7. create raw adjoint sources(on filtered windows)
  8. combine adjoint sources from different category based on the raw adjoint source and window weights.
  9. generate `STATIONS_ADJOINT` file for each event.