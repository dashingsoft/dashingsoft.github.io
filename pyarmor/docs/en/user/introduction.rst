==============
 Introduction
==============

In order to improve performance of obfuscated scripts, Pyarmor 9 introduces 4 new scripts:

- :term:`MINI Script`
- :term:`VMC Script`
- :term:`ECC Script`
- :term:`RFT Script`

Compared with previous Pyarmor 8 obfuscated scripts, they

- Use a simplified extension :term:`pyarmor_mini`
- Supports Free-threading for Python 3.13+

.. seealso:: `Pyarmor 8 User Documentation`__

__ https://pyarmor.readthedocs.io/en/latest/

Obufscated scripts
==================

.. glossary::

   MINI Script
     The main purpose is to improve performance, and the obfuscated scripts is designed to provide web services

     MINI Script need refactor to prevent scripts from be reversed. If no refactor, the security level is almost same as .pyc file

     It need import extension :term:`pyarmor_mini`

   RFT Script
     RFT Scripts simply rename functions, variables, classes, and methods within the script while keep the original script structure

     :term:`MINI Script` still need binary extension which make running obfuscated scripts more complex

      RFT scripts need not binary extension, they can be used wherever normal Python scripts can be used

      For example, use it in WASM, pass it to Nuitka, CPython, even Pyarmor to continue processing

   ECC Script
     ECC Script only converts the statements in the function, just think of function body is replaced by C code which are compiled to machine instruction in the final obfuscated scripts.

     It need C compiler to compile C source, and so long building time

     This obfuscation is irreversible.

     It need Python extension :term:`pyarmor_mini` to run

   VMC Script
     VMC Script is similar with :term:`ECC Script`, but the function body is replaced by VM code defined by Pyarmor.

     It need not C compiler in build time, but this obfuscation is reversible.

     It need Python extension :term:`pyarmor_mini` to run


Project
=======

.. glossary::

   Project
       工程是需要加密的脚本和加密选项的集合

       工程包含脚本，模块和包，以及加密脚本的各种选项

Pyarmor 9 uses :term:`Project` to manage all the scripts to handle the complex relations between modules and packages, so that the scripts could be reformed correctly.

Subcommands
===========

直接加密脚本的命令，适用于初级用户，只提供简单选项

- :ref:`pyarmor obf`
- :ref:`pyarmor pack`

使用工程管理和加密脚本的命令，支持 Pyarmor 提供的全部功能

- :ref:`pyarmor init`
- :ref:`pyarmor env`
- :ref:`pyarmor build`

.. graphviz::

   digraph Relations {

     node [style="rounded,filled"]

     P1 [label="Project" shape=cylinder fillcolor=tan]

     C1 [label="pyarmor init" shape=rect]
     C2 [label="pyarmor env" shape=rect]
     C3 [label="pyarmor build" shape=rect]

     X1 [label="Options" shape=hexagon fillcolor=ivory]

     S1 [label="MINI" shape=octagon fillcolor=wheat]
     S2 [label="VMC" shape=octagon fillcolor=wheat]
     S3 [label="ECC" shape=octagon fillcolor=wheat]
     S4 [label="RFT" shape=octagon fillcolor=wheat]

     X1->C1
     C1->P1 [taillabel="Create"]

     X1->C2
     C2->P1 [taillabel="Update"]

     P1->C3
     C3->S1
     C3->S2 [label="Generate" labelfloat=true]
     C3->S3
     C3->S4
   }
