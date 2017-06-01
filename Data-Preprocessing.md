An example on the pre-processing could be found at: `/ccs/proj/geo111/wenjie/test/simpy` and the running directory is located at `temp/temp/temp`.

software requirements include:
  * [`pypaw`](https://github.com/wjlei1990/pypaw): data processing package.
  * [`simpy`](): workflow management tools, not **open-source** at the moment.

## 1. Preparation
After the forward simulation, you will get all the synthetic seismogram. You need to copy all the synthetic to one directory for future processing using `simpy`.

## 2. Workflow.
The workflow is already stated in the [Overview](https://github.com/wjlei1990/GlobalAdjointTomography/wiki/Workflow#2-data-processing) page. For now, it is good to split the workflow into two parts.

### 2.1 Sub-Workflow 1:
  1. **Signal processing** on the observed seismogram
  1. **Signal processing** on the synthetic seismogram
  1. **Window selection**
  1. **Measurements** in windows
  1. **Filtering windows** based on the measurements

Be sure to modify:
  * `params/CreateWindows/window.17_40.param.yml`: because it contains the absolute path of window parameter file
  * `configs/proc_obsd.config.yml`: set the number of serial and simultaneous jobs 

You can plot the windows on epicenter distance using: `pypaw-plot_event_windows`. An example could be found in: `/ccs/proj/geo111/wenjie/AdjointTomography/M18/simpy/plot_windows`

### 2.2 Step between sub-workflow 1 and 2
Generate the **category weights** based on the number of windows in each category. Example is located at `/ccs/proj/geo111/wenjie/test/simpy/window_counts`. It is also good to have some statistic on the window and measurements at this stage, make sure there is no bad measurements included in this stage.

### 2.3 Sub-Workflow 2:
  1. Create **weights** on windows(filtered ones)
  1. Create **raw adjoint sources**(on filtered windows)
  1. **Combine adjoint sources** from different category based on the raw adjoint source and window weights.
  1. Generate `STATIONS_ADJOINT` file for each event.

After the pre-processing stage, you should get one adjoint ASDF file and one `STATIONS_ADJOINT` for each earthquake event. Those files will be used in the adjoint simulation stage.