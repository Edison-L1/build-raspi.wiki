# 树莓派VNC分辨率，修改无效的解决方案

**通过`sudo raspi-config`修改分辨率，重启以后，连接VNC分辨率没有变化的话，用下面的方法**

> 进入当前目录

`cd ~`
 
> 创建Scripts

`mkdir Scripts`

`cd Scripts`
 
> 创建脚本

`sudo nano vncserver.sh`

> 构建自启动的脚本 

#!/bin/sh

vncserver -geometry 1080x720 :1

`sudo chmod 777 vncserver.sh`
 
`sudo nano /etc/rc.local`


<b>exit 0 前新增</b>

`su pi -c "exec /home/pi/Scripts/vncserver.sh"`

**重启树莓派，用vnc连接 ip:1 , 注意IP地址的后面加":1"**

<b>如果鼠标变成了 X ， 可以用指令</b>

`lxappearance`