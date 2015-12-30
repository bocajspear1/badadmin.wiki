# Development Setup

This guide is for getting started with development of BadAdmin, both of modules and the framework itself.

## Prerequisites

* The development machine should be virtualization capable
* Python

## Development Tools

1. Install **VirtualBox**
2. Install **Vagrant**. Instuctions can be found here: https://docs.vagrantup.com/v2/installation/
2. Install **pylint** for both Python 2 and 3 (Some tweaking may be needed due to pylint being set as a command) . Instructions can be found here: http://docs.pylint.org/installation.html

## Getting the Source
1. Git the repo:
```
git https://github.com/bocajspear1/badadmin.git
```
## Getting Setup
1. Change directory to the `vagrant` folder

```
cd badadmin/vagrant
```

2. The `vagrant/` directorycontains different Vagrant projects for different Linux distros, such as Ubuntu. To use one of these for development, change directory to each of the directories you want to create Vagrant images for.
3. Run `vagrant up` in the directory.
4. Once Vagrant has completed, run `vagrant ssh` to access the virtual machine.
5. In the virtual machine, BadAdmin files will accessible in the `/badadmin` directory.
6. In the virtual machine, nosetests should already be installed. If not, install **nosetests** for all available Python versions. Instructions can be found here: https://nose.readthedocs.org/en/latest/
7. The virtual machines should have commands for running nosetests, called `nosetests2`, `nosetest3` and `nosetests_both`, availability based on Python version support.