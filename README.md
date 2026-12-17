# Building and running `moller-dig`

`moller-dig` takes in Geant4 simulated files from remoll and writes hardware level information. For GEMs, it converts truth hit locations and information into  strip level ADC and sample information. For Cherenkov/scintillator detectors it writes ADC and TDC information. Encoding this information is handled by [moller-counting](https://github.com/JeffersonLab/moller-counting)

## Requirements

The CMake build requires:

- CMake 3.10 or newer
- A C++17 compiler
- ROOT (Tested with 6.26.10)
- Geant4 (Tested with 11.2.1)
- A built [remoll installation](https://github.com/jeffersonlab/remoll)


## Build

From the repository root:

```sh
mkdir build
cmake -B build -DREMOLL_DIR = /path/to/remoll
cmake --build
```

If `REMOLL_DIR` is already set in the environment, CMake uses it when the
`-DREMOLL_DIR` option is omitted. 

```sh
export REMOLL_DIR=/path/to/remoll
cmake -B build
cmake --build build
```

The executable is `build/mollerdig`. If a runtime loader cannot find ROOT,
Geant4, or remoll shared libraries, set up the corresponding runtime
environment (often through the experiment's environment setup scripts or
`LD_LIBRARY_PATH`) before running it.
