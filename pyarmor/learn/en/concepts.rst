============
 Components
============

.. highlight:: console

.. graphviz::
   :name: master-graph

   digraph G {
          labelloc="t"
          rankdir="LR"

          node [shape=box, style="rounded,filled"]

          c1 [label="Pyarmo CLI"]
          c3 [label="Project" fillcolor=tan]
          c4 [label="Python Scripts" fillcolor=ivory]
          c5 [label="Objected Scripts" fillcolor=wheat]

          c4 -> c3
          c3 -> c1
          c1 -> c5
   }

.. contents:: Content
   :depth: 2
   :local:
   :backlinks: top

.. _pyarmor-cli:

Pyarmor CLI
===========

Pyarmor CLI is command line tool to generate the obfuscated scripts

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

Sub commands
------------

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

Sub command relationship
------------------------

.. graphviz::
   :name: g-pyarmor-cli-functions

   digraph G {
      node [shape=box, style="rounded,filled" target="_top"]

      init [label="pyarmor init", href="commands.html#cmd-init"]
      env [label="pyarmor env", href="commands.html#cmd-env"]
      build [label="pyarmor build", href="commands.html#cmd-build"]

      project [label="Project", shape=cylinder, fillcolor=tan]
      miniscript [label="MINI" fillcolor=wheat]
      vmcscript [label="VMC" fillcolor=wheat]
      eccscript [label="ECC" fillcolor=wheat]
      rftscript [label="RFT" fillcolor=wheat]
      license [label="License", shape=octagon, fillcolor=ivory]
      joint [shape=point]

      init -> project [label="Create"]
      env -> project [label="Configure"]

      project -> build [label="Options"]
      build -> miniscript [label="Generate"]
      build -> vmcscript
      joint -> rftscript [label="Generate"]
      joint -> eccscript

      build -> joint [arrowhead=none, tailport=se]
      license -> joint [label="Unlock", arrowhead=none]
   }

.. _project:

Project
=======

Project is set of scripts and options

.. graphviz::
   :name: g-project-components

   digraph G {
      node [shape=box, style="rounded,filled" target="_top"]
      rankdir="LR"

      subgraph C {
          cluster=true
          style="setlinewidth(0)"

          scripts [label="Scripts", href="project.html"]
          modules [label="Modules", href="project.html"]
          package [label="Packages", href="project.html"]

          rftoptions [label="Options", shape=octagon, fillcolor=ivory]
      }

      edge [style=invis]
      scripts -> modules -> package -> rftoptions
   }

.. _obf-scripts:

Obfuscated Scripts
==================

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
