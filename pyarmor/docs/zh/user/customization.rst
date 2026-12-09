============
 定制和扩展
============

这部分内容适用于对 Python 和 Pyarmor 都有深入了解的用户

自定义插件
==========

过滤混淆字符串
==============

VMC/ECC 专用选项
================

这部分选项控制那些类型 ast 结点进行转换，主要用于

- 解决脚本中特殊用法导致生成加密脚本的时候出现错误
- 提升加密脚本的性能

常用的选项

- return_mode
- untouched_nodes

RFT 重构规则详解
================

任何 RFT 重构过程中的问题都可以通过定义一条规则解决

自定义扩展模块模版
==================

目前 Pyarmor 支持的方式是把加密脚本转换成为扩展模块对应的 C 源代码

使用 pyarmor.cli.buildext 可以生成加密脚本对应的扩展模块 C 代码::

  python -m pyarmor.cli.buildext dist/foo.py

  python -m pyarmor.cli.buildext -R dist/

用户可以结合任何保护 C 的第三方工具来实现凡调试相关的功能
