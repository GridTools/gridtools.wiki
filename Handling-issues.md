The [Issues page] (https://github.com/eth-cscs/gridtools/issues) is the main reference for tasks and activities related with the development of [gridtools] (https://github.com/eth-cscs/gridtools).
In this section, we outline a reference protocol that aims at minimizing conflicts when multiple developers make modifications on the same source-code base.

### Select an issue
Go to the [Issues page] (https://github.com/eth-cscs/gridtools/issues) and select an ``open`` issue to start working on. If you are working on the [Python branch] (https://github.com/eth-cscs/gridtools/tree/python), make sure to pick an issue marked with the ``python`` label.
Also, double check that nobody else is already working on that issue, i.e., check that the ``Assignee`` is ``nobody`` or empty.
To take ownership of the issue you picked, click on it and assign it to yourself by clicking on the link on the right-hand side of the page.

### Prepare your repository
To get a local copy of the repository, do:

```
~> git clone git@github.com:eth-cscs/gridtools.git
```

On your local copy, *always* synchronize with the remote reference branch *before* starting to work on a new issue. If you picked a [Python-related] (https://github.com/eth-cscs/gridtools/labels/python) issue, make sure to synchronize your local repository with the [python branch] (https://github.com/eth-cscs/gridtools/tree/python), e.g.:

```
~> cd gridtools
~gridtools> git checkout --track origin/python
~gridtools> git pull origin python
```

### Setup your Python environment
Make sure your are using Python 3.3 or newer, e.g.:

```
~gridtools> python --version
Python 3.3.2
```

Change into the ``python`` directory, create a virtual environment into which the required libraries will be installed and activate it, i.e.:

```
~gridtools> cd python
~gridtools/python> virtualenv --no-site-packages venv
~gridtools/python> source venv/bin/activate
(venv)~gridtools/python> 
```

Make sure the ``pip`` version you are using is _at most_ 1.2.1, because newer versions suffer from an [SSL bug](http://bugs.python.org/issue21013):

```
(venv)~gridtools/python> which pip
~/gridtools/python/venv/bin/pip
(venv)~gridtools/python> pip --version
1.2.1
```

If that is not the case, downgrade it using ``easy_install``, i.e.:

```
(venv)~gridtools/python> easy_install pip==1.2.1
(venv)~gridtools/python> pip --version
1.2.1
```

Now you should be able to install all needed dependencies inside the ``virtualenv``:

```
(venv)~gridtools/python> pip install -r requirements.txt
```

After setting the GRIDTOOLS_ROOT and BOOST_ROOT accordingly, you may test the environment installation by running the builtin test cases, e.g.:

```
(venv)~gridtools/python> export GRIDTOOLS_ROOT=${HOME}/gridtools
(venv)~gridtools/python> export BOOST_ROOT=/usr/lib/boost-1.54
(venv)~gridtools/python> ./python_run_tests.sh
```

### Start development
Double check that your base branch is in-sync with the remote repository, e.g.:

```
~gridtools> git pull origin python
```

Changes and modifications related to the picked issue take place in a branch named after the issue itself.
For example, if you chose issue #13, create a local branch named ``#13``:

```
~gridtools> git checkout -b '#13'
```

This will minimize the possibility of clashing and conflicts with other developers and their code.

During the development phase you are encouraged to commit your changes regularly and also to create other sub-branches if you decide so. , e.g., for testing some feature. You may find a very good introduction to commiting, branching and Git in general on [this video] (https://www.youtube.com/watch?v=1ffBJ4sVUb4).

### Deliver
Once the needed changes have been introduced and the corresponding test cases pass, it is time to deliver your modifications to the main repository. To do this, just issue a [pull request] (https://github.com/eth-cscs/gridtools/pulls) against the reference branch of the issue you have been working on, e.g., [python] (https://github.com/eth-cscs/gridtools/tree/python) if you picked a [Python-related] (https://github.com/eth-cscs/gridtools/labels/python) issue.

The [pull request] (https://github.com/eth-cscs/gridtools/pulls) will start a code review process, making it easier to incorporate your changes to the main repository.
