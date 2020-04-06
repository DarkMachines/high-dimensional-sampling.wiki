# Implemented procedures

Currently the following procedures are implemented in the `high-dimensional-sampling` package. Dependencies on external optimisation libraries and installation instructions for these libraries are indicated as well. Note however that these dependencies are only necessary if you want to use *that specific* procedure (i.e. you don't need to install the dependencies for procedure A if you are going to use only procedure B).

## Optimisation

### `optimisation.Ampgo`
- `openopt`: 

### `optimisation.CMAOptimisation`
- [cma](https://github.com/CMA-ES/pycma)

      pip3 install cma

### `optimisation.GPyOpt`
- [GPyOpt](https://sheffieldml.github.io/GPyOpt/)

      pip3 install gpyopt

### `optimisation.ParticleFilter`
No dependencies on external optimisation libraries, native implementation.

### `optimisation.Pygmo`
- `pygmo`: ...

### `optimisation.PyScannerBit`
- `pyscannerbit`: ...
- `mpi4py`: ...

### `optimisation.RandomOptimisation`
No dependencies on external optimisation libraries, native implementation.

### `optimisation.TuRBO`
- `turbo`: ...

## Posterior sampling

### `posterior.RejectionSampling`
No dependencies on external optimisation libraries, native implementation.