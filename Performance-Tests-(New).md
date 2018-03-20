# Performance Testing (New, WIP)

This page is about the new work-in-progress performance test scripts.

## Prerequisites (Building)

**If you only want to test the script, you can also directly go to the section _Running_, as some executables should be in place alreay.**

* **Step 1: Reserve the performance test.**
_This requirement is (hopefully) a temporary one until the new jenkins plans are set up._
As we are relying on different jenkins plans for building and executing you cannot do performance tests in parallel. Therefore you should announce that you reserve the performance test in the slack channel. 

* **Step 2: Build the exectuables.**
_This requirement is (hopefully) a temporary one until the new jenkins plans are set up._
You have 2 options:

    a) Go to your github PR and comment with `perf strgrid` and `perf icgrid`. The jenkins build will be triggered automatically.

    b) Go to jenkins and run the following jenkins plans manually:
    - GridTools_strgrid_PR (http://jenkins-mch.cscs.ch/view/GridTools/job/GridTools_strgrid_PR/)
    - GridTools_icgrid_PR (http://jenkins-mch.cscs.ch/view/GridTools/job/GridTools_icgrid_PR/)

    In order to run the tests just "Build with parameters" from the menu on the left hand side and enter either the name of your branch or the commit hash.

* **Step 3: Wait until both of the plans are green.** If the compilation or the tests fail don't continue and fix your code first. Otherwise you'll might waste your time because you have to check it again later on.

## Running

* **Step 1:** ssh to _kesch_.

* **Step 2:** Load the a Python module with a **Python version ≥ 3.6**.
`module load module load python/3.6.2-gmvolf-17.02`

* **Step 3:** Go to the _jenkins_ directory inside any GridTools repository.
* **Step 4:** Run `./perfdriver.py run -h`, and read the help message:
```bash
usage: perfdriver.py run [-h] --runtime {stella,gridtools} --backend
                         {cuda,host} --grid {strgrid,icgrid} --precision
                         {float,double} --domain ISIZE JSIZE KSIZE
                         [--runs RUNS] --output OUTPUT [--config CONFIG]

optional arguments:
  -h, --help            show this help message and exit
  --runtime {stella,gridtools}, -r {stella,gridtools}
                        runtime system to use
  --backend {cuda,host}, -b {cuda,host}
                        backend to use
  --grid {strgrid,icgrid}, -g {strgrid,icgrid}
                        grid type, structured or icosahedral
  --precision {float,double}, -p {float,double}
                        floating point type to use
  --domain ISIZE JSIZE KSIZE, -d ISIZE JSIZE KSIZE
                        domain size (excluding halo)
  --runs RUNS           number of runs to do for each stencil
  --output OUTPUT, -o OUTPUT
                        output file path, extension .json is added if not
                        given
  --config CONFIG, -c CONFIG
                        config name, default is machine config
```
* **Step 5:** Run _perfdriver.py_ with the desired arguments, e.g.:
```bash
./perfdriver.py run -r gridtools -b cuda -g strgrid -p double -d 128 128 80 -o perf.json
```

* **Step 6:** Check the result file, `cat perf.json`, should look similar to:
```json
{
    "config": {
        "configname": "kesch",
        "hostname": "keschln-0003",
        "systemname": "kesch"
    },
    "datetime": "2018-03-02T14:21:52.599953+0000",
    "domain": [
        128,
        128,
        80
    ],
    "runtime": {
        "backend": "cuda",
        "datetime": "2018-02-27T09:04:37.000000+0000",
        "grid": "strgrid",
        "name": "gridtools",
        "precision": "double",
        "version": "25803dd189a358b55e7206b6c3a141cd968664ed"
    },
    "times": [
        {
            "mean": 0.00174925,
            "stdev": 0.0006256184478133972,
            "stencil": "copy"
        },
        {
            "mean": 0.004149868,
            "stdev": 0.0004935745204075627,
            "stencil": "horizontal diffusion"
        },
        {
            "mean": 0.003084025,
            "stdev": 6.674070276492114e-05,
            "stencil": "simple horizontal diffusion"
        },
        {
            "mean": 0.01098226,
            "stdev": 0.0004599196794610506,
            "stencil": "vertical advection"
        },
        {
            "mean": 0.02054349,
            "stdev": 0.0007737475219131028,
            "stencil": "advection pd bott"
        }
    ],
    "version": 0.1
}
```

## Plotting

* Run `./perfdriver.py plot -h` for some help.

### Compare Results

* **Step 1:** run some commands to get some result files, for example if we want to compare GridTools to STELLA:
```bash
./perfdriver.py run -r gridtools -b cuda -g strgrid -p double -d 128 128 80 -o gridtools.json
./perfdriver.py run -r stella -b cuda -g strgrid -p double -d 128 128 80 -o stella.json
```

* **Step 2:** plot a comparison, run (note that you can add as many input files as you want):
```bash
./perfdriver.py plot compare -i gridtools.json stella.json -o gridtools_vs_stella.svg
```

## Tips & Tricks

* **Verbose output:** use the `-v` flag to increase verbosity. I.e., use`./perfdriver.py -v [...]` to activate some info messages, `./perfdriver.py -vv [...]` to get quite verbose debugging output. The verbose output includes config information, generated SLURM sbatch files, job polling output returned from sacct, full job output etc.

* **Inspect results in Python interpreter:** you can just start a python interpreter (just type `python` in your console) and inspect a result file interactively. For example creating a pandas dataframe:
```python
>>> from perftest import result
>>> r_gt = result.load('gridtools.json')
>>> r_st = result.load('stella.json')
>>> import pandas
>>> df = pandas.DataFrame.from_records([r_gt.meantimes, r_st.meantimes],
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

