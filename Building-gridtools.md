### Building on SANTIS with CUDA 6.5
Follow these steps to build [gridtools] (https://github.com/eth-cscs/gridtools) using [CMake] (http://www.cmake.org/) and [CUDA] (https://developer.nvidia.com/cuda-zone) on SANTIS.

* Clone the repository and optionally change to another branch:
```
~> git clone git@github.com:eth-cscs/gridtools.git
~> cd gridtools
~gridtools> git checkout --track origin/python
```
* Create a ```build``` directory to contain the compiled code:
```
~gridtools> mkdir build
~gridtools> cd build 
```
* Setup the environment:
```
module switch PrgEnv-cray PrgEnv-gnu
module load cudatoolkit
module load boost/1.54
module load cmake
module load python
export GTEST_ROOT=/project/csstaff/mbianco/googletest
export BOOST_ROOT=/apps/santis/boost/1.54/gcc_481
```
* Configure [CMake] (http://www.cmake.org/), making sure there are no *warning* or *error* messages:
```
~gridtools/build> cmake ..
~gridtools/build> ccmake .
```
* Inside the [CMake] (http://www.cmake.org/) configuration menu, adjust these values:
```
GPU_ENABLED_FUSION: /users/mbianco/fusion/include
USE_GPU:            ON
```
* To create the corresponding Makefiles, hit [c], [e] and [g] from within the menu-based interface.
* Then, just issue a plain ``make`` or add a specific target, e.g., ``make copy_stencil_cuda``.

A list of the available targets may be retrieved with the ``help`` target, e.g.:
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

 
### Building on GREINA with CUDA 7.0

* Setup the environment:
```
module load gcc/4.8.4
module load cmake/2.8.9
module load python/3.4.3
module load boost/1.56_gcc4.8.4
```

* Create a virtual environment:
```
~/gridtools/python> virtualenv --no-site-packages venv
(venv)~/gridtools/python> which python
~/venv/bin/python
```

* Install the Python dependency modules:
```
(venv)~/gridtools/python> pip install wheel
(venv)~/gridtools/python> cd venv
(venv)~/gridtools/python/venv> wget https://pypi.python.org/packages/source/P/PySide/PySide-1.2.2.tar.gz
(venv)~/gridtools/python/venv> tar -xvzf PySide-1.2.2.tar.gz
(venv)~/gridtools/python/venv> cd PySide-1.2.2
(venv)~/gridtools/python/venv/PySide-1.2.2> python setup.py bdist_wheel --qmake=$( which qmake-qt4 )
(venv)~/gridtools/python/venv/PySide-1.2.2> pip install ./dist/PySide-1.2.2-cp34-cp34m-linux_x86_64.whl
(venv)~/gridtools/python/venv/PySide-1.2.2> cd ..
(venv)~/gridtools/python/venv> python bin/pyside_postinstall.py -install
(venv)~/gridtools/python/venv> cd ..
(venv)~/gridtools/python/> python install -r requirements.txt
```

* Set up the environment variable, e.g.:
```
(venv)~/gridtools/python> export GRIDTOOLS_ROOT=${HOME}/gridtools
(venv)~/gridtools/python> export CUDATOOLKIT_HOME=/usr/local/cuda-7.0
```

* Set up the backend used by 'matplotlib':
```
(venv)~/gridtools/python> vi ${VIRTUAL_ENV}/lib/python3.4/site-packages/matplotlib/mpl-data/matplotlibrc
backend     : Qt4Agg
backend.qt4 : PySide
```

