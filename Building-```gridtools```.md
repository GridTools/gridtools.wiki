Follow these steps to build [gridtools] (https://github.com/eth-cscs/gridtools) using [CMake] (http://www.cmake.org/).

1. Clone the repository and optionally change to another branch:
 
```
~> git clone git@github.com:eth-cscs/gridtools.git
~> cd gridtools
~gridtools> git checkout python
```

2. Create a ```build``` directory to contain the compiled code and configure [CMake] (http://www.cmake.org/):

```
~gridtools> mkdir build
~gridtools> cd build
~gridtools/build> ccmake ..
```