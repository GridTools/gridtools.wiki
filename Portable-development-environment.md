# Using Vagrant as a development environment

### Requirements
* Download and install Vagrant for your OS (available [here](https://www.vagrantup.com/downloads.html)).
* Download and install VirtualBox version 5 or later (available [here](https://www.virtualbox.org/wiki/Downloads)).

### Requirements for Mac OS X *only*
* X11 is no longer included with OS X, so be sure to have [XQuartz](https://www.xquartz.org/) installed. When the installation is finished, the setup should notify you to log out and back in again in order to make XQuartz the default X server.

### Installation steps
* The Vagrant `vbguest` plugin is necessary to enable folder synchronization using VirtualBox shared folders:
```
~> vagrant plugin install vagrant-vbguest
```

* Clone the `python` branch of the GridTools repository if you haven't done so yet, e.g.:
```
~> git clone https://github.com/eth-cscs/gridtools.git
~> cd gridtools
~/gridtools> git checkout --track origin/python
```
* Make sure the files `Vagrant_bootstrap.sh` and `Vagrantfile` exist in the GridTools top directory.
```
~/gridtools> ls Vagrant*
Vagrant_bootstrap.sh  Vagrantfile
```
* Bootstrap the Debian-based Vagrant VM using the command bellow. Since this step will take some time to complete (usually about 30 minutes), make sure you don't do this while running on battery.
```
~/gridtools> vagrant up
```
* To connect to the newly-created Vagrant VM, use:
```
~/gridtools> vagrant ssh
```
* Once logged into Vagrant, issue these commands to launch the IPython notebook, e.g.:
```
$> source venv/bin/activate
(venv)> cd gridtools/python/samples
(venv)> jupyter notebook --no-browser --ip=192.168.33.10 PASC16.ipynb
```
* A browser window displaying the PASC16 notebook should appear, execute the cells using Shift+Enter.
* The GridTools project root directory is automatically synchronized with the `/home/vagrant/gridtools` folder,
  so you can edit the code on your machine and test the changes inside the virtual environment.
* To shutdown Vagrant, logout of the `ssh` session and issue `vagrant halt`.
* You may check the status of the Vagrant VM at any time by executing `vagrant status`.


### WARNING 
###### The Vagrant directory `/vagrant` is rsync-ed on every `vagrant up` so you may potentially loose data in case you simultaneously modify its contents from inside the VM and the host.

## Tutorial

You can get started programming with GridTools4Py by reading the tutorial pages in this wiki:

[GridTools4Py Tutorial 1: Basics](https://github.com/eth-cscs/gridtools/wiki/GridTools4Py-Tutorial-1:-Basics)

[GridTools4Py Tutorial 2: Advanced Concepts](https://github.com/eth-cscs/gridtools/wiki/GridTools4Py-Tutorial-2:-Advanced-Concepts)

[GridTools4Py Tutorial 3: Known Limitations](https://github.com/eth-cscs/gridtools/wiki/GridTools4Py-Tutorial-3:-Known-Limitations)