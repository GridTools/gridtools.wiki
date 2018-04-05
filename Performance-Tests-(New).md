# Performance Testing (New, WIP)

This page is about the new work-in-progress performance test scripts.

## Automatic Performance Tests (On Jenkins)

**If you only want to test the script, you can also directly go to the section _Running_, as some executables should be in place alreay.**

* **Step 1: Run the tests.**
You have 2 options:

    a) Go to your github PR and comment with `do perftest`. The jenkins build will be triggered automatically.

    b) Go to jenkins and run the following jenkins plans manually (here you can also choose to only run tests on a single machine/configuration):
    - [GridTools_perftest_PR_dev](http://jenkins-mch.cscs.ch/view/GridTools/job/GridTools_perftest_PR_dev/)

    In order to run the tests just "Build with parameters" from the menu on the left hand side and enter either the name of your branch or the commit hash.

* **Step 3: Wait until all tests finished.**
If you run all tests, this takes about 25 minutes. The slowest tests are normally the ones on Daint due to the full queues, if you run only on Kesch it should be much faster (~5 minutes).

* **Step 4: Check the results.**
On Jenkins, you should see plots for all stencils and all configurations, compared to a reference (on Kesch with CUDA you also see comparisons to STELLA). Plotted are the median run times (out of 10 runs by default), as well as box plots. The box of the box plots show the quartiles and the whiskers the 1.5 interquartile range from the quartiles. Measurements outside of this range are classified as outliers and plotted as circles. See [Wikipedia](https://en.wikipedia.org/wiki/Box_plot) for more details on box plots.
**Currently no automatic performance validation is performed, i.e. you have to check the run times yourself.**

## Manual Compilation, Running and Plotting

### Loading a Compatible Python Environment

You must have Python (version ≥ 3.6!) available, including NumPy. For plotting you additionally need Matplotlib. There is a virtual environment (venv) available on `/project/c14/jenkins/python-venvs/<CLUSTERNAME>`. To activate, execute in your console:
```Bash
source /project/c14/jenkins/python-venvs/<CLUSTERNAME>/bin/activate
```
To later deactivate the virtual environment again, just type `deactivate`.

### Compilation

* You can either use your manually set up build directory or use the provided build script. 
**If you do not use the build script, be sure to set `ENABLE_PYUTILS=on` while configuring in CMake and build all required examples that are used in the performance tests.**

* If you want to use the build script: run (in your source directory)`./pyutils/build.py -h` for help. This should output something like this:
```
usage: build.py [-h] [--verbose] --build-type {release,debug} --backend
                {cuda,host,mic} --precision {float,double} --grid
                {structured,icosahedral} [--cmake CMAKE_VAR=VALUE]
                [--config CONFIG] [--source-dir SOURCE_DIR] --build-dir
                BUILD_DIR [--targets TARGETS [TARGETS ...] |
                --perftest-targets | --run-tests]

optional arguments:
  -h, --help            show this help message and exit
  --verbose, -v         increase verbosity (use -vvv for debug mesages)

configuration:
  --build-type {release,debug}, -t {release,debug}
  --backend {cuda,host,mic}, -b {cuda,host,mic}
  --precision {float,double}, -p {float,double}
  --grid {structured,icosahedral}, -g {structured,icosahedral}
  --cmake CMAKE_VAR=VALUE
  --config CONFIG, -c CONFIG
  --source-dir SOURCE_DIR
  --build-dir BUILD_DIR

compilation and testing:
  --targets TARGETS [TARGETS ...]
  --perftest-targets
  --run-tests
```
Now run for example `./pyutils/build.sh -t release -b host -p double -g structured --build-dir my-build --perftest-targets`. This builds the required targets for performance tests only in the _my-build_ sbudirectory. To increase verbosity, use `-v`, vor maximum verbosity `-vvv`. If no errors appear, your build should be found in the specified location after the script has finished.

### Running the tests

* **Step1: Go to your _build_ directory.**

* **Step 4:** Run `./pyutils/perfdriver.py run -h`, and read the help message:
```
usage: perfdriver.py run [-h] [--runtime {stella,gridtools}] --domain ISIZE
                         JSIZE KSIZE [--runs RUNS]
                         [--max-parallel-jobs MAX_PARALLEL_JOBS] --output
                         OUTPUT [--config CONFIG]

optional arguments:
  -h, --help            show this help message and exit
  --runtime {stella,gridtools}, -r {stella,gridtools}
                        runtime system to use
  --domain ISIZE JSIZE KSIZE, -d ISIZE JSIZE KSIZE
                        domain size (excluding halo)
  --runs RUNS           number of runs to do for each stencil
  --max-parallel-jobs MAX_PARALLEL_JOBS
                        max number of jobs that are submitted to SLURM in
                        parallel
  --output OUTPUT, -o OUTPUT
                        output file path, extension .json is added if not
                        given
  --config CONFIG, -c CONFIG
                        config name, default is machine config
```

* **Step 5:** Run _perfdriver.py_ with the desired arguments, e.g.:
```
./pyutils/perfdriver.py run -r gridtools -b cuda -g strgrid -p double -d 128 128 80 -o perf.json
```

* **Step 6:** Check the result file, `cat perf.json`, should look similar to (some measurements omitted):
```json
{
    "config": {
        "clustername": "kesch",
        "configname": "kesch",
        "hostname": "keschln-0003"
    },
    "datetime": "2018-04-04T13:21:59.036986+0000",
    "domain": [
        128,
        128,
        80
    ],
    "runtime": {
        "backend": "cuda",
        "compiler": "/global/opt/nvidia/cudatoolkit/8.0.61/bin/nvcc",
        "datetime": "2018-04-04T13:09:13.000000+0000",
        "grid": "structured",
        "name": "gridtools",
        "precision": "double",
        "version": "ce49bddd87c1591f260480e9154d5094b38b4e25"
    },
    "times": [
        {
            "measurements": [
                0.0014529,
                ⋮
                0.0014577
            ],
            "stencil": "copy"
        },
        {
            "measurements": [
                0.00376605,
                ⋮
                0.00379478
            ],
            "stencil": "horizontal diffusion"
        },
        {
            "measurements": [
                0.00260112,
                ⋮
                0.00261142
            ],
            "stencil": "horizontal diffusion fused"
        },
        {
            "measurements": [
                0.00290182,
                ⋮
                0.00289146
            ],
            "stencil": "simple horizontal diffusion"
        },
        {
            "measurements": [
                0.0100579,
                ⋮
                0.01019
            ],
            "stencil": "vertical advection"
        },
        {
            "measurements": [
                0.0192493,
                ⋮
                0.0192466
            ],
            "stencil": "advection pd bott"
        }
    ],
    "version": 0.4
}
```

### Plotting

* Run `./pyutils/perfdriver.py plot -h` for some help.

#### Compare Results

* **Step 1:** run some commands to get some result files, for example if we want to compare GridTools to STELLA:
```
./pyutils/perfdriver.py run -r gridtools -b cuda -g strgrid -p double -d 128 128 80 -o gridtools.json
./pyutils/perfdriver.py run -r stella -b cuda -g strgrid -p double -d 128 128 80 -o stella.json
```

* **Step 2:** plot a comparison, run (note that you can add as many input files as you want):
```
./pyutils/perfdriver.py plot compare -i gridtools.json stella.json -o gridtools_vs_stella.svg
```

## Tips & Tricks

* **Verbose output:** use the `-v` flag to increase verbosity. I.e., use`./perfdriver.py -v [...]` to activate some info messages, `./perfdriver.py -vv [...]` to get quite verbose debugging output. The verbose output includes config information, generated SLURM sbatch files, job polling output returned from sacct, full job output etc.

* **Inspect results in Python interpreter:** you can just start a python interpreter (just type `python` in your console) and inspect a result file interactively. For example creating a pandas dataframe:
```python
>>> from perftest import result
>>> r_gt = result.load('gridtools.json')
>>> r_st = result.load('stella.json')
>>> import pandas
>>> import numpy as np
>>> r_gt.stencils
['copy', 'horizontal diffusion', 'horizontal diffusion fused', 'simple horizontal diffusion', 'vertical advection', 'advection pd bott']
>>> df = pandas.DataFrame.from_records([r_gt.mapped_times(np.median), r_st.mapped_times(np.median)],
...                                    index=['gridtools', 'stella'],
...                                    columns=r_gt.stencils)
>>> df[['horizontal diffusion', 'simple horizontal diffusion']]
           horizontal diffusion  simple horizontal diffusion
gridtools              0.004012                     0.003398
stella                 0.004055                     0.004731
>>> df.idxmin()
copy                           gridtools
horizontal diffusion           gridtools
simple horizontal diffusion    gridtools
vertical advection                stella
advection pd bott                 stella
dtype: object
```
* **Run whatever you want:** you can also run your own executable or any commands using the perftest scripts. E.g. in the Python interpreter:
```python
>>> from perftest import runtools
>>> runtools.run(['echo Hello this world!', 'echo Hello the other world'])
['Hello this world!\n', 'Hello the other world\n']
>>> o = runtools.run(['/your/path/to/gridtools/examples/interface1_cuda 128 128 80 100', "echo No problem!"])
>>> print(o[0])
[==========] Running 1 test from 1 test case.
[----------] Global test environment set-up.
[----------] 1 test from HorizontalDiffusion
[ RUN      ] HorizontalDiffusion.Test
NoName	[s]	0.0369864
[       OK ] HorizontalDiffusion.Test (763 ms)
[----------] 1 test from HorizontalDiffusion (763 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test case ran. (763 ms total)
[  PASSED  ] 1 test.

>>> print(o[1])
No problem!
```

