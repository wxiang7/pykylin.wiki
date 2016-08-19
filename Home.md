Welcome to the pykylin wiki!

作为一个使用kylin和caravel的用户使用过程中遇到以下问题，跟大家分享一下：


1、caravel中一些使用panads绘制图表的函数，取key是严格区分大小写的。
   @wxiang7 后来**已经修复了**，不然会报bug的。

2、**安装caravel之后再安装pykylin**

因为pykylin的requests==2.8.1 & python-dateutil==2.4.2 与caravel安装的依赖版本不一样，不是这两个版本的module的话，在caravel中测试kylin数据源test connection时候会报错。
