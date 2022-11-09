# 第一次上电

## 连接计算机

连接 Type C 线， 一端电脑一端开发板

查看设备是否已经正确识别：

在 Windows 下可以打开设备管理器来查看

在 Linux 下可以通过 `ls /dev/ttyUSB*` 或者 `ls /dev/ttyACM*` 来查看， 如果没有可以 `ls /dev` 来找找，具体的设备名跟串口芯片和驱动有关

如果没有发现设备， 需要确认有没有装驱动以及接触是否良好

上电后， 如果是新出厂的开发板， 会在“叮”的一声之后显示摄像头画面（仅限StickV），需要通过接下来的编程让它改变。

## 检查固件版本

使用串口终端打开串口，然后复位，看输出的版本信息，与[github](https://github.com/sipeed/MaixPy/releases) 或者 [master 分支](http://dl.sipeed.com/MAIX/MaixPy/release/master/) 的固件版本对比，根据当前版本情况考虑升级到最新版本

比如：

