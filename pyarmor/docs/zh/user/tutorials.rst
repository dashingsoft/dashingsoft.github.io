==========
 使用教程
==========

本教程适用于 Pyarmor 9 用户 (Pyarmor 9.3.2+)

.. contents::
   :depth: 2
   :local:
   :backlinks: top

.. highlight:: bash

快速开始
========

安装 Pyarmor
------------

Pyarmor 发布在 `PyPI`__ 上面，使用下面的命令直接安装::

    $ pip install pyarmor.cli

这将安装命令 :command:`pyarmor` ，运行下面的命令查看安装是否正确::

    $ pyarmor -v
    Pyarmor 9.3.2 (trial), 000000, non-profits
    ...

__ https://pypi.org/project/pyarmor.cli/

加密脚本
--------

.. program:: pyarmor obf

使用命令 :ref:`pyarmor obf` 来加密简单脚本，默认输出是目录 :file:`dist`

加密指定文件 :file:`foo.py`::

    pyarmor obf foo.py

运行生成的加密文件::

    python dist/foo.py

递归加密指定目录 :file:`src` 下面的所有脚本::

    pyarmor obf src

查看生成的加密脚本::

    ls dist/src

同时指定加密脚本和目录::

    pyarmor obf main.py lib

使用通配符指定文件::

    pyarmor obf src/*.py

发布加密脚本
------------

发布加密脚本到其他设备，需要拷贝加密脚本 :file:`dist/foo.py` 到目标设
备，并在目标设备安装运行包 :term:`pyarmor.mini`::
  # 构建设备: 生成发布包
  tar czf dist.tar.gz dist/foo.py

  # 目标设备:

  # 安装 pyarmor.mini
  pip install pyarmor.mini

  # 解压发布包
  tar xzf dist.tar.gz

  # 运行加密脚本
  python dist/foo.py

内置 pyarmor_mini 扩展模块
--------------------------

使用下面的插件，支持把扩展模块 :term:`pyarmor_mini` 一起发布::

  pyarmor env push plugins MiniPlugin

重新加密脚本::

  pyarmor obf -O dist1 foo.py

  ls dist1/

可以看到输出目录包含 :file:`pyarmor_mini.so`

把整个目录 :file:`dist1` 的内容拷贝到目标设备，就不再需要安装依赖包 `pyarmor.mini` ，直接运行 :file:`dist/foo.py` 即可

关闭这个功能使用下面的命令::

  pyarmor env pop plugins MiniPlugin

打包加密脚本
------------

需要发布加密脚本到没有安装 Python 的设备，在构建设备先安装 `PyInstaller`_::

  pip install PyInstaller

然后使用 :ref:`pyarmor pack` 命令加密并打包 :file:`foo.py` 到目录 :file:`dist2`::

  pyarmor pack -O dist2 foo.py

  # 查看输出结果
  ls ./dist2

  # 打包整个输出目录
  tar czf dist2.tar.gz dist2/

把整个目录打包之后拷贝到目标设备，直接运行该目录下面的可执行文件::

  # 目标设备
  tar xzf dist2.tar.gz
  ls dist2/
  dist2/foo

也可以使用选项 :option:`pyarmor pack -F` 直接生成一个加密文件::

  pyarmor pack -F -O dist3 foo.py

  ls dist3/

然后把这个可执行文件拷贝到目标设备运行即可

使用命令 :ref:`pyarmor env` 可以为 `PyInstaller`_ 设置选项 ``--clean --icon app.icon`` ，例如::

  pyarmor env push pack:pyi_options -- --clean --icon app.icon

生成速度更快的脚本
------------------

默认生成的加密脚本是兼具速度和安全性的类型 :term:`VMC` 脚本

如果对运行性能要求很高，使用选项 :option:`-x` 生成速度最快的 :term:`MINI` 脚本，当然这会降低安全性::

  pyarmor obf -x -O dist4 foo.py

字符串混淆
----------

默认混淆长度在 6-200 之间的字符串

选项 ``mix_str`` 可以用来设置混淆字符串的长度范围

不混淆任何字符串::

  pyarmor env set mix_str 0

混淆长度大于 2 的所有字符串::

  pyarmor env set mix_str 2

混淆长度范围在 2 和 300 之间的字符串::

  pyarmor env set mix_str 2 300

恢复默认设置::

  pyarmor env reset mix_str

组合加密
--------

Pyarmor 9 的脚本可以继续使用 Pyarmor 8 的功能进行加密

第一步先生成加密脚本 :file:`temp/foo.py`::

  pyarmor obf -O temp foo.py

然后继续使用 Pyarmor 8 命令加密::

  pyarmor gen -O dist5 temp/foo.py

最终生成的脚本是 :file:`dist5/foo.py` 是组合加密型脚本

设置脚本有效期
--------------

设置脚本有效期也是使用组合加密方式实现

第一步先生成加密脚本 :file:`temp/foo.py`::

  pyarmor obf foo.py -O temp

然后使用 Pyarmor 8 加密命令设置有效期到 ``2026-12-31``::

  pyarmor gen --expired 2026-12-31 -O dist5 temp/foo.py

最终生成的脚本 :file:`dist5/foo.py` ，其有效期到 2026年12月31日

绑定脚本到设备
--------------

实现方式和设置脚本有效期一样，使用组合加密和 `Pyarmor 8 的绑定到设备功能`__

__ https://pyarmor.readthedocs.io/zh/latest/tutorial/getting-started.html#id10

使用工程管理脚本
================

.. program:: pyarmor init

快速创建工程
------------

使用 :ref:`pyarmor init` 在当前目录创建工程，同时设置工程的主脚本，模块和包::

  cd /path/to/myproject/src

  pyarmor init -e main.py -m fibo.py -m fibo2.py -p pkga -p lib/pkg

查看工程文件::

  pyarmor build -L

也可以使用 :option:`-s` 指定工程源文件路径，在其他目录创建工程::

  cd /path/to/myproject/
  mkdir build
  cd build
  pyarmor init -s ../src

创建工程之后，:ref:`pyarmor init` 也可以用来继续添加工程文件::

  pyarmor init  -e ../src/main.py
  pyarmor init -m ../src/fibo.py -p ../src/pkga
  pyarmor init -m "../utils/*.py"

创建自动搜索工程
----------------

使用选项 :option:`-a` 在当前目录创建能自动搜索脚本的工程::

  cd /path/to/myproject/src/
  pyarmor init -a

使用自动搜索模式的工程自动递归搜索源文件目录下面的所有脚本

查看工程中包含的脚本::

  pyarmor build -L

排除不需要加密的目录和脚本::

  pyarmor env push excludes venv "test_*.py" fibo.py

删除某一个过滤条件::

  pyarmor env pop excludes fibo.py

清空整个过滤器::

  pyarmor env reset excludes

禁用自动搜索模式::

  pyarmor env set auto_search 0

.. program:: pyarmor build

加密工程脚本
------------

生成默认 :term:`VMC` 加密脚本，直接在工程目录下面执行::

  pyarmor build

默认输出目录为 :file:`dist` ，使用选项 :option:`-O` 可以指定输出目录::

  pyarmor build -O dist2

生成运行速度更快的 :term:`MINI` 加密脚本，使用选项 :option:`--mini`::

  pyarmor build --mini -O dist3

发布工程脚本
------------

只需要增加依赖包 :term:`pyarmor.mini` ，就可以使用原来的方式发布加密脚本

在 :file:`pyproject.toml` 中，增加一行::

  [project]
  ...
  dependencies = [
    ...
    "pyarmor.mini ~= 4.0"
    ]

或者在 :file:`setup.py` 中增加一行::

  install_requires=[
        ...
        'pyarmor.mini~=4.0'
    ],

打包工程脚本
------------

使用选项 :option:`--pack` 可以打包工程的主脚本 :file:`main.py`::

  pyarmor build --pack onedir -O dist4

该命令加密整个工程的所有脚本为 :term:`VMC` 加密脚本，然后打包加密脚本到目录 :file:`dist4` ，同时生成可执行文件 :command:`dist4/main`

可以直接把整个输出目录拷贝到任何设备，执行其中的命令 :command:`main`

也可以打包成为单个可执行文件::

  pyarmor build --pack onedir -O dist5 --mini

这个命令加密工程文件为 :term:`MINI` 脚本，并打包生成一个可执行文件 :file:`dist5/main`

直接拷贝这个可执行文件到任何设备执行

修改工程配置
------------

修改工程主脚本::

  pyarmor env set scripts main.py

增加新的脚本::

  pyarmor env push scripts utils.py

增加新的模块::

  pyarmor env push modules fibo.py cook.py

增加新的包::

  pyarmor env push packages joker

从工程中移除一个包::

  pyarmor env pop packages joker

清除工程设置，慎用::

  pyarmor init -C

命令行自动补齐
--------------

使用 Pyarmor Shell 可以实现子命令，选项，文件等自动补齐

使用 :ref:`pyarmor env` 不带参数，可以直接进入工程域::

  $ pyarmor env
  (project)

输入 :kbd:`?` 然后在键入 :kbd:`Enter` ，显示所有可用的交互命令::

  (project) ?
  cd exit get help info ls pop push reset set use
  (project)

依次输入 :kbd:`set` :kbd:`Space` :kbd:`Tab`, 显示可用选项，继续输入 :kbd:`p` :kbd:`a` :kbd:`Tab` ，可以补齐选项 ``package``::

  (project) set packages mypkg

任何时候都可以尝试使用补齐键 :kbd:`Tab` 获得输入帮助

重构脚本
========

重构相当于把脚本重新写了一遍，只是把函数，类，属性，方法等名称替换成为没有意义的名称

重构属于不可逆的加密方式，没有人能依据重构脚本得到原来对应的名称

重构脚本生成之后，可以作为普通脚本使用其他方式继续加密

重构简单脚本
------------

使用 :option:`pyarmor obf --rft` 可以生成重构脚本::

  pyarmor obf --rft -O rdist foo.py

  cat rdist/foo.py

重构之后组合加密，使用下面的命令::

  pyarmor obf --rft -x -O rdist1 foo.py
  cat rdist1/foo.py

  pyarmor obf --rft -xx -O rdist2 foo.py
  cat rdist2/foo.py

使用工程重构脚本
----------------

创建一个包含复杂脚本 :file:`queens.py` 的新工程::

  mkdir test && cd test
  pyarmor init -e queens.py

使用下面的命令进行重构并运行加密脚本::

  pyarmor build --rft

  cat dist/queens.py

  python dist/queens.py

结果是出现类似这样的运行错误::

  AttributeError: 'pyarmor__7' object has no attribute 'run'

这时候可以使用 :option:`--autofix` 自动生成额外的重构规则::

  pyarmor build --autofix 1

然后再次执行重构命令::

  pyarmor build --rft

运行重构后的脚本::

  python dist/queens.py

自动修正模式可以递增使用，每次使用都会新增重构规则

如果依旧出现问题，可以重复几次下面的循环::

  pyarmor build --autofix 1
  pyarmor build --rft
  python dist/queens.py

使用上面的方法生成的重构规则会保留所有未知的属性，可能会造成很多名称没有改变

可以通过调整自动修正模式的方式，重命名更多名称

但是已经生成修正规则会影响重构结果，所以首先清空原来的自动修正规则::

  pyarmor build --autofix 0
  pyarmor build --rft

然后使用新的自动重构模式::

  pyarmor build --autofix 2
  pyarmor build --rft -O dist2
  python dist/queens.py

重构脚本也可以正常运行，比较和原来的重构脚本，就会发现基本所有的名称都被重命名了

重构包
------

自动输出选项 `export_mode` 可以保持模块属性 ``__all__`` 中列出的名称不会被重命名

- 如果该名称是一个类，那么类的属性和方法，都不会进行重命名
- 如果该名称是一个函数，那么函数的参数也不会进行重命名

创建一个工程，首先不启用自动输出功能::

  pyarmor init -p tomjson
  pyarmor build --rft

  ls dist/tomjson

然后配置构建环境，启用自动输出功能::

  pyarmor env set rft:export_mode 1
  pyarmor build --rft -O dist2

  ls dist2/tomjson

比较两者的输出结果

使用随机名称
------------

默认情况下，重命名后的名称是依次递增的数值，例如 ``pyarmor__1``, ``pyarmor__2`` 等

如果需要使用随机名称，使用选项 :option:`--randname`::

  pyarmor build --randname 1
  pyarmor build --rft -O dist3

禁用随机名称使用下面的命令::

  pyarmor build --randname 0
  pyarmor build --rft -O dist3

删除脚本中的文档字符串
----------------------

修改构建环境参数，然后重新构建工程::

  pyarmor env rft:remove_docstr 1
  pyarmor build --rft -O dist4

内置名称重命名模式
------------------

重命名内置函数，例如 `print`, `open` 等

修改构建环境参数，然后重新构建工程::

  pyarmor env rft:builtin_mode 1
  pyarmor build --rft -O dist5

重命名模块名称
--------------

模块名称也可以被重命名，但是主脚本不会被重命名，在工程 ``scripts`` 中脚本都不会被重命名

创建一个新工程，包含主脚本和一个包::

  cd /path/to/test
  pyarmor init -e main.py -p joker

修改构建环境参数，然后重新构建工程::

  pyarmor env rft:rename_module_name 1
  pyarmor build --rft -O dist6
  python dist6/main.py

  ls -lR dist6

==========
 高级教程
==========

这部分内容适用于高级开发用户，部分功能需要 C 编译器的配置和支持

.. contents::
   :depth: 2
   :local:
   :backlinks: top

不可逆加密脚本 :term:`ECC`
==========================

首先配置 C 编译器，其配置方法和 `BCC 模式`__ 完全一样

使用下面的命令生成目前安全性最高的 :term:`ECC` 脚本::

  pyarmor obf -xxx foo.py

在工程中使用选项 :option:`--ecc`::

  pyarmor build --ecc

:term:`ECC` 脚本安全性更高，运行性能也快于默认脚本类型 :term:`VMC`

但是构建时间较长，因为需要使用编译 C 文件代码，这特别消耗时间

__ https://pyarmor.readthedocs.io/zh/latest/topic/bccmode.html

转换加密脚本为扩展模块
======================

首先启用内置插件 `ExtensionPlugin`::

  pyarmor env push plugins ExtensionPlugin

该插件能够转换加密脚本为扩展模块

同时需要构建环境能够编译扩展模块，例如::

  gcc -shared -o foo.so $(python3-config --cflags) foo.c $(python3-config --ldflags)

然后重新加密脚本::

  pyarmor obf foo.py

  ls dist/foo.so

转换插件会在加密完成之后自动被调用

禁用该功能::

  pyarmor env pop plugins ExtensionPlugin

高级重构功能
============

对于复杂脚本，使用默认选项生成的重构型脚本，运行的时候主要会出现两种类型的问题

- 对象的属性名称不存在
- 函数的参数名称不存在

例如::

  AttributeError: 'pyarmor__7' object has no attribute 'run'

除了上文中提到的自动生成重构规则的方法之外，还可以通过人工配置规则的方式来解决

属性名称不存在
--------------

如果提示属性名称 ``xxxx`` 不存在，最简单的方式是直接增加排除规则，不重命名该属性::

  $ pyarmor env set rft:exclude_names xxxx

这样可以简化配置，但是可能造成更多的名称没有被重命名

另外一种方式，是对出现问题的属性进行单独配置

例如在脚本 `fibo.py` 中，有如下的代码块:

.. code-block:: python

   def fib(obj, n):
       obj.name = 'fibo'
       obj.value = n
       obj.run()
       return obj.result

因为参数 `obj` 的类型不确定，所以默认情况是不会对其属性进行重命名，这样运行的时候会导致问题属性找不到的问题。

一种解决方案是使用 annotation 指定变量类型，例如:

.. code-block:: python

   def fib(obj: QuickFibo, n):
       obj.name = 'fibo'
       obj.value = n
       obj.run()
       return obj.result

另外一种解决方案是不修改脚本，使用规则指定需要修改的属性。例如，下面的规则指定模块 ``fibo`` 中的函数 ``fib`` 中变量 ``obj`` 的所有属性都进行重命名::

  $ pyarmor env push rft:attr_rules "fibo::fib:obj.*"

配置新规则之后，需要重新构建工程::

  $ pyarmor build --rft

函数参数名称不存在
------------------

如果错误提示是参数名称不存在，那么可以直接禁用重命名参数::

  $ pyarmor env set rft:argument_mode 0

或者也可以仅重命名 posonly 参数和 vararg 和 kwarg 参数::

  $ pyarmor env set rft:argument_mode 1

这样可以简化配置，但是大部分参数可能没有被重命名

另外一种方式是仅仅禁用某一个函数重命名参数，例如在脚本 `fibo.py` 中，有如下的代码块:

.. code-block:: python

   def show(rlist, n, delta=2):
       print('fibo', n, 'is', rlist)
       return n + delta

   if __name__ == '__main__':
       ...
       kwarg = {'n': n, 'delta': 3}
       show(result, **kwarg)

调用函数 `show` 的时候使用了参数 `kwarg` ，而字典的键值重构之后不会改变，而函数的参数名称都进行了重命名，所以运行重构后的脚本会导致出现参数不存在错误

使用下面的命令配置函数 `show` 的参数不能进行重命名::

  $ pyarmor env set rft:argument_mode 3
  $ pyarmor env push rft:exclude_funcs fibo::show

配置修改之后，需要重新构建脚本::

  $ pyarmor build --rft

高级自动重构
------------

高级重构策略是优先重命名工程中所有函数，类和方法，对于无法正确处理的属性，需要人工增加规则

这种方式基本能重命名自己写的脚本里面的所有名称，但是一般不会完全自动修正，通常需要人工增加规则

在一个新的目录下面建立新工程::

  cd /path/to/project/
  mkdir myrft
  cd myrft
  pyarmor init -e ../main.py -m ../*.py -p ../pkg1

首先对工程进行重构，生成无法处理的属性数据，存放在工程的工作目录中::

  pyarmor build --rft

然后应用高级自动重构::

  pyarmor build --autofix 3

这个命令会读取上次重构过程时候生成的有问题的属性数据，并根据这些数据生成新的重构规则

再次重构工程，应用这些新生成的重构规则::

  pyarmor build --rft

运行重构脚本，看是否重构成功::

  python dist/main.py

如果不可以的话，就需要参考上面的章节人工添加重构规则

Freethreading Python 支持
=========================

Pyarmor 9 所有加密脚本都可以使用 Free-threading Python 运行

Pyarmor 虽然还不能使用 Free-threading Python 运行，但是生成的加密脚本却可以

只需要在运行环境使用安装支持 Free-threading 的运行包 :term:`pyarmor.mini` 即可

对于 :term:`ECC` 脚本来说，需要使用 :option:`--ecc-nogil` 生成专用的脚本::

  pyarmor build --ecc-nogil -O dist-nogil

直接使用 :option:`--ecc` 使用的脚本无法被 Free-threading Python 运行

安全性优先的加密策略
====================

加密命令推荐使用::

    pyarmor obf --rft -xxx foo.py
    pyarmor build --ecc-rft

其次使用::

    pyarmor obf --rft -xx foo.py
    pyarmor build --vmc-rft

对安全性有要求一般不建议单独使用 :term:`MINI` 脚本

性能优先的加密策略
==================

加密命令推荐使用::

    pyarmor obf --rft -x foo.py
    pyarmor build --mini-rft

其次使用::

    pyarmor obf --rft -xxx foo.py
    pyarmor build --ecc-rft

最后使用::

    pyarmor obf --rft -xx foo.py
    pyarmor build --vmc-rft

关于反调试
==========

Pyarmor 是混淆脚本的工具，并不具备反调试和防止内存拷贝等功能

Pyarmor 使用不可逆加密来保证脚本不会被恢复

使用 :term:`RFT` 和 :term:`ECC` 的组合加密脚本，即便用户修改 CPython 的源代码，自己编译 Python 解释器去执行加密脚本，也不可能得到原来的脚本

但是 Pyarmor 本身不提供运行时刻的内存保护，以及反调试的功能，运行时刻的数据无法进行直接的保护

如果你发布的是 `PyInstaller`_ 打包的可执行文件，也就是说，Python 的解释器是你自己提供的（PyInstaller 会生成一个内置的解释器），那么，可以使用很多保护可执行文件和动态库的工具进行保护

如果你发布的是一个包，也就是说，Python 解释器是外部的，这从原理上来说，是很难实现反调试功能的

目前 Pyarmor 提供的支持的方式是把加密脚本转换成为扩展模块对应的 C 源代码

用户可以结合任何保护 C 的第三方工具来实现反调试相关的功能

使用 pyarmor.cli.buildext 可以生成加密脚本对应的扩展模块 C 代码::

  python -m pyarmor.cli.buildext dist/foo.py

查看所有的用法::

  python -m pyarmor.cli.buildext -h


.. _PyInstaller: https://pyinstaller.org/en/stable/usage.html
