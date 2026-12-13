=====
 Man
=====

.. highlight:: console

Pyarmor 9 commands can be divided into two categories: `obf` and `pack` directly operate scripts, the next three are used with projects

.. contents::
   :depth: 2
   :local:
   :backlinks: top

.. _pyarmor obf:

pyarmor obf
===========

.. program:: pyarmor obf

Obfuscate all the scripts list in the command line

.. describe:: Syntax

pyarmor obf -h
    Show help

pyarmor obf [-x] [--rft] [-O PATH] SCRIPT ...
    Generate the obfuscated scripts

.. describe:: Options

.. option:: -x

   Security level of obfuscated scripts

   For fastest scripts in runtime, use it once. For example::

       pyarmor -x foo.py

   Three times for highest security level. For example::

       pyarmor -xxx foo.py

   The default is twice, in between. For example::

       pyarmor foo.py
       pyarmor -xx foo.py

.. option:: --rft, -f

   Refactor the script. For example::

       pyarmor -O rdist foo.py

   Combine with :option:`-x`, first refactor, then obfuscate the script::

       pyarmor -O rdist --rft -xx foo.py

.. option:: -O PATH, --output PATH

   Output path, default is :file:`dist`

The argument ``SCRIPT`` can be used multiple times. For example::

    pyarmor obf lib/fibo.py src/util.py

If it's path, recursively all the scripts in this path. For example::

    pyarmor obf src/

If need exclude some paths or scripts, use :ref:`pyarmor env` to set option :ref:`excludes <project-section>`

For example, exclude any name is :file:`mytest`::

    pyarmor env push excludes "mytest"
    pyarmor obj src/

.. _pyarmor pack:

pyarmor pack
============

.. program:: pyarmor pack

First obfuscate the scripts, then pack them to one bundle

.. describe:: Syntax

pyarmor pack -h
    Show help

pyarmor pack -D [-x] [--rft] [-O PATH] SCRIPT ...
    Create a one-folder bundle containing an executable (default)

pyarmor pack -F [-x] [--rft] [-O PATH] SCRIPT ...
    Create a one-file bundled executable

.. describe:: Options

.. option:: -D, --onedir

   Create a one-folder bundle containing an executable (default)::

       pyarmor pack foo.py

   Combine with obfuscation options. For example::

       pyarmor pack -D -xxx foo.py

.. option:: -F, --onefile

   Create a one-file bundled executable. For example::

       pyarmor pack -F --rft -x foo.py

Other options are same as :ref:`pyarmor obf`

.. describe:: 说明

``SCRIPT`` should be plain script, not obfuscated script.

This command equals first :ref:`pyarmor obf`, then call `PyInstaller`_

By env option ``pack:pyi_options`` to pass `PyInstaller` options. For example::

    pyarmor env push pack:pyi_options -- --name foo --icon app.icon

Then pack it::

    pyarmor pack foo.py

Append new options::

    pyarmor env push pack:pyi_options -- --hidden-import pa --hidden-import pb

Clear this option::

    pyarmor env reset pack:pyi_options

.. _pyarmor init:

pyarmor init
============

.. program:: pyarmor init

In current path create project, update project and show project information

.. describe:: Syntax

pyarmor init -h
    Show help

pyarmor init [-s PATH] [-x PATTERN] [-a]
    Create project, set project src, add contents in the src to project

pyarmor init [-e FILE] [-m FILE] [-p PATH]
    Add specified items to project

pyarmor init -C [-s PATH] ...
    Clear project and reset project

pyarmor init
    Show project information

.. describe:: Option

.. option:: -s PATH, --src PATH

   Specify project src, absolute path or relative path

.. option:: -x PATTERN, --exclude PATTERN

   Exclude patterns when searching files in project src

   It supports `fnmatch` wildcards

   Use this option multiple times to exclude more

   For example::

       __pycache__
       config.py
       test_*.py
       data*

   If need exclude one package items, use package as prefix. For example::

       pkgname:test_*.py
       pkgname:config

