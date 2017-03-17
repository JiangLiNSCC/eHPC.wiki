代码位于tests 文件夹中 ： 
*  old-simple-tests.py 是之前写的简单的测试代码，已弃用。
*  client6.py , 项目的简单的Python 版本的客户端，可以用于 其他项目中，可能需要针对应用背景进行些修改，
*  basetest.py 及 test_*.py , 单元测试的文件

## Client6 

定义了封装API 调用和简单处理返回结果的Python 客户端 newtAPIClient 。
6 表示兼容 PY2 和 PY3 .
在实际用于其他项目时需要进行合理的配置和修改。
logger.conf 是LOGGER 配置文件。


## Tests

basetest.py 是封装的测试基类，需要在这里指定测试的配置文件的路径，配置文件参考tests/test.conf.example ， 在其中指定 测试的URL , 账号， 密码 ， 和 machine 。

test_* 是各模块的单元测试。 某些测试在移植后可能需要略微修改 。

测试也是兼容了PY2 和 PY3 .

* 测试所有模块 ： python -m unnittest discover
* 测试某个模块 ： python -m unnittest test_auth ， 可以一次多指定几个。 

完整的测试因为需要判断一个作业完全跑完，系统状态比较好时完成一次所有模块的测试需要37S 左右， 如果任务排队时间比较长则无法预计。

