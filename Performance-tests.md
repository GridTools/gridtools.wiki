# Performance testing

In the gridtools build environment the performance testing is done with a set of scripts that are executed on kesch.

## How to test
* **Step 1: Reserve the performance test.** As we are relying on different jenkins plans for building and executing you cannot do performance tests in parallel. Therefore you should announce that you reserve the performance test in the slack channel.

* **Step 2: Build the exectuables.** 
You have 2 options:

    a) Go to your github PR and comment with `perf strgrid` and `perf icgrid`. The jenkins build will be triggered automatically.

    b) Go to jenkins and run the following jenkins plans manually:
    - GridTools_strgrid_PR (http://jenkins-mch.cscs.ch/view/GridTools/job/GridTools_strgrid_PR/)
    - GridTools_icgrid_PR (http://jenkins-mch.cscs.ch/view/GridTools/job/GridTools_icgrid_PR/)

    In order to run the tests just "Build with parameters" from the menu on the left hand side and enter either the name of your branch or the commit hash.

* **Step 3: Wait until both of the plans are green.** If the compilation or the tests fail don't continue and fix your code first. Otherwise you'll might waste your time because you have to check it again later on.

* **Step 4: Launch the performance test.** Got to github and comment with `launch perftest`. This will trigger the benchmark execution. Wait until finished.

* **Step 5: Manually inspect the generated plots.** If you are lucky, your browser will display the plots on jenkins. If not, you need to access the files locally. For more information see [how to check the results](#how-to-check-the-results).

## How to test manually
* **See Step 1 to Step 3 above**

* **Step 4:** SSH to kesch and checkout a clean gridtools build or use a gridtools repo that is up-to-date and has NO modifications in the `jenkins` subdirectory. Go to the `jenkins` subdirectory.

* **Step 5:** In kesch you have to call `module unload Python` first. This is because the perf. test script is loading a different python module that conflicts with the default one.

* **Step 6:** Call `source machine_env.sh` and `source env_perftest_kesch.sh`. It might tells you that the machine_env is not found. But no problem since we executed it just before.

* **Step 7:** Yeah! Setup is done. So lets fire up the perftest script that offers following config parameters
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
[user@kesch jenkins]$ python run_all_perf_test.py --jplan GridTools_icgrid_PR --gtype icgrid
    ```
* **Step 8:** In Jenkins you have now a few more files and folders. What has to be there is:
    * strgrid_cpu_double_cxx11/    
    * strgrid_cpu_float_cxx11/     
    * strgrid_gpu_double_cxx11/    
    * strgrid_gpu_float_cxx11/     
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
* **Location of the jenkins launched reference.** If you run the tests via via jenkins you will find the generated plots in `/scratch/jenkins/workspace/GridTools_perftest_PR/gtype/`. There you have to go down the directory tree until you end up in the `gridtools/jenkins` directory where you will find the plots. (Check directories for all combinations of icgrid/strgrid, float/double.)

## Modifying Reference Files
The script run_all_perf_test.py will generate a new reference file `stencils_strgrid.json` and `stencils_icgrid.json`.
* Before commit, open it with an editor and add your reasons to modify the reference file to the json node "comments" (replacing previous comment, since it will be kept in history). For example:
```
"comments": [
        "GPU backend introduced the new caches using shared memory. Some stencils improved performace"
    ],
```
* commit and push the reference.

## Troubleshooting
If you get strange numbers perform following checks:
* Make sure CUDA_AUTO_BOOST and the GCLOCK environment vars are set. (CUDA_AUTO_BOOST=0 and GCLOCK=875). Should normally be set by the `env_perftest_kesch.sh` script. So did you execute the script with `./` or `sh ` instead of `source `?
* Make sure your jenkins folder is clean and up-to-date. **Clean the folder if you run the tests again.**
* If you have one test that gives strange numbers have a look at the detailed plot. Normally the test run is executed 10 times and the median of the top-3 runs is taken as result. If you want to see if you have a lot of outliers, consistent bad performance, etc. you can check the detailed plot directly inside the subfolder (e.g., strgrid_gpu_double_cxx11). The naming scheme is:
    * `<executable>_<params>_<threads>.svg` for CPU tests. (e.g., `simple_hori_diff_block_128_128_80_24.svg` is a test case for simple horizontal diffusion with 128 128 80 as parameters and 24 threads.)
    * `<executable>_<params>.svg` for GPU tests. (e.g., `interface1_cuda_128_128_80.svg` is a test case for horizontal diffusion with 128 128 80 as parameters.)

    Each dot there represents the runtime for one test run. So unsurprisingly 10 dots should be printed there.
* Use nvprof and compare against master branch as last option.