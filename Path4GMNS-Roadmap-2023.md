## Automation
- [ ] Use GitHub Actions to automatically conduct tests across platforms (x86_64: Windows, Linux, macOS; arm64: macOS) and package publishing to [PyPI](https://pypi.org/project/path4gmns/).

## Code Optimization and Performance Enhancement
- [X] Optimize the [C++ path engine](https://github.com/jdlph/Path4GMNS/blob/master/engine/path_engine.cpp).
- [X] Conduct code optimization per [openDTA](https://github.com/jdlph/openDTA)

## Data
- [X] Prepare a clean sample data set with consistent length and speed units for link.csv

## Documentation
- [X] Remove the legacy way of loading demand and zone info in [use cases](https://path4gmns.readthedocs.io/en/latest/usecases.html) to be consistent with the [tutorial](https://github.com/jdlph/Path4GMNS/blob/dev/tests/tutorial.ipynb).

## New Functionalities
- [X] [Simulation module](https://github.com/jdlph/Path4GMNS/blob/dev/path4gmns/simulation.py).
- [ ] Load and convert [networks of the TNTP format](https://github.com/bstabler/TransportationNetworks) to networks complying with GMNS.
- [ ] Output trajectories following the format of [Kepler trip layer](https://docs.kepler.gl/docs/user-guides/c-types-of-layers/k-trip).
- [ ] [Queueing-based volume delay function](https://www.sciencedirect.com/science/article/pii/S277258632200017X) as an alternative to the classic BPR function.
- [ ] Incorporate computation graph (CG) into the column generation module.

## Others
- [ ] Remove legacy naming.