.. option:: -e FILE, --entry FILE

   Add script to project, use this option multiple times for more scripts

   It could be absolute path, or relative path. For example::

       $ pyarmor init --src ../joker -e ../joker/card.py

   Note that wildcard is allowable, but quote it. For example::

       $ pyarmor init --src ../joker -e "../joker/*.py"

   Project script should not be imported by any other moudles

.. option:: -m FILE, --module FILE

   Add module to project, use this option multiple times for more module

   It's almost same as :option:`-e`, but project module could be imported by scripts or other modules

.. option:: -p PATH, --package PATH

   Add package to project, use this option multiple times for more packages

   The package name is last path name. For example, add package `joker` to project::

      $ pyarmor init -p lib/joker

   If package name is different, use suffix `@pkgname`. For example::

      $ pyarmor init -p lib/src@joker

.. option:: -r, --recursive

   Deprecated, use :option:`-a` instead

.. option:: -a, --auto-search

   Enable project auto search mode by this way:

   - If there is :file:`__init__.py` in :option:`--src` path, the whole project is taken as one package
   - Otherwise, scan :option:`--src` path
        - Add ``.py`` files  to project module list
        - Add subfolder to project package list

   Anyway, the project includes all the scripts in :option:`--src`

.. option:: -C, --clean

   Remove all old project information before create new project

.. describe:: Usage

   Create one project, add all scripts and packages in the current path to this project::

      $ pyarmor init -a

   If need exclude some files or paths::

      $ pyarmor init -a --exclude venv --exclude "test*.py"

   If there has project in current path, this command could show project information::

      $ pyarmor init

   Check all the files in the project::

      $ pyarmor build --list

   Re-create project in current path, only include one script::

      $ pyarmor init -C -e foo.py

   By :option:`-C`, all the old project information are removed, otherwise, only update project

   After project is created, use :ref:`pyarmor env` to update project

.. describe:: Examples

All of these examples assume there is still no project in work path

1. Create one project which include all the scripts and packages in current path::

    $ pyarmor init -a

2. Same as above, but not include path `venv` and all scripts which start with `test`::

    $ pyarmor init -a --exclude venv --exclude "test*.py"

3. Update project src, :option:`-C` is required to clean old project::

    $ pyarmor init -C --src another/src -r

4. Create one project which src is not current path::

    $ pyarmor init -s eke/src -r

5. Create one project with only one script::

    $ pyarmor init -e foo.py

6. Create one project with only one module::

    $ pyarmor init -m fibo.py

7. Create one project with one package `joker` which locates in the sub-folder`joker`::

    $ pyarmor init -p joker

8. Create one project with one package `joker` which locates in the `joker/src`::

    $ pyarmor init -p joker/src@joker

9. Create one project with many packages::

    $ pyarmor init -p mypkg -p lib/mypkg1 -p lib/mypkg2

