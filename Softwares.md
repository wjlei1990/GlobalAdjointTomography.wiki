This page shows you all the software used in the global adjoint tomography project.

![](https://github.com/wjlei1990/GlobalAdjointTomography/blob/master/doc/figure/software.png)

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
    * this package is not binded to any specific data format(ASDF), but it uses the `obspy.Stream`, which means it can also handle `mseed` and `sac`.

