[中文]()|[English]()

<img src="https://static-cdn.m5stack.com/resource/docs/products/core/m5stickv/m5stickv_01.webp" alt="m5stickv" width="200" height="200"><img src="https://static-cdn.m5stack.com/resource/docs/products/unit/unitv/unitv_01.webp" alt="unitv" width="200" height="200"><img src="https://static-cdn.m5stack.com/resource/docs/products/unit/unitv_ov7740/unitv_ov7740_01.webp" alt="unitv_ov7740" width="200" height="200">

# 关于 StickV/UnitV

M5Stick-V是一款搭载Kendryte K210的AIOT（AI + IOT）摄像头,集成双核64位RISC-V CPU和最先进的神经网络处理器边缘计算片上系统（SoC）

M5stickV AI 摄像头具备机器视觉能力,配备OmniVision OV7740图像传感器,采用OmniPixel®3-HS技术,提供相比同类最佳的低光灵敏度,支持多种视觉识别能力的它（ 如实时获取被检测目标的大小与坐标 • 实时获取被检测目标的种类）,并且能够在低功耗情况下进行卷积神经网络计算,因此M5StickV会是一个很好的零门槛机器视觉嵌入式解决方案,支持MicroPython开发环境,这使得你在使用M5stick-V上进行项目开发时,程序代码将会更加精简.

UNIT-V是一款搭载Kendryte K210的AI视觉处理摄像头单元,集成双核64位RISC-V CPU和最先进的神经网络处理器边缘计算片上系统.UNIT-V AI摄像头体积非常小巧,适合嵌入到各种设备当中,具备机器视觉处理能力,支持多种图像识别能力（ 如实时获取被检测目标的大小与坐标 • 实时获取被检测目标的种类）,并且能够在低功耗情况下进行卷积神经网络计算,因此UNIT-V会是一个很好的零门槛机器视觉嵌入式解决方案.它支持MicroPython开发环境,这使得你在使用UNIT-V上进行项目开发时,程序代码将会更加精简.搭载OV2640/OV7740 200万像素图像传感器,是机器视觉项目的理想选择.机身配备两个可编程按键,正面有一颗RGB LED指示灯,方便进行状态显示.底部提供一个兼容HY2.0*4P接口和一个TYPE-C接口,可以与主控设备进行连接.支持TF卡扩展内存,相关素材及模型文件调用使用更方便.

# 关于 MaixPy

[MaixPy](https://wiki.sipeed.com/soft/maixpy/zh/index.html) 是将 [Micropython](http://micropython.org/) 移植到 [K210](https://canaan-creative.com/product/kendryteai)（一款 64 位双核带硬件 FPU、卷积加速器、FFT、Sha256 的 RISC-V CPU ） 的一个项目； [MaixPy](https://wiki.sipeed.com/soft/maixpy/zh/index.html) 不但支持 MCU 常规操作， 还集成了硬件加速的 AI 机器视觉和麦克风阵列相关的算法。相应的高达 1TOPS 算力核心模块却不到￥50， 凭借着快速开发和较低成本与其较小的体积很适合 AIOT 领域智能应用

> MicroPython 是基于 Python3 的语法做的一款解析器，包含了 Python3 的大多数基础语法， 主要运行在性能和内存有限的嵌入式芯片上。（注意 Micropython 不包含 Python3 的所有语法）

MaixPy 让我们在 K210 上编程更加简单快捷， 我们也将源代码开源在 github [点我跳转](https://github.com/sipeed/MaixPy) 上

使用 MaixPy 可以做很多有趣的事情， 具体可以 [看这里](https://wiki.sipeed.com/soft/maixpy/zh/what_maix_do.html)

# 简洁的代码实例

比如我们需要扫描 I2C 总线上的设备，不需要复杂的开发环境和工程，只需要通过串口发送如下代码即可实现：

```python
from machine import I2C                          # 导入内置库

i2c = I2C(I2C.I2C0, freq=100000, scl=28, sda=29) # 定义一个I2C对象， 使用I2C0, 频率100kHz，SCL引脚是IO28, SDA 引脚是IO29
devices = i2c.scan()                             # 调用函数扫描设备
print(devices)                                   # 打印设备
```

同样，我们需要实现一个呼吸灯，只需要如下代码：

> board_info 与板卡相关，不同板卡配置不同，使用前需要[手动配置](https://wiki.sipeed.com/soft/maixpy/zh/api_reference/builtin_py/board_info.html)。

```python
from machine import Timer,PWM
from board import board_info
import time

tim = Timer(Timer.TIMER0, Timer.CHANNEL0, mode=Timer.MODE_PWM)
ch = PWM(tim, freq=500000, duty=50, pin=board_info.LED_G)
duty=0
dir = True
while True:
    if dir:
        duty += 10
    else:
        duty -= 10
    if duty>100:
        duty = 100
        dir = False
    elif duty<0:
        duty = 0
        dir = True
    time.sleep(0.05)
    ch.duty(duty)
```

实时拍照：

```python
import sensor
import image
import lcd

lcd.init()
sensor.reset()
sensor.set_pixformat(sensor.RGB565)
sensor.set_framesize(sensor.QVGA)
sensor.run(1)
while True:
    img=sensor.snapshot()
    lcd.display(img)
```

AI 物体检测:

```python
import KPU as kpu
import sensor

sensor.reset()
sensor.set_pixformat(sensor.RGB565)
sensor.set_framesize(sensor.QVGA)
sensor.set_windowing((224, 224))

model = kpu.load("/sd/mobilenet.kmodel")  # load model
while(True):
    img = sensor.snapshot()               # take picture by camera
    out = kpu.forward(task, img)[:]       # inference, get one-hot output
    print(max(out))                       # print max probability object ID
```

> 注意：在运行代码前请仔细阅读本文档！

# MaixPy 源码

`MaixPy` 源码是指 运行在 `K210` 上的 `Micropython` 语法解析器， 使用 `C语言` 编写， 源码托管在 [github](https://github.com/sipeed/MaixPy), 如果只是想使用 MaixPy，不需要了解源码， 但是也欢迎给 `MaixPy` 项目一个 `star` ;

如果想参与开发 MaixPy 的内置功能，可以下载进行开发，欢迎大家提交 `PR`

本项目主要由 ©[Sipeed](https://www.sipeed.com/) Co.,Ltd. 维护， 并接受来自开源社区的贡献， 具体贡献这见[贡献者列表](https://github.com/sipeed/MaixPy/graphs/contributors)

涉及 ©[M5Stack](https://m5stack.com/) 产品的设备，均由 ©[M5Stack](https://m5stack.com/) 提供技术支持

# 反馈

关于本文档或者功能或者源码方面的问题，也欢迎提交issue:

[反馈](https://github.com/m5stack/M5-StickV-UnitV/issues)

# 交流

有问题尽量到上面的反馈地址提交 `issue`，方便留下记录，其他人也可以查阅，提交前搜索一下是否有人提过相同问题