10. Create one project with script, module and package::

    $ pyarmor init -e main.py -m lib/*.py -p lib/mypkg

.. _pyarmor env:

pyarmor env
===========

.. program:: pyarmor env

Get or set Pyarmor configuration and project settings

There are 3 domains for this command:

- global
- local
- project

Each doamin has many sections, each section has many options

For the same options, the priority is project domain > local domain > global domain

Refer to :doc:`configuration` for all available options

.. describe:: Syntax

pyarmor env -h
    Show help

pyarmor env info [NAME]
    Show available sections and options, and usage of options

pyarmor env get OPTION
    Show option value

pyarmor env set OPTION [--] VALUE
    Set option value

pyarmor env reset OPTION
    Restore option default value

pyarmor env [pop | push] OPTION [--] VALUE ...
    Add or remove one item to value list of option

pyarmor env
    Enter interactive mode

.. describe:: info

   Show available sections and options, and usage of options

   For example, print all options and sections in project domain::

     $ pyarmor env info

     Sections:
     rft

     Options:
     src  scripts  modules  packages  excludes  recursive

     ...

   Show the usage of option `excludes`::

     $ pyarmor env info excludes

   Show all the options in section `rft`::

     $ pyarmor env info rft

   Show the usage of option `argument_mode` in the section `rft`::

     $ pyarmor env info rft:argument_mode

.. describe:: get

   Show option value. For example::

     $ pyarmor env get excludes

   OPTION may be format like `SECTION:OPTION`. For example::

     $ pyarmor env get rft:argument_mode

.. describe:: set, reset

   Change option value or restore default value. For example::

     $ pyarmor env set recursive 1
     $ pyarmor env set rft:argument_mode 0

     $ pyarmor env reset recursive
     $ pyarmor env reset rft:argument_mode

   For complex option, use :kbd:`--` as separator before the value. For example::

     $ pyarmor env set pack:pyi_options -- --clean --icon myapp.ico

.. describe:: push, pop

   Add or remove one item to value list of option

   For example, add new pattern to project option `excludes`::

      $ pyarmor env push excludes "test*.py"

   Add many items in one command::

      $ pyarmor env push excludes venv test

   Quote special characaters. For example::

     $ pyarmor env push excludes "test 2" "venv 2"

   Use :kbd:`--` before option value which starts with :kbd:`-`. For example::

     $ pyarmor env push pyi_options -- --clean --icon myapp.ico

   Remove one item::

      $ pyarmor env pop excludes "test*.py"

.. describe:: Interactive Mode

   If this command is executed without action options, it will enter interactive mode. For example::

     $ pyarmor env
     (project)

   Type :kbd:`?` then press :kbd:`Enter`, show all commands::

     (project) ?
     cd exit get help info ls pop push reset set use
     (project)

   It supports option completion, refer to :ref:`Pyarmor Shell`

.. _pyarmor build:

pyarmor build
=============

.. program:: pyarmor build

Obfuscated all the scripts in the project.

.. describe:: Syntax

pyarmor build -h
    Show help

pyarmor build [--mini | --rft | --vmc | --ecc]
    Obfuscate project scripts to different forms

pyarmor build [--mini-rft | --vmc-rft | --ecc-rft]
    Combine with refactor

pyarmor build [--ecc-nogil | --ecc-rft-nogil]
    Generate :term:`ECC SCript` for free-threading Python

pyarmor build --autofix {0,1,2,3}
    Enable or disable auto-fix mode

pyarmor build --randname {0,1}
    Enable or disable random name mode

pyarmor build --list
    List project files in details

pyarmor build --pack {onefile, onedir} [--mini | --rft | ...]
    Obfuscate project scripts, then pack them to one bundle

.. describe:: Describition

Pyarmor now doesn't support free-threading Python, but the obfuscated scripts of :term:`MINI Script`, :term:`VMC Script` could run with free-threading Python directly.

:term:`ECC Script` need use :option:`--ecc-nogil` or :option:`--ecc-rft-nogil` to generate free-threading form

.. describe:: Options

.. option:: -O PATH, --output PATH

   Project output path, default is :file:`dist`

.. option:: --mini

   Generate :term:`MINI Script` for this project::

     $ pyarmor build --mini

.. option:: --vmc

   Generate :term:`VMC Script` for this project::

     $ pyarmor build --vmc

.. option:: --ecc

   Generate :term:`ECC Script` for this project::

     $ pyarmor build --ecc

.. option:: --rft

   Generate :term:`RFT Script` for this project::

     $ pyarmor build --rft

.. option:: --mini-rft

   First refactor the scripts as :term:`RFT Script`, then generate :term:`MINI Script` for this project::

     $ pyarmor build --mini-rft

.. option:: --vmc-rft

   First refactor the scripts as :term:`RFT Script`, then generate :term:`VMC Script` for this project::

     $ pyarmor build --vmc-rft

.. option:: --ecc-rft

   First refactor the scripts as :term:`RFT Script`, then generate :term:`ECC Script` for this project::

     $ pyarmor build --ecc-rft

.. option:: --ecc-nogil
.. option:: --ecc-rft-nogil

   Same as :option:`--ecc` and :option:`--ecc-rft`, but the final :term:`ECC Script` only works for free-threading Python::

     $ pyarmor build --ecc-nogil
     $ pyarmor build --ecc-rft-nogil

.. option:: --autofix {0,1,2,3}

   This option can fix refactor issues for complex scripts, it support 3 modes

   - 1: simple way, but many attributes may not be renamed
   - 2: normal way, most attributes will be renamed, but sometimes need manually update the rules
   - 3: difficult way, it could rename attributes as many as possible (more than mode 2), need manually add most of rules

   The basic steps are

   1. First start one autofix mode to generate rules. For example::

         $ pyarmor build --autofix 1

   2. Next build the script based on these rules::

         $ pyarmor build --rft

   3. Then test the result script::

         $ python dist/foo.py

   3. Fix rules `.pyarmor/project/rft_autofix.rules` by errors

   4. Loop from step 2, until no error

   Refer to `Refactor complex script by autofix mode <../../../learn/en/commands.html#project-rft-autofix>`_

   If need disable auto-fix mode, run this command::

     $ pyarmor build --autofix 0

   Then build project again::

     $ pyarmor build --rft

.. option:: --randname {0,1}

   By default, the names in refactor script are prefix `pyarmor__` with one serial number. For example::

     pyarmor__1 = 1
     pyarmor__2 = 'a'

   If this option is enabled, the suffix will be random name. For example::

     $ pyarmor build --randname 1
     $ pyarmor build --rft
     $ cat dist/foo.py

     pyarmor20af2cdf6a = 1
     pyarmor5688af382c = 'a'

   If need disable random name mode, run this command::

      $ pyarmor build --randname 0

   Then build project again::

      $ pyarmor build --rft

.. option:: --pack {onefile, F, onedir, D}

   Combining obfuscation and packing functions

   For example, obfuscate whole project to :term:`VMC Script`, then pack them to one-file executable::

        pyarmor build --pack onefile --vmc

   .. seealso:: :ref:`pyarmor pack`

.. _Pyarmor Shell:

Pyarmor Shell
=============

Pyarmor Shell is interactive mode to set build environments

It support command, option, value, filename completion

Generally completion key is :kbd:`Tab`, but it's depend of OS settings

Use :ref:`pyarmor env` without argument, enter project domain::

  $ pyarmor env
  (project)

Type :kbd:`?` then :kbd:`Enter`, show all commands::

  (project) ?
  cd exit get help info ls pop push reset set use

  (project)

Type :kbd:`i` :kbd:`Tab`, complete command ``info``, type :kdb:`Enter` to show project information::

  (project) info

Try to use completion key :kbd:`Tab` anywhere to help input

.. flat-table:: Table-2. Interactive Commands
   :widths: 20 40 40
   :header-rows: 1

   * - Action
     - Description
     - Examples
   * - ?
     - Show command help
     - Show usage of command `ls`::

         (project) ? ls
   * - use
     - Switch domain
     - Swith to global, then back to project::

         (project) use global
         (global) use project
         (project)
   * - ls
     - List all the options and sections in current scope
     - Check options and sections in project domain::

         (project) ls
         Sections:
         rft

         Options:
         src  scripts  modules  packages  excludes  recursive
   * - cd
     - Switch section
     - Enter section `rft`, then back to parent::

         (project) cd rft
         (project)[rft] cd ..
         (project)
   * - get
     - Show option value
     - Show project option `scripts` value::

         (project) get scripts
         scripts              = hanoi.py

       Show all values of project options::

         (project) get
         src                  = /Users/zhaojunde/eksuite/src
         scripts              = hanoi.py
   * - set
     - Change option value
     - Set project option `src` to new path::

         (project) set src /Users/zhaojunde/eksuite/src
   * - reset
     - Restore option value to default
     - Remove project option `src`::

         (project) reset src
   * - push
     - Add one or more items to value list of option
     - Add `foo.py` and `fibo.py` to project scripts::

         (project) push scripts foo.py fibo.py
         (project) push scripts "foo.py" "fibo.py"
   * - pop
     - Remove one item from value list of option
     - Remove script `fibo.py` from project::

         (project) pop scripts fibo.py
   * - info
     - Show option usage or available options
     - Show all sections and options in project domain::

         (project) info

       List all options in section `rft`::

         (project) info rft

       Show option `argument_mode` usage::

         (project) cd rft
         (project)[rft] info argument_mode


.. _PyInstaller: https://pyinstaller.org/en/stable/usage.html
