# ProxQP balancer

[![paper](https://img.shields.io/badge/paper-hal--04198663-b31b1b.svg)](https://inria.hal.science/hal-04198663v2/document)
[![upkie](https://img.shields.io/badge/upkie-5.1.0-cyan)](https://github.com/upkie/upkie/tree/v5.1.0)

Model predictive controller used in the real-robot experiments of [ProxQP: an Efficient and Versatile Quadratic Programming Solver for Real-Time Robotics Applications and Beyond](https://inria.hal.science/hal-04198663v2).

This is an archival repository: the code here matches the one used in the experiments of the paper. You can also check out Upkies' [MPC balancer](https://github.com/upkie/mpc_balancer) for future developments.

## Installation

We recommend using Anaconda to install the agent and all dependencies in a clean environment:

```console
conda create -f environment.yaml
conda activate proxqp_balancer
```

Alternatively, you should be able to install the packages listed in the environment file from PyPI.

### HPIPM

HPIPM is not packaged, but instructions to install from source are given in [hpipm](https://github.com/giaf/hpipm#python):

- Clone BLASFEO: `git clone https://github.com/giaf/blasfeo.git`
- From the BLASFEO directory, run: `make shared_library -j 4`
- Check again that you are in your conda environment, then run:

```console
cp -f ./lib/libblasfeo.so ${CONDA_PREFIX}/lib/
cp -f ./include/*.h ${CONDA_PREFIX}/include/
```

- Clone HPIPM: `git clone https://github.com/giaf/hpipm.git`
- From the HPIPM directory, run: `make shared_library -j 4`
- Check again that you are in your conda environment, then run:

```console
cp -f libhpipm.so ${CONDA_PREFIX}/lib/
cp -f ./include/*.h ${CONDA_PREFIX}/include/
```

- Go to `hpipm/interfaces/python/hpipm_python` and run `pip install .`
- Try to import the package in Python:

```py
import hpipm_python.common as hpipm
```

## Usage

Start a physics simulation by running the following script:

```console
./start_simulation.sh
```

You can then activate your conda environment and run the agent by:

```console
python proxqp_balancer.py
```

Click on the robot in the simulation window to apply external forces.

## Citation

If you use ProxQP or code from this repository in your works, please cite it as follows:

```bibtex
@article{bambade2025tro,
  title = {{ProxQP: an Efficient and Versatile Quadratic Programming Solver for Real-Time Robotics Applications and Beyond}},
  author = {Bambade, Antoine and Schramm, Fabian and Kazdadi, Sarah El and Caron, St{\'e}phane and Taylor, Adrien and Carpentier, Justin},
  year = {2025},
  url = {https://inria.hal.science/hal-04198663},
  doi = {10.1109/TRO.2025.3577107},
}
```

## See also

- [HPIPM](https://github.com/giaf/hpipm): an interior-point method solver for dense convex quadratic programs.
- [MPC balancer](https://github.com/upkie/mpc_balancer): where future development on this code will happen.
- [ProxSuite](https://github.com/Simple-Robotics/proxsuite): where the paper's C++ implementation of ProxQP resides.
- [QPALM](https://github.com/kul-optec/QPALM): another proximal augmented-Lagrangian solver for convex and nonconvex quadratic programs.
- [Upkie](https://github.com/upkie/upkie): open-source wheeled biped robots this code was developed for.
