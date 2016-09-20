### Using Vagrant as a development environment

* Download and install Vagrant for your OS (available [here](https://www.vagrantup.com/downloads.html)).
* Download and install VirtualBox version 5 or later (available [here](https://www.virtualbox.org/wiki/Downloads)).
* Install the Vagrant `vbguest` plugin by calling `vagrant plugin install vagrant-vbguest`. This is necessary to enable folder synchronization using VirtualBox shared folders.
* Clone the `python` branch of the GridTools repository if you haven't done so yet, e.g.:
```
~> git clone https://[your_username]@github.com/eth-cscs/gridtools.git
~> cd gridtools
~/gridtools> git checkout --track origin/python
```

* Go to the GridTools top directory and make sure the files `Vagrant_bootstrap.sh` and `Vagrantfile` exist.
* From the command line call `vagrant up` in order to bootstrap the Debian-based Vagrant VM. This step will take some time to complete, so make sure you don't do this while running on battery.
* To connect to the newly-created Vagrant VM, use `vagrant ssh`.
* Once logged into Vagrant, issue these commands to launch the demo IPython notebook, e.g.:
```
$> source venv/bin/activate
(venv)> cd /vagrant/python
(venv)> ipython notebook DEMO.ipynb
```
* A browser window displaying the DEMO notebook should appear, execute the cells using Shift+Enter.
* To shutdown Vagrant, logout of the `ssh` session and issue `vagrant halt`.
* You may check the status of the Vagrant VM at any time by executing `vagrant status`.


### WARNING 
###### The Vagrant directory `/vagrant` is rsync-ed on every `vagrant up` so you may potentially loose data in case you simultaneously modify its contents from inside the VM and the host.