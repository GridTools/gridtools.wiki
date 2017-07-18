# Performance testing
Before one can merge a pull request the performance has to be validated. **Please don't assume that your changes did not affect the performance (neither negative nor positive).** 

In the gridtools build environment the perf. testing is done with a set of scripts that are executed on kesch. greina is potentially available but the scripts and reference numbers are not up-to-date and it is satisfactory to execute the tests on kesch.

## How to test
* **Step 1:** Go to jenkins and run the following jenkins plans:
    - GridTools_strgrid_PR (http://jenkins-mch.cscs.ch/view/GridTools/job/GridTools_strgrid_PR/)
    - GridTools_icgrid_PR (http://jenkins-mch.cscs.ch/view/GridTools/job/GridTools_icgrid_PR/)

    In order to run the tests just select the "Build with parameters" option from the menu on the left hand side and enter either the name of your branch or the commit hash.

* **Step 2:** Wait until both of the plans are green. If the compilation or the tests fail don't continue and fix your code first. Otherwise you'll might waste your time because you have to check it again later on. 

* **Step 3:** SSH to kesch and checkout a clean gridtools build or use a gridtools repo that is up-to-date and has NO modifications in the `jenkins` subdirectory. Go to the `jenkins` subdirectory.

* **Step 4:** In kesch you have to call `module unload Python` first. This is because the perf. test script is loading a different python module that conflicts with the default one.

* **Step 5:** Call `source machine_env.sh` and `source env_perftest_kesch.sh`. It might tells you that the machine_env is not found. But no problem since we executed it just before.

* **Step 6:** Yeah! Setup is done. So lets fire up the perftest script that offers following config parameters
    ```
    run_all_perf_test.py [-h] [--jplan JPLAN] [--gtype GTYPE] [--std STD]
    * jplan is the jenkins type (either GridTools_strgrid_PR or GridTools_icgrid_PR)
    * gtype is the gridtype (either strgrid or icgrid)
    * std is the c++ standard (either cxx03 or cxx11)
    ```
We want to test the performance of both, so we call:
    ```
[user@kesch jenkins]$ python run_all_perf_test.py --jplan GridTools_strgrid_PR --gtype strgrid
    ```
    and after this is done
    ```
[user@kesch jenkins]$ python run_all_perf_test.py --jplan GridTools_icgrid_PR --gtype icgrid --std cxx11
    ```
* **Step 7:** In Jenkins you have now a few more files and folders. What has to be there is:
    * strgrid_cpu_double_cxx11/    
    * strgrid_cpu_float_cxx11/     
    * strgrid_gpu_double_cxx11/    
    * strgrid_gpu_float_cxx11/     
    * strgrid_gpu_float_cxx03/
    * strgrid_cpu_double_cxx03/
    * strgrid_cpu_float_cxx03/
    * strgrid_gpu_double_cxx03/
    * icgrid_gpu_float_cxx11/
    * icgrid_gpu_double_cxx11/
    * icgrid_cpu_float_cxx11/
    * icgrid_cpu_double_cxx11/

    These folders contain the results of the tests. See below how to access them conveniently.

## How to check the results
* **Step 1:** Mount the kesch directory on tmp or any other folder on your local machine. This can be done with following shell script (replace the <USER> placeholder with your username):

    ```
    #!/bin/bash
    mkdir /tmp/kesch_fs
    ssh -f <USER>@ela.cscs.ch -L 2223:kesch:22 -N
    sshfs -p 2223 <USER>@localhost:/users/<USER>/ /tmp/kesch_fs/
    ```

* **Step 2:** Go to your gridtools/jenkins directory under `/tmp/kesch_fs/.../gridtools/jenkins`.
* **Step 3:** Go to each of the previously listed subdirectories and go to the `perf_vs_reference` folder.
* **Step 4:** Check each of the svg plots and make sure that the `gridtools` bar is lower or equal than the `reference` bar. If this is not true for one or more of the plots this means that your branch destroyed the performance.

## Troubleshooting
If you get strange numbers perform following checks:
* Make sure CUDA_AUTO_BOOST and the GCLOCK environment vars are set. (CUDA_AUTO_BOOST=0 and GCLOCK=875). Should normally be set by the `env_perftest_kesch.sh` script. So did you execute the script with `./` or `sh ` instead of `source `?
* Make sure your jenkins folder is clean and up-to-date. **Clean the folder if you run the tests again.**
* If you have one test that gives strange numbers have a look at the detailed plot. Normally the test run is executed 10 times and the median of the top-3 runs is taken as result. If you want to see if you have a lot of outliers, consistent bad performance, etc. you can check the detailed plot directly inside the subfolder (e.g., strgrid_gpu_double_cxx11). The naming scheme is:
    * `<executable>_<params>_<threads>.svg` for CPU tests. (e.g., `simple_hori_diff_block_128_128_80_24.svg` is a test case for simple horizontal diffusion with 128 128 80 as parameters and 24 threads.)
    * `<executable>_<params>.svg` for GPU tests. (e.g., `interface1_cuda_128_128_80.svg` is a test case for horizontal diffusion with 128 128 80 as parameters.)

    Each dot there represents the runtime for one test run. So unsurprisingly 10 dots should be printed there.
* Use nvprof and compare against master branch as last option.