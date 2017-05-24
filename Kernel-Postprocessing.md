The post-processing include:

1. Calculate the earthquake **source weights**: condition number of weightings as hyper-parameter
1. **Sum** all the kernels using weights and kernels
1. **Smooth** the summed kernels: smoothing length as the hyper-parameter
1. **Merge smoothed kernels**
1. **Precondition** on the smoothed kernel: precondition condition number as the hyperparameter
1. **Calculate** the update direction based on the optimization algorithm
1. **Prepare some new models** using a few step-length, say `[0.25%, 0.50%, 0.75%, 1.00%]`

Each step needs to be run manually step by step. You should check the models at each step by generating the vtk files and visualize them in `paraview`.