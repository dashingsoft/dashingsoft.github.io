======
 概念
======

.. highlight:: console

.. graphviz::
   :name: master-graph

   digraph G {
          labelloc="t"
          rankdir="LR"

          node [shape=box, style=rounded]

          c1 [label="命令行工具"
              href="concepts.html#pyarmor-cli"
              target="_top"]
          c3 [label="工程"
              href="concepts.html#project"
              target="_top"]
          c4 [label="Python 脚本", shape=plaintext]
          c5 [label="加密脚本"
              href="concepts.html#obf-scripts"
              target="_top"]

          c4 -> c3 [label="组成"]
          c3 -> c1 [label="选项"]
          c1 -> c5 [label="生成"]
   }

.. contents::
   :depth: 2
   :local:
   :backlinks: top

.. _pyarmor-cli:

命令行工具
==========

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
      node [shape=box, style=rounded, target="_top"]
      rankdir="LR"

      obf [label="pyarmor obf"]
      pack [label="pyarmor pack"]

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
      node [shape=box, style=rounded, target="_top"]

      init [label="pyarmor init", href="commands.html#cmd-init"]
      env [label="pyarmor env", href="commands.html#cmd-env"]
      build [label="pyarmor build", href="commands.html#cmd-build"]

      project [label="工程", href="concepts.html#project"]
      miniscript [label="MINI 加密脚本", href="concepts.html#mini-script"]
      vmcscript [label="VMC 加密脚本", href="concepts.html#rft-script"]
      eccscript [label="ECC 加密脚本", href="concepts.html#rft-script"]
      rftscript [label="RFT 加密脚本", href="concepts.html#rft-script"]
      license [label="许可证", shape=octagon, fillcolor=wheat]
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

.. graphviz::
   :name: g-project-components

   digraph G {
      node [shape=box, style=rounded, target="_top"]
      rankdir="LR"

      subgraph C {
          cluster=true
          style="setlinewidth(0)"

          scripts [label="脚本", href="project.html"]
          modules [label="模块", href="project.html"]
          package [label="包", href="project.html"]

          rftoptions [label="选项", shape=oval]
      }

      edge [style=invis]
      scripts -> modules -> package -> rftoptions
   }

.. _obf-scripts:

加密脚本类型
============

.. graphviz::
   :name: g-script-types

   digraph G {
      node [shape=box, style=rounded, target="_top"]
      rankdir="LR"

      subgraph C {
          cluster=true
          style="setlinewidth(0)"

          std [label="STD"]
          mini [label="MINI"]
          vmc [label="VMC"]
          ecc [label="ECC"]
          rft [label="RFT"]
      }

      edge [style=invis]
      std -> mini -> vmc -> ecc -> rft
   }
