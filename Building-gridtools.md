## Contents
1. [Building the backend on DAINT/SANTIS with CUDA 6.5](Building-gridtools#building-the-backend-on-DAINT/SANTIS-with-CUDA-6.5)
2. [Building the Python interface on DAINT with CUDA 6.5](Building-gridtools#building-the-python-interface-on-daint-with-cuda-65)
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
* Create a ```build``` directory to contain the compiled code:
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
export GTEST_ROOT=/project/csstaff/mbianco/googletest
export BOOST_ROOT=/apps/daint/5.2.UP02/boost/1.58.0/gnu_482
```
* Configure [CMake] (http://www.cmake.org/), making sure there are no *warning* or *error* messages:
```
~gridtools/build> cmake ..
~gridtools/build> ccmake . -DGPU_ENABLED_FUSION=/users/mbianco/fusion/include -DUSE_GPU=ON
```
* Inside the [CMake] (http://www.cmake.org/) configuration menu, review the values and create the corresponding Makefiles, by pressing [c], [e] and [g].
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


### Building the Python interface on DAINT with CUDA 6.5
* After cloning the repository as showed above, change to the ``python`` branch:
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
export BOOST_ROOT=/apps/daint/5.2.UP02/boost/1.58.0/gnu_482
```
* Create a virtual environment into which you will install all the dependencies:
```
~gridtools> cd python
~gridtools/python> virtualenv --python=$( which python ) venv
~gridtools/python> source venv/bin/activate
(venv)~/gridtools/python> which python
```
* Install PySide inside the virtual environment just created:
```
cd venv
pip install wheel
wget https://pypi.python.org/packages/source/P/PySide/PySide-1.2.2.tar.gz
tar -xvzf PySide-1.2.2.tar.gz
cd PySide-1.2.2
python setup.py bdist_wheel --qmake=$( which qmake ) --jobs=4
pip install ./dist/PySide-1.2.2-cp34-cp34m-linux_x86_64.whl
cd ..
python bin/pyside_postinstall.py -install
```
* Install the rest of the Python dependency modules:
```
(venv)~VIRTUAL_ENV> cd ..
(venv)~/gridtools/python> pip install -r requirements.txt
```
* Set up the backend used by 'matplotlib':
```
(venv)~/gridtools/python> vi ${VIRTUAL_ENV}/lib/python3.4/site-packages/matplotlib/mpl-data/matplotlibrc
backend     : Qt4Agg
backend.qt4 : PySide
```


### Building the Python interface on GREINA with CUDA 7.0

* Setup the environment, e.g.:
```
module load gcc/4.8.4
module load cmake/2.8.9
module load python/3.4.3
module load boost/1.56_gcc4.8.4
export GRIDTOOLS_ROOT=${HOME}/gridtools
export CUDATOOLKIT_HOME=/usr/local/cuda-7.0
```

* Create a virtual environment:
```
~/gridtools/python> virtualenv --no-site-packages venv
~/gridtools/python> source venv/bin/activate
(venv)~/gridtools/python> which python
~/venv/bin/python
```

* Install the Python module PySide
```
pip install wheel
cd venv
wget https://pypi.python.org/packages/source/P/PySide/PySide-1.2.2.tar.gz
tar -xvzf PySide-1.2.2.tar.gz
cd PySide-1.2.2
python setup.py bdist_wheel --qmake=$( which qmake-qt4 ) --jobs=4
pip install ./dist/PySide-1.2.2-cp34-cp34m-linux_x86_64.whl
cd ..
python bin/pyside_postinstall.py -install
```
* Install the rest of the Python dependency modules:
```
(venv)~/gridtools/python/venv> cd .. 
(venv)~/gridtools/python> pip install -r requirements.txt
```
* Set up the backend used by 'matplotlib':
```
(venv)~/gridtools/python> vi ${VIRTUAL_ENV}/lib/python3.4/site-packages/matplotlib/mpl-data/matplotlibrc
backend     : Qt4Agg
backend.qt4 : PySide
```



### Building the Python interface on OSX 10.10 Yosemite
* Install [HomeBrew](http://brew.sh)

``
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
``

* Install Python 3

``
$ brew install python3
``

* Clone the [gridtools repository](https://github.com/eth-cscs/gridtools) and switch to the `python` branch:

```
$ git clone https://github.com/eth-cscs/gridtools.git
$ cd gridtools
gridtools $ git checkout --track origin/python
```

* Create a virtual environment and install all the dependencies:

```
gridtools $ cd python
python $ virtualenv --no-site-packages --python=$( which python3 ) venv
python $ source venv/bin/activate
(venv)python $ python --version
Python 3.4.3
```
