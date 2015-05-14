MeshOpt can be built from source, or can be run from the binary provided in the root directory MESHOPT_ROOT/bin.

## Building from source

### Dependencies
MeshOpt links to four external libraries:
* OpenCascade -- [http://www.opencascade.org/](http://www.opencascade.org/)
*  BLAS/LAPACK -- eg. OpenBLAS [https://github.com/xianyi/OpenBLAS/](https://github.com/xianyi/OpenBLAS/)
*  Armadillo (wrapper or BLAS) --[ http://arma.sourceforge.net/]( http://arma.sourceforge.net/)
*  libLBFGS -- [http://www.chokkan.org/software/liblbfgs/](http://www.chokkan.org/software/liblbfgs/)

The path to the OpenCascade installation root (most likely /usr if you install with a package installer) must be passed to CMake when configuring. A sample configuration script is provided in the project root directory Demo.

The other three libraries will be downloaded and installed automatically if their CMake variables are not set by the user. See the sample installation script for an example of how to override the BLAS/LAPACK libraries.


1. Clone the project: `git clone https://github.com/johnmoore4/MeshOpt.git`
2. Generate an installation script. See the sample script for more details.
3. Run the installation script: `sh install_script.sh`
4. Build and install the project: `make install`

## Running MeshOpt
MeshOpt must be run in a directory containing a MeshOpt.config file. This file points to the geometry definition file and GMSH file in addition to specifying various runtime parameters. MeshOpt does not currently accept any command line arguments.
