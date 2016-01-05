# Getting Started

This guide is for getting BadAdmin setup and running on a system. This is NOT a guide to getting started with development.

## Supported Systems

Currently, BadAdmin has been tested to work with the following operating systems. 

* Linux
  * Ubuntu 
  * Centos 6

This list will hopefully expand as time goes on. 

## Prerequisites

The system should have **Python >=2.6 or Python 3**. This should already be installed on most Linux distributions.


## Installation

### Getting the files

#### Downloading

To get BadAdmin on a system you can releases from the Releases tab in the repo.

#### Git

If you want the latest code, you can also clone the repo:

For example:

```
git clone https://github.com/bocajspear1/badadmin.git
```

### Running the interface

Once the files are downloaded and unzipped or cloned, change to the new directory. For a clone, this would be the `badadmin` directory.

To start the interface, run as root the `badadmin.py` file with the Python version of your choice. For example:
```
sudo python badadmin.py
```

### Using the Interface

NOTE: The interface has help functionality available with the `help` command.

For a quick run, you can either add indivdual modules using the `module add` command, or add random modules using the `module random` command.

Once you are satisfied with the module selection, use the `run` command to execute the modules.

For full effect, restart the system after the modules have finished running. (Use `exit` or `quit` to exit BadAdmin)