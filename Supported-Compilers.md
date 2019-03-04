## Officially supported (CI tested, as of 2019-03-04)

| Compiler | Target | Tested on |
| --- | --- | --- |
| NVCC 9.1 with GNU 5.3 | cuda | Piz Daint |
| NVCC 9.1 with Clang 3.8.1 | cuda | Piz Daint |
| GNU 7.1.0 | x86, mc | Piz Daint |
| Clang 7.0.1 | x86, mc | Piz Daint |
| NVCC 8.0 with GNU 5.4.0 | cuda | Piz Kesch |
| Intel 18.0.2 | x86, mc | Grand Tave |

## Manually tested

| Compiler | Target | Date and Tester | Comments
| --- | --- | --- | --- |
| NVCC 9.2 and 10.0 with GNU 7.3.0 | cuda | 2018-12-06 (havogt) | 
| GCC 8.2.1 | x86, mc | 2018-10-16 (lm) | structured grids working with [d3a5dda]
| Clang 7.0.1 | x86, mc | 2019-02-11 (havogt) | 

## Buggy compilers (no workarounds implemented)

| Compiler | Target | Date and Tester | Comments
| --- | --- | --- | --- |
| NVCC <= 9.1 with GNU 6.x | cuda | 2018-10-16 (Hannes) | similar to [this tuple bug](https://devtalk.nvidia.com/default/topic/1028112/cuda-setup-and-installation/nvcc-bug-related-to-gcc-6-lt-tuple-gt-header-/)
| PGI 18.5 | x86 | 2018-12-06 (havogt) | on daint, no effort to fix compilation
| Cray 8.7.3 | x86 | 2018-12-06 (havogt) | on daint, no effort to fix compilation
