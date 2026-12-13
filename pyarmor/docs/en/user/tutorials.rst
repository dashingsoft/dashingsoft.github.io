=================
 Basic Tutorials
=================

This tutorials only apply to Pyarmor 9 (Pyarmor 9.3.2+)

.. contents::
   :depth: 2
   :local:
   :backlinks: top

.. highlight:: bash

Getting started
===============

Installing Pyarmor
------------------

Pyarmor is published on `PyPI`__ , install it by :command:`pip`::

    $ pip install pyarmor.cli

The command :command:`pyarmor` will be installed, check it::

    $ pyarmor -v
    Pyarmor 9.3.2 (trial), 000000, non-profits
    ...

__ https://pypi.org/project/pyarmor.cli/

Obfuscating script
------------------

.. program:: pyarmor obf

Obfuscate scripts by :ref:`pyarmor obf`, default output path is :file:`dist`

For example, obfuscate :file:`foo.py`::

    pyarmor obf foo.py

Run the obfsucated script::

    python dist/foo.py

Obfuscate all the scripts in :file:`src` recursively::

    pyarmor obf src

Check final output::

    ls dist/src

Obfuscate both scripts and path::

    pyarmor obf main.py lib

Use pattern to specify scripts::

    pyarmor obf src/*.py

Distributing obfuscated script
------------------------------

Only copying :file:`dist/foo.py` to target machine will not work.

It need install runtime package :term:`pyarmor.mini`::

  # Building device, tar obfuscated script
  tar czf dist.tar.gz dist/foo.py

  # Target device

  # Install pyarmor.mini
  pip install pyarmor.mini

  # Untar the obfuscated script and run it
  tar xzf dist.tar.gz
  python dist/foo.py

Using builtin pyarmor_mini
--------------------------

Pyarmor alse supports builtin :term:`pyarmor_mini`, so that it need not install package :term:`pyarmor.mini` in target machine

Enable this feature by this plugin::

  pyarmor env push plugins MiniPlugin

The obfuscate the script again::

  pyarmor obf -O dist1 foo.py

  ls dist1/

There is extra :file:`pyarmor_mini.so` in the ouptput path

Copy the whole folder :file:`dist1` to target machine, :file:`dist/foo.py` could be run without installing package :term:`pyarmor.mini`

Disable this feature::

  pyarmor env pop plugins MiniPlugin

Packing script
--------------

Pyarmor need call `PyInstaller`_ to pack the obfuscated script to final bundle, so first install `PyInstaller`_::

    pip install pyinstaller

Then use :ref:`pyarmor pack` to pack plain script :file:`foo.py` to :file:`dist2`::

  pyarmor pack -O dist2 foo.py

  ls ./dist2

  tar czf dist2.tar.gz dist2/

Then copy :file:`dist2.tar.gz` to target device, and run executable file in this path::

  # This is target device
  tar xzf dist2.tar.gz
  ls dist2/
  dist2/foo

Pack plain script to one executable by :option:`pyarmor pack -F`::

  pyarmor pack -F -O dist3 foo.py

  ls dist3/

Use :ref:`pyarmor env` to set extra `PyInstaller`_ options. For example::

  pyarmor env push pack:pyi_options -- --clean --icon app.icon

  pyarmor pack -F -O dist3 foo.py

Fastest obfuscated scripts
--------------------------

By default :ref:`pyarmor obf` generates :term:`VMC Script`

If need high performance to run the obfuscated scripts, use option :option:`-x` to generate :term:`MINI Script`::

  pyarmor obf -x -O dist4 foo.py

Mixing string
-------------

By default mixing the strings length between 6 and 200

No mixing any string to improve runtime performance::

  pyarmor env set mix_str 0

Mixing all length > 2 strings::

  pyarmor env set mix_str 2

Mixing strings length between  2 and 300::

  pyarmor env set mix_str 2 300

Reset to default::

  pyarmor env reset mix_str

Combination obfuscation
-----------------------

Step 1: obfuscate :file:`foo.py` to temp ouput by Pyarmor 9::

  pyarmor obf -O temp foo.py

Step 2: obfuscate output by Pyarmor 8::

  pyarmor gen -O dist5 temp/foo.py

The final output is :file:`dist5/foo.py`

Expiring obfuscated scripts
---------------------------

Pyarmor 9 doesn't support this feature directly, it uses combination obfuscation

Step 1: obfuscate :file:`foo.py` to temp ouput by Pyarmor 9::

  pyarmor obf foo.py -O temp

Step 2: obfuscate first step ouput by Pyarmor 8, set expired date ``2026-12-31``::

  pyarmor gen --expired 2026-12-31 -O dist5 temp/foo.py

The final oupput :file:`dist5/foo.py` will be expired on 2026-12-31

Binding obfuscated scripts to device
------------------------------------

Seem as expiring feature, refer to `Pyarmor 8 Binding obfuscated scripts to device`__

__ https://pyarmor.readthedocs.io/en/latest/tutorial/getting-started.html#binding-obfuscated-scripts-to-device

Using project
=============

.. program:: pyarmor init

Creating project
----------------

Use :ref:`pyarmor init` to create project in current path, and set project entry script, modules and packages::

  cd /path/to/myproject/src

  pyarmor init -e main.py -m fibo.py -m fibo2.py -p pkga -p lib/pkg

Check project files in details::

  pyarmor build -L

It also could be using :option:`-s` to set project src::

  cd /path/to/myproject/
  mkdir build
  cd build
  pyarmor init -s ../src

After project created, :ref:`pyarmor init` could append project files::

  pyarmor init  -e ../src/main.py
  pyarmor init -m ../src/fibo.py -p ../src/pkga
  pyarmor init -m "../utils/*.py"

Creating auto-search project
----------------------------

Using :option:`-a` to create auto-search project::

  cd /path/to/myproject/src/
  pyarmor init -a

All the scripts in the project src belong to this auto-search project

Check the files in details::

  pyarmor build -L

Exclude some paths or files by filter::

  pyarmor env push excludes venv "test_*.py" fibo.py

Remove one filter::

  pyarmor env pop excludes fibo.py

Clear all exclude filters::

  pyarmor env reset excludes

Disable auto-search feature::

  pyarmor env set auto_search 0

.. program:: pyarmor build

Obfuscating project
-------------------

Run build command in project path to obfuscate all project files to :term:`VMC Script`::

  pyarmor build

Default path is :file:`dist`, use :option:`-O` to specify another one::

  pyarmor build -O dist2

Generate faster :term:`MINI Script` by :option:`--mini`::

  pyarmor build --mini -O dist3

Distributing project
--------------------

Add required package :term:`pyarmor.mini` to package setup file. For example

Add one line in :file:`pyproject.toml`::

  [project]
  ...
  dependencies = [
    ...
    "pyarmor.mini ~= 4.0"
    ]

or :file:`setup.py`::

  install_requires=[
        ...
        'pyarmor.mini~=4.0'
    ],

Then pack the obfuscated project as normal Python packages.

Packing project to one bundle
-----------------------------

Using :option:`--pack` to pack project entry script :file:`main.py`::

  pyarmor build --pack onedir -O dist4

It first obfuscates all project files to  :term:`VMC Script`, then pack them to folder :file:`dist4`, generate executable :command:`dist4/main` at the same time

Copy whole folder :file:`dist4` to target device, and run executable :command:`main`

Packing to one executable with other obfuscation options by this way::

  pyarmor build --pack onedir -O dist5 --mini

If obfuscate project files to :term:`MINI Script`, then pack to one executable :file:`dist5/main`

Updating project settings
-------------------------

Set project entry script::

  pyarmor env set scripts main.py

Append new script to project::

  pyarmor env push scripts utils.py

Append new module to project::

  pyarmor env push modules fibo.py cook.py

Append new package to project::

  pyarmor env push packages joker

Remove one package from project::

  pyarmor env pop packages joker

Clear all project settings (use with caution)::

  pyarmor init -C

Completion Option
-----------------

Use Pyarmor Shell to complete command, option, value, filename

Generally completion key is :kbd:`Tab`, but it's depend of OS settings

Use :ref:`pyarmor env` without argument, enter project domain::

  $ pyarmor env
  (project)

Type :kbd:`?` then :kbd:`Enter`, show all commands::

  (project) ?
  cd exit get help info ls pop push reset set use

  (project)

Type :kbd:`set` :kbd:`Space` :kbd:`Tab`, show available options, next type :kbd:`p` :kbd:`a` :kbd:`Tab` to complete ``package``::

  (project) set packages mypkg

Try to use completion key :kbd:`Tab` anywhere to help input

Refactor script
===============

RFT Scripts rename functions, variables, classes, and methods within the script while keep the original script structure

Refactoring simple script
-------------------------

Use :option:`pyarmor obf --rft` to refactor simple script::

  pyarmor obf --rft -O rdist foo.py

  cat rdist/foo.py

Combine with other obfuscations::

  pyarmor obf --rft -x -O rdist1 foo.py
  cat rdist1/foo.py

  pyarmor obf --rft -xx -O rdist2 foo.py
  cat rdist2/foo.py

Refactoring complex scripts
---------------------------

Create one test project with complex script :file:`queens.py`::

  mkdir test && cd test
  pyarmor init -e queens.py

Refactor this product and run output script::

  pyarmor build --rft

  cat dist/queens.py

  python dist/queens.py

It raises exception like this::

  AttributeError: 'pyarmor__7' object has no attribute 'run'

In order to fix this issue, use :option:`--autofix` first::

  pyarmor build --autofix 1

And refactor project again::

  pyarmor build --rft

Test output script::

  python dist/queens.py

If still not works, repeat auto-fix process several times::

  pyarmor build --autofix 1
  pyarmor build --rft
  python dist/queens.py

The auto-fix mode will retain all unknown attributes, which may result in many names remaining unchanged

It can rename more names by using another auto-fix mode

First clear the refactor rules generated by previous auto-fix mode::

  pyarmor build --autofix 0
  pyarmor build --rft

Then use new auto-fix mode ``2``::

  pyarmor build --autofix 2
  pyarmor build --rft -O dist2
  python dist/queens.py

Comparing with above output, almost all names have been renamed

Refactoring package
-------------------

Because the package will be imported by outer scripts, the exported classes and functions can't be renamed

In order to keep these names, one way is to enable option `export_mode`::

  $ pyarmor env -p set rft:export_mode 1

Thus all the names list in the module attribute ``__all__`` aren't changed, and

- If this is one class, no rename all the attributes and methods
- If this is one function, no rename function arguments

First create one project with package `tomjson`::

  pyarmor init -p tomjson

Refactor it without auto export::

  pyarmor build --rft

  ls dist/tomjson

Then enable auto-mode, and build project again::

  pyarmor env set rft:export_mode 1
  pyarmor build --rft -O dist2

  ls dist2/tomjson

Compare the output in different modes

Enable random name mode
-----------------------

After refactor, by default new names are prefix with increasing number.

For example ``pyarmor__1``, ``pyarmor__2`` etc.

Enable random name by :option:`--randname`::

  pyarmor build --randname 1
  pyarmor build --rft -O dist3

Disable this feature by this command::

  pyarmor build --randname 0
  pyarmor build --rft -O dist3

Removing docstring
------------------

Enable remove docstring in the scripts::

  pyarmor env rft:remove_docstr 1
  pyarmor build --rft -O dist4

Renaming builtin names
----------------------

Enable rename builtin name ``print``, ``open`` etc.::

  pyarmor env rft:builtin_mode 1
  pyarmor build --rft -O dist5

Renaming module filename
------------------------

The filenames of modules colud be renamed too.

Create one project with main script and one package::

  cd /path/to/test
  pyarmor init -e main.py -p joker

Enable rename module feature and build project again::

  pyarmor env rft:rename_module_name 1
  pyarmor build --rft -O dist6
  python dist6/main.py

  ls -lR dist6

Note that project ``scripts`` won't be renamed even this feature is enabled

====================
 Advanced Tutorials
====================

The part is for senior users, some of features need C compile and Python extension build environments

.. contents::
   :depth: 2
   :local:
   :backlinks: top

Irreversible :term:`ECC Script`
===============================

First configure C compiler, it's same as `BCC mode`__

Generate the currently most secure :term:`ECC Script` by this command::

  pyarmor obf -xxx foo.py

Use :option:`--ecc` for project::

  pyarmor build --ecc

:term:`ECC Script` is more secure and faster than :term:`VMC Script`

But it need long building time because compiling C source code

__ https://pyarmor.readthedocs.io/en/latest/topic/bccmode.html

Converting obfuscated script to extension
=========================================

Enable this feature by plugin `ExtensionPlugin`::

  pyarmor env push plugins ExtensionPlugin

This plugin could convert the obfuscated scripts to extension modules

Make sure this device could build extension module by this command::

  gcc -shared -o foo.so $(python3-config --cflags) foo.c $(python3-config --ldflags)

Then obfuscate the script again::

  pyarmor obf foo.py

  ls dist/foo.so

This plugin will be called by :ref:`pyarmor obf` automatically.

Disable this feature::

  pyarmor env pop plugins ExtensionPlugin

Advanced refactor features
==========================

For complex scripts, there are two main problems when running refactored scripts

- AttributeError
- Function argument errors

For example::

  AttributeError: 'pyarmor__7' object has no attribute 'run'

In addition to auto-fix mode, it can also be solved by manually configuring rules

Attribute errors
----------------

Let's look at one example script `fibo.py`, there are the following lines:

.. code-block:: python

   def fib(obj, n):
       obj.name = 'fibo'
       obj.value = n
       obj.run()
       return obj.result

The problem is that the argument `obj` type is unknown.

The simple way to fix this issue is to exclude these attributes. For example::

  pyarmor env push rft:exclude_names name value run

The second way is annotation by updating script. For example:

.. code-block:: python

   def fib(obj: QuickFibo, n):
       obj.name = 'fibo'
       obj.value = n
       obj.run()
       return obj.result

The third way is to set rules to rename the attributes. For examle, this rule tell Pyarmor to rename all the attributes of `obj` which in the module `fibo` and function `fib`::

  $ pyarmor env push rft:attr_rules "fibo::fib:obj.*"

After rules are changed, rebuild the project::

  pyarmor build --rft

Argument errors
---------------

If the error is that argument name does not exist.

First solution, no rename any argument::

  pyarmor env set rft:argument_mode 0

Or only rename posonly arguments, ``*args`` and ``**kwargs``::

  $ pyarmor env set rft:argument_mode 1

It is easy to configure, but most function arguments may not be renamed

If only a few functions have this problem, exclude them, but keep all the others to rename their arguments.

For example, in the script :file:`fibo.py`:

.. code-block:: python

   def show(rlist, n, delta=2):
       print('fibo', n, 'is', rlist)
       return n + delta

   if __name__ == '__main__':
       ...
       kwarg = {'n': n, 'delta': 3}
       show(result, **kwarg)


The function `show` is the only problem, so exclude it only::

  pyarmor env set rft:argument_mode 3
  pyarmor env push rft:exclude_funcs fibo::show

After rules are changed, rebuild the project::

  pyarmor build --rft

Advanced auto-fix mode
----------------------

The strategy of this mode is to roughly renaming all functions, classes, and methods in the project, and use refactor rules to fix problem

It can basically rename all the names in the script written by oneself, but it generally need add rules manually

Create one project in fresh path::

  cd /path/to/project/
  mkdir myrft
  cd myrft
  pyarmor init -e ../main.py -m ../*.py -p ../pkg1

First refactor project, all the refactor problem will be stored in the work path of the project::

  pyarmor build --rft

Then apply advanced auto-fix mode ``3``::

  pyarmor build --autofix 3

It will read project refactor problem data last build, and then generate new rules, store them in the work path of project.

Refactor the project to apply these new rules::

  pyarmor build --rft

Check the final output::

  python dist/main.py

If it doesn't work, it need add rules manually

Supporting freethreading Python
================================

All Pyarmor 9 scripts could be run by free-threading Python

Though Pyarmor couldn't be run by freethreading Python, but the runtime package :term:`pyarmor.mini` supports freethreading Python.

Just install free-threaded extension `pyarmor_mini` in target device to run any Pyarmor 9 scripts::

  $ python3.13t -m pip install pyarmor.mini

There is an extra work for :term:`ECC Script`. It need use :option:`--ecc-nogil` to generate freethreading :term:`ECC Script` respectively::

  $ pyarmor build --ecc-nogil

:option:`--ecc` only works for non-freethreading Python.

Security first obfuscation policy
=================================

The recommended commands::

    pyarmor obf --rft -xxx foo.py
    pyarmor build --ecc-rft

Secondly::

    pyarmor obf --rft -xx foo.py
    pyarmor build --vmc-rft

For security first it's not recommended to use :term:`MINI Script` alone

Performance first obfuscation policy
====================================

The recommended commands::

    pyarmor obf --rft -x foo.py
    pyarmor build --mini-rft

Secondly::

    pyarmor obf --rft -xxx foo.py
    pyarmor build --ecc-rft

Finally::

    pyarmor obf --rft -xx foo.py
    pyarmor build --vmc-rft

Regarding anti-debug
====================

Pyarmor focuses on protecting Python scripts, through several irreversible obfuscation methods, Pyarmor makes sure the obfuscated scripts can't be restored by any way.

But it isn't good at memory protection and anti-debug. If you care about runtime memory data, or runtime key verification, generally it need extra methods to prevent debugger from hacking dynamic libraries.

If you are publishing obfuscated scripts packaged with PyInstaller, in this case PyInstaller will generate a built-in interpreter, make sure your scripts only works with this built-in interpreter, you can use many tools to protect executable files and dynamic libraries.

If you are publishing one package, which means Python interpreter is external, it is theoretically difficult to implement anti-debugging.

Pyarmor now could convert obfuscated scripts into C source code of extension modules

You can combine any C code protection tool to distribute your package

Using module ``pyarmor.cli.buildext`` could generate C source of extension module for the obfuscated script::

  python -m pyarmor.cli.buildext dist/foo.py

Check the usage::

  python -m pyarmor.cli.buildext -h


.. _PyInstaller: https://pyinstaller.org/en/stable/usage.html
