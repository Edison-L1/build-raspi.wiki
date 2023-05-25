# 安装pytorch环境

## 1、配置国内源
科大镜像网址：[http://mirrors.ustc.edu.cn/help/raspbian.html](https://xie.infoq.cn/link?target=http%3A%2F%2Fmirrors.ustc.edu.cn%2Fhelp%2Fraspbian.html)

在命令窗口输入`sudo nano /etc/apt/sources.list`命令

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/2a6dcaa7-8d32-449c-b72d-6e8a96b97c99)

编辑文件

`deb https://mirrors.ustc.edu.cn/debian/ bullseye main contrib non-free`

`# deb-src http://mirrors.ustc.edu.cn/debian bullseye main contrib non-free`

`deb https://mirrors.ustc.edu.cn/debian/ bullseye-updates main contrib non-free`

`# deb-src http://mirrors.ustc.edu.cn/debian bullseye-updates main contrib non-free`

`deb https://mirrors.ustc.edu.cn/debian-security bullseye-security main contrib non-free`

`# deb-src http://mirrors.ustc.edu.cn/debian-security/ bullseye-security main non-free contrib`

编辑完文件后更新软件索引。

`sudo apt-get update`

`sudo apt-get upgrade`

## 2、上传whl文件

whl文件下载链接：[https://github.com/Qengineering/PyTorch-Raspberry-Pi-64-OS](https://xie.infoq.cn/link?target=https%3A%2F%2Fgithub.com%2FQengineering%2FPyTorch-Raspberry-Pi-64-OS)

在命令窗口输入`python3`命令查看当前python版本

将我们提前下载好的 whl 文件上传到树莓派中。我这里是通过 VNC 软件上传的，你也可以通过其他你熟悉的方式上传。

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/c259bea1-d269-43fd-9f42-1e878bb09866)

## 3、开始安装

依次在命令窗口输入以下命令

`sudo apt-get install python3-pip libopenblas-dev libopenmpi-dev libomp-dev`

`sudo -H pip3 install --upgrade setuptools`

`sudo -H pip3 install Cython`

`cd Downloads/`

`sudo -H pip3 install torch-1.11.0a0+gitbc2c6ed-cp39-cp39-linux_aarch64.whl`

`sudo -H pip3 install torchvision-0.12.0a0+9b5a3fe-cp39-cp39-linux_aarch64.whl`

等待完成后在命令窗口输入依次输入

`python3`

`import torch as tr`

`tr.__version__`

`print(tr.rand	(5,3))`

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/7dcee6cb-f1d2-4739-a4e1-8ef9951e39b4)

这样pytorch就算安装成功。
