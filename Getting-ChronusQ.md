# Table of Contents
 
- [Docker Image](#docker-image)
- [Compilation from Source](#compilation-from-source)
  - [Quickstart Compilation](#quickstart-compilation)
  - [Prerequisites](#prerequisites)
    - [Required external dependencies](#required-external-dependencies)
    - [ChronusQ installed dependencies](#chronusq-installed-dependencies)
    - [Libint2 for ChronusQ](#libint2-for-chronusq)
  - [MPI enabled build](#mpi-enabled-build)
    - [Prerequisites](#prerequisites-1)
    - [CMake invocation](#cmake-invocation)
  - [CMake options](#cmake-options)
  - [Tested Toolchains](#tested-toolchains)
  - [Sample Scripts](#sample-scripts)
    - [Ubuntu 26.04 / WSL: all modules](#ubuntu-2604--wsl-all-modules)
    - [macOS with Homebrew: all modules](#macos-with-homebrew-all-modules)
  - [Citations](#citations)


<br>

# Docker Image

With [Docker Desktop](https://www.docker.com/get-started) installed on your local machine, you can pull the Chronus Quantum images using: 
```
docker pull uwligroup/chronusq
```
If you need a specific version, use `-t` and specify a valid version tag:
```
docker pull -t uwligroup/chronusq:tag
```

To run the docker image, see [running ChronusQ](running-chronusq#docker-image).


**Note that the ChronusQ Docker images are not compiled with MPI, so currently CCSD is disabled in those images.**

<br>

# Compilation from Source

## Quickstart Compilation

If you have all the prerequisites, all you have to do is:
```
git clone https://github.com/xsligroup/chronusq_public.git
mkdir chronusq_public/build && cd chronusq_public/build
cmake ..
cmake --build .
```
To install, you then run
```
cmake --build . --target install
```

To run ChronusQ after installation from source, see [running ChronusQ](running-chronusq#compiled-from-source).

<br>

## Prerequisites

### Required external dependencies

The following dependencies must be installed prior to compiling ChronusQ. All dependencies
must be compiled with a C++14 enabled compiler.

- C++14 compiler (see [notes](#tested-toolchains) below on tested compilers)
- C compiler (for LibXC)
- Fortran compiler (for LibXC)
- [CMake](http://cmake.org) build system (Version 3.11+).
- [HDF5](https://support.hdfgroup.org/HDF5/)
- [Eigen3](http://eigen.tuxfamily.org)

**MPI only:**


We refer the user to the linked documentation for the installation details of
the packages.

### ChronusQ installed dependencies

During the build process, if ChronusQ cannot find a previously built version of each of these dependencies, the missing dependencies will be downloaded and built along ChronusQ. This can drastically slow the compilation of ChronusQ, so it is recommended to install these separately if you are planning to compile ChronusQ multiple times.

- [Libint2](https://github.com/evaleev/libint/) [1] GTO integral library.
- [LibXC](http://octopus-code.org/wiki/Libxc) [2] for exchange-correlation kernel evaluation
- [GTest](https://github.com/abseil/googletest) Unit testing framework.
- [OpenBLAS](http://www.openblas.net) for threaded linear algebra (only compiled if MKL is not found)

### Libint2 for ChronusQ

A Libint2 library has been generated specifically for ChronusQ, and can be found [here](https://github.com/xsligroup/libint-cq.git). This library includes up to first order integral gradients for basis functions up to angular momentum 5 (H functions), so there are a large number of routines to compile. Because the compilation may take a while, it is recommended to install this separately if you plan to compile ChronusQ regularly. To do this, follow the procedure below:
```
git clone https://github.com/xsligroup/libint-cq.git
cd libint-cq
mkdir build && cd build
cmake ..
cmake --build . --target install
```

If you would like to speed up the installation process, you may run `make` (or your given build system) in parallel. If you would like to install to a non-default location, specify `-DCMAKE_INSTALL_PREFIX=<location/for/installation>` in your `cmake` command.

<br>


## MPI enabled build

In order to run at scale, ChronusQ uses hybrid OpenMP/MPI parallelism. The default build does _not_ enable MPI, and this must be enabled at build time. This section assumes that the user has a working knowledge of building MPI programs.

### Prerequisites

In order to build ChronusQ with MPI enabled, you need the following:

- An MPI enabled compiler (e.g. Intel MPI, MPICH, OpenMPI, etc.)
- [ScaLAPACK](http://www.netlib.org/scalapack/)

Additionally, the following are installed by ChronusQ:

- [MXX](https://github.com/patflick/mxx) C++11 MPI interface
- [CXXBLACS](https://github.com/wavefunction91/CXXBLACS) C++11 BLACS interface

### CMake invocation

The minimal CMake invocation to build ChronusQ with MPI is a simple extension of the build process above:
```
cmake -DCQ_ENABLE_MPI=On ..
```
Then you may build with your build system and install.

<br>

## CMake options

In most cases, the defaults set by ChronusQ are sufficient. For those that wish to customize ChronusQ, however, the following are available:

| Option | Type | Description |
| ------ | ---- | ----------- |
| `CQ_ENABLE_MPI` | Boolean | Whether to build ChronusQ with MPI |
| `CQ_ENABLE_TA` | Boolean | Enable TA (TiledArray) based modules |
| `CQ_ENABLE_SPARSE` | Boolean | Enable the sparse STP-DAS treatment. Requires `CQ_ENABLE_MPI=ON`; oneTBB is fetched if not found |
| `CQ_ENABLE_D3` | Boolean | Enable Grimme D3 dispersion via simple-dftd3 |

<br>

## Tested Toolchains

The following toolchains are regularly tested in the compilation of ChronusQ.

**SMP only toolchains**
- GCC 11.2.0, Eigen 3.3.7, HDF5 1.14.4, CMake 3.29.2, OpenBLAS 0.3.9

**SMP + MPI toolchain**
- GCC 11.2.0, Eigen 3.3.7, HDF5 1.14.4, CMake 3.29.2, OpenBLAS 0.3.9, SCALAPACK 2.0.2, MPICH 3.2.1

*Note:* For best performance on Intel CPUs, we highly recommend linking ChronusQ to
[MKL](https://software.intel.com/en-us/mkl) for threaded linear algebra.

## Sample Scripts

### Ubuntu 26.04 / WSL: all modules

On a fresh Ubuntu 26.04.1 LTS installation, including Ubuntu running under Windows WSL, install the build dependencies and compile ChronusQ with MPI, TA, and sparse support enabled:

```bash
sudo apt update
sudo apt install -y build-essential cmake git gfortran pkg-config wget zlib1g-dev libeigen3-dev libboost-dev
sudo apt install -y libhdf5-dev
sudo apt install -y libopenblas-dev
sudo apt install -y libopenmpi-dev libscalapack-openmpi-dev libboost-random-dev

git clone https://github.com/xsligroup/chronusq_public.git
cd chronusq_public/
mkdir build_ubuntu_release
cd build_ubuntu_release/
cmake -DCMAKE_BUILD_TYPE=Release \
      -DCQ_ENABLE_MPI=ON \
      -DCQ_ENABLE_TA=ON \
      -DCQ_ENABLE_SPARSE=ON \
      -DCQ_ENABLE_D3=ON \
      -DBUILD_TESTING=OFF \
      -DTA_TENSOR_MEM_PROFILE=ON \
      -DCMAKE_POLICY_VERSION_MINIMUM=3.5 \
      ..
make
```

This configuration builds a Release version with MPI, TA, and sparse modules enabled. Testing is disabled, and TA tensor memory profiling is enabled.

### macOS with Homebrew: all modules

On a fresh macOS installation with Homebrew, install the dependencies:

```bash
brew install scalapack libomp eigen boost hdf5 cmake
```

Homebrew installs OpenMPI and OpenBLAS as dependencies of `scalapack`.

The following compatibility links make the Homebrew OpenMP headers and libraries available in the Homebrew prefix. The paths are taken from `brew --prefix`, which is `/opt/homebrew/opt` on Apple Silicon and `/usr/local/opt` on Intel Macs:

```bash
LIBOMP=$(brew --prefix libomp)
cd /usr/local/lib
ln -s $LIBOMP/lib/libomp.a libomp.a
ln -s $LIBOMP/lib/libomp.dylib libomp.dylib
cd ../include/
ln -s $LIBOMP/include/omp.h omp.h
ln -s $LIBOMP/include/ompt.h ompt.h
ln -s $LIBOMP/include/omp-tools.h omp-tools.h
```

Clone ChronusQ, then configure and build from the directory containing the checkout:

```bash
git clone https://github.com/xsligroup/chronusq_public.git
cd chronusq_public/
mkdir build_mac_release
cd build_mac_release/
OPENBLAS=$(brew --prefix openblas)
cmake -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_C_COMPILER=mpicc \
      -DCMAKE_CXX_COMPILER=mpic++ \
      -DCMAKE_Fortran_COMPILER=mpifort \
      -DCQ_ENABLE_MPI=ON \
      -DCQ_ENABLE_TA=ON \
      -DCQ_ENABLE_SPARSE=ON \
      -DCQ_ENABLE_D3=ON \
      -DBUILD_TESTING=OFF \
      -DTA_TENSOR_MEM_PROFILE=ON \
      -DBLAS_PREFERENCE_LIST=OpenBLAS \
      -DOpenBLAS_INCLUDE_DIR=$OPENBLAS/include \
      -DOpenBLAS_LIBRARIES=$OPENBLAS/lib/libopenblas.dylib \
      -DCMAKE_POLICY_VERSION_MINIMUM=3.5 \
      ..
make
```

## Citations

[1] Edward F. Valeev; Libint: machine-generated library for efficient evaluation
      of molecular integrals over Gaussians, version 2.1.0; https://github.com/evaleev/libint/; 2015

[2] Miguel A. L. Marques; Micael J. T. Oliveira; and Tobias Burnus; Libxc: a
      library of exchange and correlation functionals for density functional 
      theory; Comput. Phys. Commun. 183, 2272 (2012) OAI: arXiv:1203.1739
