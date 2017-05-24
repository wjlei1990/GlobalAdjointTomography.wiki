An example on the pre-processing could be found at: `/ccs/proj/geo111/wenjie/test/simpy` and the running directory is located at `temp/temp/temp`.

software requirements include:
  * `pypaw`: data processing package
  * `simpy`: workflow management

## 1. Preparation
After the forward simulation, you will get all the synthetic seismogram. You need to copy all the synthetic to one directory for future processing using `simpy`.

### 2. Workflow.
The workflow is already stated in the [Overview](https://github.com/wjlei1990/GlobalAdjointTomography/wiki/Workflow#2-data-processing) page. For now, it is good to split the workflow into two parts.

### Sub-Workflow 1:
  1. **Signal processing** on the observed seismogram
  1. **Signal processing** on the synthetic seismogram
  1. **Window selection**
  1. **Measurements** in windows
  1. **Filtering windows** based on the measurements

### Step between workflow 1 and 2

generate the category weights)

### Sub-Workflow 2:
  1. Create **weights** on windows(filtered ones)
  1. Create **raw adjoint sources**(on filtered windows)
  1. **Combine adjoint sources** from different category based on the raw adjoint source and window weights.
  1. Generate `STATIONS_ADJOINT` file for each event.