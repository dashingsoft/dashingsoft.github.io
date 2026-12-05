======
 概念
======

.. highlight:: console

.. graphviz::
   :name: master-graph

   digraph G {
          labelloc="t"
          rankdir="LR"

          node [shape=box, style="rounded,filled"]

          c1 [label="命令行工具"]
          c3 [label="工程" fillcolor=tan]
          c4 [label="Python 脚本" fillcolor=ivory]
          c5 [label="Pyarmor 加密脚本" fillcolor=wheat]

          c4 -> c3
          c3 -> c1
          c1 -> c5
   }

.. contents:: 组成
   :depth: 2
   :local:
   :backlinks: top

.. _pyarmor-cli:

命令行工具
==========

Pyarmor 是通过命令行方式提供功能的工具

.. graphviz::
   :name: graph-pyarmor-cli-lifecycle
   :class: t-graphviz

   digraph G {
      rankdir="LR"
      node [shape=box, style=rounded, target="_top"]

      package [label="PyPI"
               href="https://pypi.org/project/pyarmor.cli/"]
      install [label="pip install pyarmor.cli"]
      pyarmor [label="pyarmor -h"]

      package -> install -> pyarmor
   }

.. _subcommands:

子命令
------

.. graphviz::
   :name: g-pyarmor-cli-components
   :class: t-graphviz

   digraph G {
      node [shape=box, style="filled,rounded", target="_top"]
      rankdir="LR"

      obf [label="pyarmor obf" fillcolor=wheat]
      pack [label="pyarmor pack" fillcolor=wheat]

      init [label="pyarmor init", href="commands.html#cmd-init"]
      env [label="pyarmor env", href="commands.html#cmd-env"]
      build [label="pyarmor build", href="commands.html#cmd-build"]

      edge [style=invis]
      obf -> pack
      init -> env -> build
   }

子命令关系
----------

.. graphviz::
   :name: g-pyarmor-cli-functions

   digraph G {
      node [shape=box, style="rounded,filled" target="_top"]

      init [label="pyarmor init", href="commands.html#cmd-init"]
      env [label="pyarmor env", href="commands.html#cmd-env"]
      build [label="pyarmor build", href="commands.html#cmd-build"]

      project [label="工程", shape=cylinder, fillcolor=tan]
      miniscript [label="MINI" fillcolor=wheat]
      vmcscript [label="VMC" fillcolor=wheat]
      eccscript [label="ECC" fillcolor=wheat]
      rftscript [label="RFT" fillcolor=wheat]
      license [label="许可证", shape=octagon, fillcolor=ivory]
      joint [shape=point]

      init -> project [label="创建"]
      env -> project [label="配置"]

      project -> build [label="选项"]
      build -> miniscript [label="生成"]
      build -> vmcscript
      joint -> rftscript [label="生成"]
      joint -> eccscript

      build -> joint [arrowhead=none, tailport=se]
      license -> joint [label="解锁", arrowhead=none]
   }

.. _project:

工程
====

工程是脚本和选项的集合

.. graphviz::
   :name: g-project-components

   digraph G {
      node [shape=box, style="rounded,filled" target="_top"]
      rankdir="LR"

      subgraph C {
          cluster=true
          style="setlinewidth(0)"

          scripts [label="脚本", href="project.html"]
          modules [label="模块", href="project.html"]
          package [label="包", href="project.html"]

          rftoptions [label="选项", shape=octagon, fillcolor=ivory]
      }

      edge [style=invis]
      scripts -> modules -> package -> rftoptions
   }

.. _obf-scripts:

加密脚本类型
============

不同加密脚本适应不同的需求

.. graphviz::
   :name: g-script-types

   digraph G {
      node [shape=box, style="rounded,filled"]
      rankdir="LR"

      subgraph C {
          cluster=true
          style="setlinewidth(0)"

          mini [label="MINI" fillcolor=wheat]
          vmc [label="VMC" fillcolor=wheat]
          ecc [label="ECC" fillcolor=tan]
          rft [label="RFT" fillcolor=tan]
      }

      edge [style=invis]
      mini -> vmc -> ecc -> rft
   }
