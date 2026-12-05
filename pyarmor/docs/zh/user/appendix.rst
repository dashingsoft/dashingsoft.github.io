======
 附录
======

Pyarmor 9 相关的包
==================

.. glossary::

   pyarmor
       实现 Pyarmor 所有功能的命令行工具

   pyarmor_mini
       Python 扩展模块，由 Pyarmor 开发组预编译，并发布在包 :term:`pyarmor.mini` 中

   pyarmor.cli
       Python 包，用来创建 :term:`pyarmor` ，由 Pyarmor 开发组发布

   pyarmor.mini
       Python 包，提供运行加密脚本需要的预编译扩展模块，由 Pyarmor 开发组发布在 PyPI 上面

加密脚本示例
============

- 原始脚本 :file:`foo.py`

.. code:: python

   import sys

   data = 'abcxyz'

   def hello(msg):
       print('hello world')
       print(msg)

   def sum2(a, b):
       return a + b

   def main(msg):
       a = 2
       b = 6
       hello(msg)
       print('%s + %s = %d' % (a, b, sum2(a, b)))

   if __name__ == '__main__':
       main('pass: %s' % data)

- :term:`MINI` 迷你型脚本

.. code:: python

   # Pyarmor MINI 1, requires: pyarmor_mini >= 1.0
   from pyarmor.mini.pyarmor_mini import __pyarmor__
   __pyarmor__(__name__, b'xxxx')


- :term:`VMC` 虚拟型脚本

.. code:: python

   # Pyarmor VMC 1, requires: pyarmor_mini >= 3.0
   from pyarmor.mini.pyarmor_mini import __pyarmor__
   __pyarmor__(__name__, b'xxxx', 2)

- :term:`ECC` 嵌入型脚本

.. code:: python

   # Pyarmor ECC 1, requires: pyarmor_mini >= 3.0
   from pyarmor.mini.pyarmor_mini import __pyarmor__
   __pyarmor__(__name__, b'xxxx', 3)

- :term:`RFT` 重构型脚本

.. code:: python

   import sys as pyarmor__35
   pyarmor__325 = 'abcxyz'

   def pyarmor__4146(pyarmor__12):
       print('hello world')
       print(pyarmor__12)

   def pyarmor__51637(pyarmor__214, pyarmor__488):
       return pyarmor__214 + pyarmor__488

   def pyarmor__2063(pyarmor__12):
       pyarmor__214 = 2
       pyarmor__488 = 6
       pyarmor__4146(pyarmor__12)
       print('%s + %s = %d' % (pyarmor__214, pyarmor__488, pyarmor__51637(pyarmor__214, pyarmor__488)))
   if __name__ == '__main__':
       pyarmor__2063('pass: %s' % pyarmor__325)
