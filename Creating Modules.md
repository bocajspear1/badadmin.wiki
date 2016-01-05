# Creating Modules

Modules are what allow BadAdmin to create vulnerabilities and do misconfigurations. This guide will help you create new modules for BadAdmin to allow for new vulnerabilities.

## Module Basics

All modules must follow the following guidelines:
* A module must do ONE thing (one service, one type of misconfiguration, etc.), nothing more
* A module is a Python class, and must inherit the BadAdmin base module class


Design Note: CamelCasing is not recommended. Use underscores(_) for multi-word values.

## Getting Started

First, you should get an idea of the module base class. It's documentation is available here: LINK

### Base Class Basics

As mentioned before, all modules must inherit from the module base class, called `module_base` located in the `modules/base.py` file. Since all modules are in the `modules/MODULE_NAME` folder, they can import the base class as follows:

```python
from ..base import module_base
```

A module class will be created similar to as follows:

```python
class example_module(module_base):
	
	def __init__(self):
    	...
```

The base module class is abstract, and the following methods must be implemented for a module to properly function:
* **name** - Return the name of the module
* **version** - Return the version of the module
* **author** - Return the name of the module
* **description** - Return a short description of the module and what it does
* **run** - This method is executed when the module is run. We will get into more detail later in its own section.

## Building the Module

### Vulnerabilities

A module must be populated with vulnerabilties. A vulnerability object is used to represent a posible vulnerability that can be installed. These objects do not actually do the work if makeing changes, that is left to the `run` method. This is done with the `new_vulnerability` and `add_vulnerability` methods.  See their detailed parameters and returns in the module base class documentation here: LINK.


Usually, adding vulnerabilities is done during the `__init__` function.

A vulnerability object is created via the `new_vulnerability` method. For example:

```python
	...
    example_vuln = self.new_vulnerability('EXAMPLE', 'Example vulnerability')
    ...
```

The object returned can be manipulated further, such as adding dependencies and supported OSes. For example:

```python
	...
    example_vuln.add_supported_os('linux', 'ubuntu')
	...
```

Once you are satisfied with the vulnerability, you add the vulnerability by using the `add_vulnerability` method. For example:

```python
	...
    self.add_vulnerability(example_vuln)
    ...
```

Now the vulnerability is added to a list of possible vulnerabilties the module with attempt to use.



### run Method

The run method is where the vulnerabilities are actually executed. When the module executed, this is the function that BadAdmin will run. 

In this method, you will usually have a branch structure to run only the vulnerabilities that have been chosen. The list of chosen vulnerabilities can be retrieved from `self.get_running_vulns()`. 

Example:
```python
  ...
  for vuln in self.get_running_vulns():
      vuln_name = vuln.name()

      if vuln_name == 'VULN1':
          ...<CODE TO MAKE VULN1>...
      elif vuln_name = 'VULN2':
          ...<CODE TO MAKE VULN2>...
  ...
```

It is recommend to put each vulnerability into its own method.