==========
 命令手册
==========

.. highlight:: console

Pyarmor 9 的命令可以分为两类，`obf` 和 `pack` 直接操作脚本，接下来三个则用来管理工程

.. contents::
   :depth: 2
   :local:
   :backlinks: top

.. _pyarmor obf:

pyarmor obf
===========

.. program:: pyarmor obf

使用默认选项生成加密脚本，在命令行列出需要加密的脚本

.. describe:: 语法

pyarmor obf -h
    显示命令帮助

pyarmor obf [-x] [--rft] [-O PATH] SCRIPT ...
    使用默认选项生成加密脚本

pyarmor obf -j [-x] [--rft] [-O PATH] SCRIPT ...
    借用工程选项加密命令行列出的脚本

.. describe:: 选项

.. option:: -x

   指定生成的加密脚本的安全级别，这个选项可以使用 1～3次

   如果需要加密脚本在运行时刻最快，使用该选项一次，例如::

       pyarmor -x foo.py

   如果需要加密脚本的安全性最好，使用该选项三次，例如::

       pyarmor -xxx foo.py

   如果没有指定该选项，和使用该选项二次是等价的，例如::

       pyarmor foo.py
       pyarmor -xx foo.py

.. option:: --rft, -f

   生成重构脚本，例如，存放重构后的脚本到 :file:`rdist` 下面::

       pyarmor -O rdist foo.py

   该选项可以和 :option:`-x` 组和使用，先重构，然后在加密重构后的脚本::

       pyarmor -O rdist -xx foo.py

.. option:: -O PATH, --output PATH

   指定加密脚本的输出路径，默认是 :file:`dist`

.. option:: -j

   没有指定该选项，那么加密脚本使用的是默认选项

   对于复杂脚本，默认选项不工作，就需要使用该选项

   该选项需要使用 :ref:`pyarmor env` 设置相应的选项，请参考下面的示例

参数 SCRIPT 可以指定多个文件，例如::

    pyarmor obf lib/fibo.py src/util.py

如果是路径，可以直接加密整个路径下的文件，但是不会递归子目录，例如::

    pyarmor obf src/

如果需要递归子目录，需要设置加密环境，并使用选项 :option:`-j` ，例如::

    pyarmor env set rescursive 1
    pyarmor obj -j src/

.. _pyarmor pack:

pyarmor pack
============

.. program:: pyarmor pack

使用默认选项加密并打包脚本，相当于组合了 :ref:`pyarmor obf` 和打包功能

.. describe:: 语法

pyarmor pack -h
    显示命令帮助

pyarmor pack [-D] [-j] [-x] [--rft] [-O PATH] SCRIPT ...
    打包加密脚本成为可执行文件，所有相关文件存放在一个目录

pyarmor pack -F [-j] [-x] [--rft] [-O PATH] SCRIPT ...
    打包加密脚本以及所有相关文件成为一个可执行文件

pyarmor pack -E [-j] [-x] [--rft] [-O PATH] SCRIPT ...
    转换加密脚本成为扩展模块

.. describe:: 选项

.. option:: -D, --onedir

   默认打包选项， 打包加密脚本相关的所有文件到包括可执行文件的一个目录::

       pyarmor pack foo.py

   也可以组合指定任意加密选项，例如::

       pyarmor pack -D -xxx foo.py

.. option:: -F, --onefile

   打包加密脚本成为单文件可执行文件，例如::

       pyarmor pack -F --rft -x foo.py

.. option:: -E, --ext

   打包加密脚本成为扩展模块，例如::

       pyarmor pack -E -x foo.py

   不支持转换 :term:`RFT` 脚本为扩展模块

其他选项和 :ref:`pyarmor obf` 完全相同

.. describe:: 说明

这里的打包功能 :option:`-F` 和 :option:`-D` ，其内部实现是组合 :ref:`pyarmor obf` 和 `PyInstaller`_ 的功能

如果需要额外的打包选项，通过设置选项 ``pack:pyi_options`` ，例如::

    pyarmor env push pack:pyi_options --name foo --icon app.icon

然后打包的时候指定使用工程选项::

    pyarmor pack -j foo.py

如果需要修改打包选项，可以先清空原来的值，然后重新设置::

    pyarmor env reset pack:pyi_options
    pyarmor env push pack:pyi_options --name joker

