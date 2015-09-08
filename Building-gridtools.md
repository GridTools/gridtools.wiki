#### ** DO NOT USE SPACES IN ANY OF YOUR PATHS **

## Contents
1. [Building the backend on DAINT/SANTIS with CUDA 6.5](Building-gridtools#building-the-backend-on-DAINT/SANTIS-with-CUDA-6.5)
2. [Building the Python interface on DAINT with CUDA 6.5](Building-gridtools#building-the-python-interface-on-daint-with-cuda-65)
  * [Creating a virtual environment](Building-gridtools#creating-a-virtual-environment)
  * [Building PySide from source](Building-gridtools#building-pyside-from-source)
  * [Configuring the remaining dependency packages](Building-gridtools#setup-the-remaining-dependency-packages)
  * [Deploying the sample `IPython` notebook](Building-gridtools#deploy-the-sample-ipython-notebook)
3. [Building the Python interface on GREINA with CUDA 7.0](Building-gridtools#building-the-python-interface-on-greina-with-cuda-70)
4. [Building the Python interface on OSX 10.10 Yosemite](Building-gridtools#building-the-python-interface-on-osx-1010-yosemite)



### Building the backend on DAINT/SANTIS with CUDA 6.5
Follow these steps to build [gridtools] (https://github.com/eth-cscs/gridtools) using [CMake] (http://www.cmake.org/) and [CUDA] (https://developer.nvidia.com/cuda-zone) on DAINT or SANTIS.

* Clone the repository and optionally change to another branch:
```
~> git clone git@github.com:eth-cscs/gridtools.git
~> cd gridtools
~gridtools> git checkout --track origin/python
```
* Create a `build` directory to contain the compiled code:
```
~gridtools> mkdir build
~gridtools> cd build 
```
* Setup the environment:
```
module switch PrgEnv-cray PrgEnv-gnu
module load cudatoolkit
module load boost/1.58.0
module load cmake
```
* Configure [CMake] (http://www.cmake.org/), making sure there are no *warning* or *error* messages:
```
~gridtools/build> cmake ..
~gridtools/build> ccmake . -DGPU_ENABLED_FUSION=/users/mbianco/fusion/include -DUSE_GPU=ON -DGTEST_ROOT=/project/csstaff/mbianco/googletest
```
* Inside the [CMake] (http://www.cmake.org/) configuration menu, review the values and create the corresponding Makefiles, by pressing [c], [e] and [g].
* Then, just issue a plain `make` or add a specific target, e.g., `make copy_stencil_cuda`.

A list of the available targets may be retrieved with the `help` target, e.g.:
```
~gridtools/build> make help
The following are some of the valid targets for this Makefile:
... all (the default if no target is provided)
... clean
... depend
... edit_cache
... rebuild_cache
... doc
... python
... gcl
... test
(...)
```


### Building the Python interface on DAINT with CUDA 6.5
* After cloning the repository as showed above, switch to the `python` branch:
```
~> git clone git@github.com:eth-cscs/gridtools.git
~> cd gridtools
~gridtools> git checkout --track origin/python
```
* Setup the environment:
```
module switch PrgEnv-cray PrgEnv-gnu
module load cudatoolkit
module load boost/1.58.0
module load cmake
module load qt
module unload ddt
module use /apps/daint/5.2.UP02/easybuild/modules/all
module load Python/3.4.3-CrayGNU-5.2.40
```

#### Creating a virtual environment
* Create a virtual environment into which we will install all the dependencies:
```
~gridtools> cd python
~gridtools/python> virtualenv --python=$( which python3 ) venv
~gridtools/python> source venv/bin/activate
(venv)~/gridtools/python> python --version
Python 3.4.3
```

#### Building PySide from source
* Build and install PySide inside the virtual environment just created:
```
cd venv
pip install wheel
curl https://pypi.python.org/packages/source/P/PySide/PySide-1.2.2.tar.gz -o PySide-1.2.2.tar.gz
tar -xvzf PySide-1.2.2.tar.gz
cd PySide-1.2.2
python setup.py bdist_wheel --qmake=$( which qmake ) --jobs=4
pip install ./dist/PySide-1.2.2-cp34-cp34m-linux_x86_64.whl
cd ..
python bin/pyside_postinstall.py -install
```

#### Setup the remaining dependency packages
* Install the rest of the Python dependency packages inside the virtual environment:
```
(venv)~/gridtools/python> pip install -r requirements.txt
```
* Open the file `${VIRTUAL_ENV}/lib/python3.4/site-packages/matplotlib/mpl-data/matplotlibrc` in a editor and make sure these two configuration settings are set to the following values, e.g.:
```
(venv)~/gridtools/python> egrep '^backend' ${VIRTUAL_ENV}/lib/python3.4/site-packages/matplotlib/mpl-data/matplotlibrc
backend     : Qt4Agg
backend.qt4 : PySide
```

#### Deploy the sample `IPython` notebook
* Set the correct values for the environment variables, e.g.:
```
export CXX=$( which g++ )
export BOOST_ROOT=/apps/daint/5.2.UP02/boost/1.58.0/gnu_482
export GRIDTOOLS_ROOT=${SCRATCH}/gridtools
export CUDATOOLKIT_HOME=/opt/nvidia/cudatoolkit6.5/6.5.14-1.0502.9613.6.1
```
* Make sure the sample notebook `Gridtools4Py.ipynb` is in the current directory:
```
(venv)~(GRIDTOOLS_ROOT)/python> ls Gridtools4Py.ipynb
Gridtools4Py.ipynb
```
* Start the IPython notebook server, e.g.:
```
(venv)~(GRIDTOOLS_ROOT)/python> ipython notebook Gridtools4Py.ipynb
2015-06-23 09:28:27.672 [NotebookApp] Using existing profile dir: '/Users/gridtools/.ipython/profile_default'
2015-06-23 09:28:27.677 [NotebookApp] Using MathJax from CDN: https://cdn.mathjax.org/mathjax/latest/MathJax.js
2015-06-23 09:28:27.693 [NotebookApp] Serving notebooks from local directory: /Users/gridtools/src/gridtools/python
2015-06-23 09:28:27.693 [NotebookApp] 0 active kernels
2015-06-23 09:28:27.693 [NotebookApp] The IPython Notebook is running at: http://localhost:8888/
2015-06-23 09:28:27.693 [NotebookApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
2015-06-23 09:28:28.476 [NotebookApp] WARNING | Notebook /Gridtools4Py.ipynb is not trusted
2015-06-23 09:28:29.382 [NotebookApp] Kernel started: 79dcba14-a1eb-4311-8496-ea2185b7b0fc
```

### Building the Python interface on GREINA with CUDA 7.0

* Setup the environment, e.g.:
```
module load gcc/4.8.4
module load cmake/2.8.9
module load python/3.4.3
module load boost/1.56_gcc4.8.4
module load cuda70/toolkit/7.0.28
```
* Follow the instructions for [creating a virtual environment](Building-gridtools#creating-a-virtual-environment).
* Follow the instructions for [building PySide from source](Building-gridtools#building-pyside-from-source).
* Follow the instructions for [setting up the remaining dependency packages](Building-gridtools#setup-the-remaining-dependency-packages).
* Before [deploying the sample IPython notebook](Building-gridtools#deploy-the-sample-ipython-notebook), make sure to the environment variables to these values:
```
export CXX=$( which g++ )
export GRIDTOOLS_ROOT=${HOME}/gridtools
export CUDATOOLKIT_HOME=/cm/shared/apps/cuda70/toolkit/7.0.28
```


### Building the Python interface on OSX 10.10 Yosemite
* *WARNING* make sure you have Python 3 installed. If that is not the case, you can download and install it [here](https://www.python.org/downloads/).
* *WARNING* use only the ``clang`` compiler version 3.6.0 or older.
* In the following steps, we use [HomeBrew](http://brew.sh) to install the system dependencies. You can install it using the following command, e.g.:
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
* Install the CUDA toolkit for Mac OSX from [this location](https://developer.nvidia.com/cuda-downloads#mac).
* Install Boost and Qt 4 using ``brew``:
```
brew install boost
brew install qt
```
* Double check your Python 3 installation:
```
pip3 install -U pip
pip3 install virtualenv
``` 
* Clone the ``python``branch of the [gridtools repository](https://github.com/eth-cscs/gridtools):
```
git clone --branch=python https://github.com/eth-cscs/gridtools.git
```
* Create a virtual environment to hold the Gridtools4Py:
```
virtualenv --no-site-packages venv
source venv/bin/activate
```
* Install ``Gridtools4Py`` using the packages available in the cloned repository:
```
(venv) $ pip install gridtools/python/dist/gridtools4py-0.0.1.tar.gz
```
* Set the following environment variables to your system's values, e.g.:
```
export CXX=$( which clang++ )
export BOOST_ROOT=/usr/local/Cellar/boost/1.58.0
export GRIDTOOLS_ROOT=${HOME}/gridtools
export CUDATOOLKIT_HOME=/usr/local/cuda
export DYLD_FALLBACK_LIBRARY_PATH=${CUDATOOLKIT_HOME}/lib
```
* Run the test cases to check the installation went ok, e.g.:
```
./gridtools/python/python_run_tests.sh
```