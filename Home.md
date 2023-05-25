# 一、树莓派安装镜像
## 1、在官网上下载镜像烧录软件并安装。
官网：[https://www.raspberrypi.com/software/](https://www.raspberrypi.com/software/)

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/ad56dfa9-c8c6-4a9a-8f89-11631baa21e3)

## 2、打开软件选择操作系统
![image](https://github.com/Edison-L1/build-raspi/assets/134476334/707565ce-cde9-4056-87af-04480ec700ac)
![image](https://github.com/Edison-L1/build-raspi/assets/134476334/c4349197-6453-42b1-b68a-2e9b1fde0207)
![image](https://github.com/Edison-L1/build-raspi/assets/134476334/1a8b1ba6-cbd8-41e2-987d-8361b8ece9bc)

**这里我们选择64位系统。**

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/cded8c12-c14e-4a8e-a4d8-25c01eb94b7b)

**选择好镜像之后选择相应的SD卡，点击烧录即可。（SD卡要格式化）**

## 注意：这里我们要通过高级设置开启SSH及配置无线连接
* 点击右下角设置

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/c573d1a8-9f76-4813-9b6b-264ec5f1662b)

* 开启SSH服务

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/2db2aa7c-ede3-40e8-b040-0a937d24fe91)

* 设置用户名以及密码

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/90e48786-e407-4479-a66a-f4db268ae687)

**这里用默认用户名：pi**

**默认密码：raspberry**

* 配置wifi（方便查询树莓派ip）

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/12598c0b-4f70-432b-82f6-13d19a57ed42)

# 二、配置好树莓派连接上位机

## 1、下载相关软件并安装

putty官网：[https://www.putty.be/](https://www.putty.be/)

vncviewer官网：[https://www.realvnc.com/en/connect/download/viewer/](https://www.realvnc.com/en/connect/download/viewer/)

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/163434b2-ae41-4f6c-894c-5c57470cc994)

## 2、获取树莓派的ip地址

**这里我们可以打开wifi路由器的官网来查询ip地址。**

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/cf525f8f-cc82-43e8-9a5e-0c3f9d61d5fc)

## 3、打开命令窗口

**打开 _putty_ ，输入我们获取的ip地址后点击 _open_ 。**

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/59dce891-6aa0-473f-933d-9052107a60c5)

**输入默认的用户名和密码。**

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/8f123f69-02ce-452f-bdee-97a16ce7d438)

**在命令行下，输入`sudo raspi-config`，打开树莓派配置界面**

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/8a275f1c-10b1-456c-8ba9-4e39d2c5dee0)

**在 _Interfacing Options_ 里，设置使能 _VNC_ ，建议顺便把 _Camera_ 和 _SSH_ 也都使能，修改完以后，按 _tab_ 键退出选项，选择 _back_ 按钮返回。**

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/788a6a11-d2e9-4031-97d5-6d74d8cd070b)

**在 _Display Options_ 里，_VNC Resolution_ 选 _1280*720_ ，不能选第一个，否则远程桌面会黑屏。**

## 4、登录远程桌面

**打开 _vncviewer_ ，输入账号密码就可以在Windows下登录树莓派的桌面。**

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/183a3f00-caf7-4329-a177-c67562099416)

