======
 简介
======

.. contents:: Pyarmor 9 组成部分
   :depth: 2
   :local:
   :backlinks: top

加密脚本
========

为了提高运行加密脚本的性能，在 Pyarmor 9 中增加的四种新的加密脚本类型

- :term:`MINI`
- :term:`VMC`
- :term:`ECC`
- :term:`RFT`

.. glossary::

  MINI : 加密脚本
      迷你型脚本

      以提高执行性能为主要目的，设计目的是用于加密提供 Web 服务的脚本

      和以前的加密脚本相比

      - 使用简化版的运行辅助扩展模块，对执行性能进行了优化
      - 不直接支持设置加密脚本有效期和绑定加密脚本到固定设备等运行时刻辅助功能
      - 支持 Freethreading 特性（Python 3.13+）

      需要扩展模块 :term:`pyarmor_mini` 才能正常运行

  RFT : 加密脚本
      重构型脚本，属于不可逆加密方式

      重构型加密脚本就是仅对脚本中函数，类，属性和方法等进行重命名，还保持原来的脚本结构

      迷你加密脚本仍然需要预编译的扩展模块，所以限制了其应用范围

      重构型加密脚本不需要扩展模块，凡是 Python 正常脚本可以使用的地方，重构型脚本都可以使用

      例如在 WASM 中使用重构型加密脚本，也可以使用 Nuitka，CPython，甚至 Pyarmor 对重构型加密脚本继续进行处理

  ECC : 加密脚本
      嵌入型脚本，属于不可逆加密方式

      嵌入型脚本不会改变模块中的函数，但是会把函数体内部的语句转换成为 C 语句，然后编译生成机器指令，加密方式不可逆

      和原来的 BCC 加密模式相比，BCC 模式是把模块中整个函数转换成为 C 语句，对脚本的改变更大，而 ECC 变形的只是函数体，相当于把 C 语句嵌入到了函数体内部，这样能更大的保留原来的 Python 脚本行为，但是性能上 BCC 应该更快一些。

      需要扩展模块 :term:`pyarmor_mini` 才能正常运行

  VMC : 加密脚本
      虚拟型脚本

      虚拟型脚本不会改变模块中的函数，但是会把函数体内部的语句转换成为虚拟指令，加密方式是可逆的

      和嵌入型（ECC）相比，主要是构建过程不需要 C 编译器，因为直接使用的是虚拟指令

      虚拟型脚本不会改变模块中的函数，但是会把函数体内部的语句转换成为虚拟指令，加密方式是可逆的

      和嵌入型（ECC）相比，主要是构建过程不需要 C 编译器，因为直接使用的是虚拟指令

      需要扩展模块 :term:`pyarmor_mini` 才能正常运行

.. seealso:: 关于不同加密脚本之间的比较，请参阅 `Pyarmor 功能特征表`__

__ https://pyarmor.readthedocs.io/zh/latest/features.html


工程
====

.. glossary::

   工程
       工程是需要加密的脚本和加密选项的集合

工程包含脚本，模块和包，以及加密脚本的各种选项

Pyarmor 子命令
==============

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

     P1 [label="工程" shape=cylinder fillcolor=tan]

     C1 [label="pyarmor init" shape=rect]
     C2 [label="pyarmor env" shape=rect]
     C3 [label="pyarmor build" shape=rect]

     X1 [label="选项" shape=hexagon fillcolor=ivory]

     S1 [label="MINI" shape=octagon fillcolor=wheat]
     S2 [label="VMC" shape=octagon fillcolor=wheat]
     S3 [label="ECC" shape=octagon fillcolor=wheat]
     S4 [label="RFT" shape=octagon fillcolor=wheat]

     X1->C1
     C1->P1 [taillabel="创建"]

     X1->C2
     C2->P1 [taillabel="修改"]

     P1->C3
     C3->S1
     C3->S2 [label="生成" labelfloat=true]
     C3->S3
     C3->S4
   }