.. _pyarmor init:

pyarmor init
============

.. program:: pyarmor init

在当前目录创建工程，修改工程和显示工程信息

.. describe:: 语法

pyarmor init -h
    显示命令帮助

pyarmor init [-s PATH] [-x PATTERN] [-r]
    创建工程，指定工程源文件路径，并把该路径下的模块和包增加到工程

pyarmor init [-e FILE] [-m FILE] [-p PATH]
    增加指定的脚本，模块和包到工程

pyarmor init -C [-s PATH] ...
    清除工程原来的设置，然后设置工程的新属性值

pyarmor init
    显示当前目录的工程信息

.. describe:: 选项

.. option:: -s PATH, --src PATH

   工程源路径，相对路径或者绝对路径，默认值是当前路径

.. option:: -x PATTERN, --exclude PATTERN

   搜索工程源路径的时候排除匹配的文件或者目录，使用 fnmatch 的格式进行匹配

   该选项可以使用多次，任何一个模式匹配的文件都会被排除在工程之外

   模式可以包含通配符，匹配任意目录下面的文件或者目录名称，例如::

       __pycache__
       config.py
       test_*.py
       data*

   如果需要匹配指定包下面的文件和目录，使用包前缀模式，例如::

       pkgname:test_*.py
       pkgname:config

.. option:: -e FILE, --entry FILE

   指定工程脚本，相对路径或者绝对路径的文件，可以使用多次指定多个脚本

   如果是相对路径的话，总是相对于当前路径，例如::

       $ pyarmor init --src ../joker -e ../joker/card.py

   支持使用通配符，如果使用通配符的话，必须使用引号，例如::

       $ pyarmor init --src ../joker -e "../joker/*.py"

   脚本是不会被工程中其他任何其他模块导入的模块

.. option:: -m FILE, --module FILE

   指定工程模块，相对路径或者绝对路径的文件，可以使用多次指定多个模块

   相对路径和通配符的使用方法和 :option:`-e` 相同

.. option:: -p PATH, --package PATH

   指定包所在的路径，相对路径或者绝对路径，可以使用多次指定多个包

   相对路径和通配符的使用方法和 :option:`-e` 相同

   包的默认名称是最后一级的路径名称，例如，添加包 :file:`joker` 到工程::

      $ pyarmor init -p lib/joker

   如果包名称和路径名称不一致，使用后缀 ``@pkgname`` 指定包名称，例如::

      $ pyarmor init -p lib/src@joker

.. option:: -r, --recursive

   搜索工程目录下面的模块和包的模式，没有指定该选项，则不会搜索工程目录

.. option:: -C, --clean

   在创建工程之前，清空原来的工程设置，创建一个空白工程

   一般用于当前目录之前已经创建了工程，需要重新设置工程信息

.. describe:: 用法

   创建一个新的工程，增加当前路径下面的所有脚本和目录到工程中::

      $ pyarmor init -r

   需要把文件或者目录排除在工程之外，使用下面的方式::

      $ pyarmor init --exclude venv --exclude "test*.py"

   如果当前目录已经创建了工程，该命令也可以显示当前工程配置::

      $ pyarmor init

   查看工程中包含的所有脚本和模块::

      $ pyarmor build --list

   重新创建工程，只包含一个脚本::

      $ pyarmor init -C -e foo.py

   使用 :option:`-C` ，会删除原来所有的工程设置，否则仅仅修改工程设置

   创建工程之后，也可以使用命令 :ref:`pyarmor env` 修改工程配置

.. describe:: 示例

下面的所有示例中都假定当前目录还没有创建工程

1. 创建一个工程，包含当前目录下面的所有脚本和所有子目录::

    $ pyarmor init -r

2. 和上例类似，但是排除目录 venv 和所有 test 开头的脚本::

    $ pyarmor init -r --exclude venv --exclude "test*.py"

3. 修改当前工程的路径，需要使用选项 :option:`-C` 清除原来的工程路径::

    $ pyarmor init -C --src another/src -r

4. 创建一个工程，包含其他目录下面的所有脚本和目录::

    $ pyarmor init -s eke/src -r

