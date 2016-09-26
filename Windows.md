## Building on Windows
To build on Windows, the user needs to have the following things installed:
* CMake v3.5 or higher
* Visual Studio 2013
* Anaconda (for python layer support)
* NVIDIA CUDA Toolkit v7.5
* NVIDIA CUDNN v5.1
* Boost v1.59 or later
* The DeepCore dependencies package
* The DeepCore development package

The PATH environment variable must have the following location before Anaconda in the list, or CMake will find the Anaconda dependencies before our home built ones.  This could lead to issues where OpenSkyNet crashes while running.
* DeepCoreDependencies location\bin
* DeepCoreDependencies location\x64\vc12\bin

CMake may also not be able to locate the Boost libraries. If necessary, set the BOOST_INCLUDEDIR and BOOST_LIBRARYDIR to their respective locations.

## Running on Windows
To run on Windows, many of the same requirements are needed.  The rest are covered by the installer for OpenSkyNet
* Anaconda (for python layer support)
* NVIDIA CUDA Toolkit v7.5
* NVIDIA CUDNN v5.1

