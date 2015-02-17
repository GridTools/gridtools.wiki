## Building on SANTIS with CUDA 6.5
Follow these steps to build [gridtools] (https://github.com/eth-cscs/gridtools) using [CMake] (http://www.cmake.org/).

* Clone the repository and optionally change to another branch:
```
~> git clone git@github.com:eth-cscs/gridtools.git
~> cd gridtools
~gridtools> git checkout --track origin/python
```
* Create a ```build``` directory to contain the compiled code and configure [CMake] (http://www.cmake.org/):
```
~gridtools> mkdir build
~gridtools> cd build
~gridtools/build> cmake ..
```
* Enter the [CMake] (http://www.cmake.org/) configuration menu and adjust any values needed:
```
~gridtools/build> ccmake .
```
* To create the corresponding Makefiles, hit [c], [e] and [g] from within the menu-based interface.
* Then, just issue a plain ``make`` or add a specific target, e.g., ``make python``.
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

 