5. 创建包含单独一个脚本的工程::

    $ pyarmor init -e foo.py

6. 创建包含单独一个模块的工程::

    $ pyarmor init -m fibo.py

7. 创建单独一个包 joker 的工程，包路径在当前目录下面的子目录 :file:`joker`::

    $ pyarmor init -p joker

8. 创建单独一个包 joker 的工程，包路径在当前目录下面的 :file:`joker/src`::

    $ pyarmor init -p joker/src@joker

9. 创建包含多个包的工程，在不同目录::

    $ pyarmor init -p mypkg -p lib/mypkg1 -p lib/mypkg2

10. 创建包含脚本，模块以及包的工程::

    $ pyarmor init -e main.py -m lib/*.py -p lib/mypkg

.. _pyarmor env:

pyarmor env
===========

.. program:: pyarmor env

用于修改 Pyarmor 所有配置选项和工程设置

Pyarmor 的配置有三个域:

- 全局域
- 本地域
- 工程域（默认域）

每一个域都有若干节，每一节中有若干配置选项

对于相同的配置选项，其优先级是工程域 > 本地域 > 全局域

默认是工程域，可用选项和节请参考 :doc:`configuration`

.. describe:: 语法

pyarmor env -h
    显示命令帮助

pyarmor env [-l | -g | -p] info [NAME]
    显示可用选项和节，以及选项的使用用法

pyarmor env [-l | -g | -p] get OPTION
    显示选项的值

pyarmor env [-l | -g | -p] set OPTION VALUE
    设置选项的值

pyarmor env [-l | -g | -p] reset OPTION
    清除选项设置，恢复到默认值

pyarmor env [-l | -g | -p] [pop | push] OPTION VALUE ...
    增加或者删除列表选项中的一个或者多个值

pyarmor env [-l | -g | -p]
    进入交互命令模式

.. describe:: 选项

.. option:: -l, --local

   查看和修改本地域的选项设置::

     $ pyarmor env -l
     (local) ls

.. option:: -g, --global

   查看和修改全局域的选项设置::

     $ pyarmor env -g
     (global)

.. option:: -p, --project

   查看和修改工程的选项设置::

     $ pyarmor env -p
     (project)

.. describe:: info

   显示可用的节和选项，当前选项的设置，以及选项的使用方法

   例如，查看工程域的所有选项和节，以及选项的当前值::

     $ pyarmor env info

     Sections:
     rft

     Options:
     src  scripts  modules  packages  excludes  recursive

     ...

   显示工程域中选项 excludes 的用法和当前设置::

     $ pyarmor env info excludes

   显示工程域中的节 rft 中所有选项和选项的设置::

     $ pyarmor env info rft

   显示工程域中的节 rft 中选项 argument_mode 的设置和使用方法::

     $ pyarmor env info rft:argument_mode

.. describe:: get

   get 用于查看选项的值，例如::

     $ pyarmor env get excludes

   OPTION 也可以使用 SECTION:OPTION 的格式，例如::

     $ pyarmor env get rft:argument_mode

.. describe:: set 和 reset

   set 用于设置选项的值，reset 用于恢复选项的默认值，例如::

     $ pyarmor env set recursive 1
     $ pyarmor env set rft:argument_mode 0

     $ pyarmor env reset recursive
     $ pyarmor env reset rft:argument_mode

.. describe:: push 和 pop

   push 和 pop 用于修改列表型选项，增加或者删除一个或者多个值

   例如向工程选项 excludes 中增加一个新的值::

      $ pyarmor env push excludes "test*.py"

   同时增加多个值::

      $ pyarmor env push excludes venv test

   如果值中包含空格，需要使用引号，例如::

     $ pyarmor env push excludes "test 2" "venv 2"

   删除一个值::

      $ pyarmor env pop excludes "test*.py"

.. describe:: 交互模式

   直接执行命令而没有参数的话，会进入交互模式。例如::

     $ pyarmor env
     (project)

   输入 :kbd:`?` 然后在键入 :kbd:`Enter` ，显示所有可用的交互命令::

     (project) ?
     cd exit get help info ls pop push reset set use
     (project)

   交互模式支持命令，选项名称，枚举选项值，文件名称的自动补全，具体内容请参考下面的 :ref:`Pyarmor Shell`

.. _pyarmor build:

pyarmor build
=============

.. program:: pyarmor build

加密工程中的所有脚本，生成相应类型的加密脚本

.. describe:: 语法

pyarmor build -h
    显示命令帮助

pyarmor build [--mini | --rft | --vmc | --ecc]
    加密工程中所有脚本为指定的加密类型

pyarmor build [--mini-rft | --vmc-rft | --ecc-rft]
    增加了重构功能的组合加密

pyarmor build [--ecc-nogil | --ecc-rft-nogil]
    生成支持 Free-Threading Python 的 :term:`ECC` 脚本

pyarmor build --autofix {0,1,2,3}
    启用或者禁用自动重构模式

pyarmor build --randname {0,1}
    启用随机名称重命名脚本

pyarmor build --list
    列出工程中所有的脚本

pyarmor build --pack {onefile, onedir, ext} [--mini | --rft | ...]
    加密工程脚本，然后打包成为可执行文件或者扩展模块

.. describe:: 说明

Pyarmor 目前还无法使用 Freethreading Python 运行，但是生成的加密脚本 :term:`MINI` ， :term:`VMC` ， 却可以直接被 Freethreading Python 执行

:term:`ECC` 则需要分别为两种环境构建脚本，其中 :option:`--ecc-nogil` 和 :option:`--ecc-rft-nogil` 就是专门用来构建 Free-Threaded 的 :term:`ECC`

.. describe:: 选项

.. option:: --mini

   构建工程，工程中的所有脚本都生成相应的 :term:`MINI`::

     $ pyarmor build --mini

.. option:: --vmc

   构建工程，工程中的所有脚本都生成相应的 :term:`VMC`::

     $ pyarmor build --vmc

.. option:: --ecc

   构建工程，工程中的所有脚本都生成相应的 :term:`ECC`::

     $ pyarmor build --ecc

.. option:: --rft

   构建工程，工程中的所有脚本都生成相应的 :term:`RFT`::

     $ pyarmor build --rft

.. option:: --mini-rft

   构建工程，工程中的所有脚本首先进行重构，然后在生成相应的 :term:`MINI`::

     $ pyarmor build --mini-rft

.. option:: --vmc-rft

   构建工程，工程中的所有脚本首先进行重构，然后在生成相应的 :term:`VMC`::

     $ pyarmor build --vmc-rft

.. option:: --ecc-rft

   构建工程，工程中的所有脚本首先进行重构，然后在生成相应的 :term:`ECC`::

     $ pyarmor build --vmc-rft

.. option:: --ecc-nogil
.. option:: --ecc-rft-nogil

   这两个选项和 :option:`--ecc` ，:option:`--ecc-rft` 的唯一区别是最终构建的 :term:`ECC` 能够使用 Freethreading Python 运行::

     $ pyarmor build --ecc-nogil
     $ pyarmor build --ecc-rft-nogil

.. option:: --autofix {0,1,2,3}

   该选项可自动生成重构规则，解决重构之后导致的脚本无法运行问题，共支持三种模式

   - 模式 1 使用最简单，一般不需要人工增加规则，但是可能很多属性都没有重命名
   - 模式 2 使用较为复杂的方式，大部分的属性都会重命名，但是有时候需要人工修改规则
   - 模式 3 使用最麻烦，但是能够重命名绝大部分属性，一般必须要人工修改规则

   基本的使用步骤是

   1. 首先启动自动重构模式，生成规则。例如::

         $ pyarmor build --autofix 1

   2. 其次执行相应的构建命令::

         $ pyarmor build --rft

   3. 然后运行重构后的脚本::

         $ python dist/foo.py

   3. 根据出现的问题修正规则文件 :file:`.pyarmor/project/rft_autofix.rules`

   4. 从第二步可以重新构建并执行，循环修正直到脚本的运行没有问题

   详细过程请参阅功能手册中的 `使用自动修正模式重构复杂脚本 <../../../learn/zh/commands.html#project-rft-autofix>`_

   如果不需要使用自动重构模式，那么使用下面的命令::

     $ pyarmor build --autofix 0

   然后在重新进行构建::

     $ pyarmor build --rft

.. option:: --randname {0,1}

   默认情况下，重构后脚本中的名称是固定前缀和顺序号，例如::

     pyarmor__1 = 1
     pyarmor__2 = 'a'

   如果启用随机名称，那么顺序号会替换成为随机名称，例如::

     $ pyarmor build --randname 1
     $ pyarmor build --rft
     $ cat dist/foo.py

     pyarmor20af2cdf6a = 1
     pyarmor5688af382c = 'a'

   如果需要禁用随机名称，那么::

      $ pyarmor build --randname 0

   然后重构工程::

      $ pyarmor build --rft

.. option:: --list

   查看工程中所有的文件，例如::

      pyarmor build --list

   当使用了通配符或者名称排除器的时候，可以检查工程文件是否正确

.. option:: --pack {onefile, F, onedir, D, ext, E}

   组合加密和打包功能，首先加密工程文件，然后打包成为可执行文件或者扩展模块

   例如，加密工程成为 :term:`ECC` 脚本，然后生成可执行文件::

        pyarmor build --pack onefile --ecc

   请参考命令 :ref:`pyarmor pack`

.. _Pyarmor Shell:

Pyarmor Shell
=============

Pyarmor Shell 是交互输入命令的模式

支持命令，选项名称，枚举选项值，文件名称的自动补全

Linux 一般使用 :kbd:`Tab` 进行补齐，具体设置和系统相关，有的平台和 Python 版本可能不支持

使用选项 ``-i`` 可以进入交互模式。例如::

  $ pyarmor -i
  (global)

输入 :kbd:`?` 然后在键入 :kbd:`Enter` ，显示所有可用的交互命令::

  (global) ?
  cd exit get help info ls pop push reset set use
  (global)

默认进入的全局域，如果需要修改工程设置，首先切换到工程域

依次输入 :kbd:`use` :kbd:`Space` :kbd:`Tab`, 可以显示所有域名，继续输入 :kbd:`p` :kbd:`Tab` 即可补全输入为 ``project``

例如::

  (global) use TAB
  (global) use project

  (project) info

使用 :ref:`pyarmor env` 不带参数，可以直接进入工程域::

  $ pyarmor env

  (project)

.. flat-table:: 表-2. 交互命令表
   :widths: 20 40 40
   :header-rows: 1

   * - 命令
     - 功能
     - 示例
   * - ?
     - 显示命令帮助
     - 显示命令 `ls` 的用法::

         (project) ? ls
   * - use
     - 切换不同的域
     - 切换到全局域，然后切换回到工程域::

         (project) use global
         (global) use project
         (project)
   * - ls
     - 列出当前可用的选项和节
     - 查看工程域中的选项和节::

         (project) ls
         Sections:
         rft

         Options:
         src  scripts  modules  packages  excludes  recursive
   * - cd
     - 切换到不同的组
     - 进入到组 rft，然后在返回上一级::

         (project) cd rft
         (project)[rft] cd ..
         (project)
   * - get
     - 显示选项的值
     - 显示工程选项 scripts 的值和所有已经设置的工程选项值::

         (project) get scripts
         scripts              = hanoi.py

         (project) get
         src                  = /Users/zhaojunde/eksuite/src
         scripts              = hanoi.py
   * - set
     - 设置选项的值
     - 设置工程选项 src 的值::

         (project) set src /Users/zhaojunde/eksuite/src
   * - reset
     - 恢复选项的默认值
     - 清除工程选项 src 的值::

         (project) reset src
   * - push
     - 增加一个值或者多个值到列表类型的选项
     - 增加脚本 :file:`foo.py` 和 :file:`fibo.py` 到工程脚本中::

         (project) push scripts foo.py fibo.py
         (project) push scripts "foo.py" "fibo.py"
   * - pop
     - 从列表类型的选项中删除一个值或者多个值
     - 从工程脚本中删除 :file:`fibo.py`::

         (project) pop scripts fibo.py
   * - info
     - 显示节中的选项，或者选项的用法
     - 显示工程域的所有选项和节::

         (project) info

       显示节 `rft` 的所有选项::

         (project) info rft

       显示选项 `argument_mode` 的使用方法::

         (project) cd rft
         (project)[rft] info argument_mode


.. _PyInstaller: https://pyinstaller.org/en/stable/usage.html
