This page shows you all the software used in the global adjoint tomography project.

![](https://github.com/wjlei1990/GlobalAdjointTomography/blob/master/doc/figure/software.png)

### 1. Data Processing related software
* [obspy](https://github.com/obspy/obspy/wiki)
    * package for seismic data processing, the data processing library under the hood(at the lowest level).
* [pycmt3d](https://github.com/wjlei1990/pycmt3d)
    * python version of CMT3D(FORTRAN), for source inversion
* [pyflex](https://github.com/wjlei1990/pyflex)
    * python version of FLEXWIN(FORTRAN), for window selection
    * `devel` version used for now.
* [pyadjoint](https://github.com/chukren/pyadjoint)
    * python version of MEASURE_ADJ(FORTRAN), for calculating adjoint source
    * `dev` version used.
* [pytomo3d](https://github.com/wjlei1990/pytomo3d)
    * provide interface combining signal processing, window selection, adjoint source and so on
    * this package is **not binded** to any specific data format(ASDF), but it uses the `obspy.Stream`, which means it can also handle `mseed` and `sac`
    * The installation instruction is [here](https://github.com/wjlei1990/pytomo3d/blob/master/INSTALL.md). It gives you instruction on how to install `obspy`, `pyflex`, `pyadjoint` and itself. Once installed, please run the test to make sure everything works OK.

### 2. ASDF related software
* [pyasdf](https://seismicdata.github.io/pyasdf)
   * python package for the **Adaptable Seismic Data Format(ASDF)**
   * depends on `mpi4py` and `h5py`. The installation of `h5py` with correct parallel flag is critical.

* [pypaw](https://github.com/wjlei1990/pypaw)
   * package that binds the `pyasdf` and `pytomo3d`, which means it provides interface for data processing on the ASDF data.

### 3. Workflow Management(under development)
* SIMPY
    * in short for Seismic Inversion Management python toolkit
    * it uses the interface provided in the `pypaw` for data processing part, which means it needs to use ASDF.
    * it currently uses the `RADICAL-SAGA` as the workflow management tools, but will be migrated to `RADICAL-ENSEMBLE TOOLKIT` in the future.



