# USB摄像头配置

这里我们使用 USB 免驱工业摄像头，获取图像数据。（在上述步骤我们已经开启了树莓派的摄像头权限）

## 1、设备接入

在插入USB摄像头前后都在命令窗口输入`lsusb`以便于观察是否有设备接入。

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/28f169f9-1430-45d9-b29a-9084dade50ba)

可以看到摄像头已经接入。

## 2、测试

树莓派自带多个 USB 口，我们可以外接 USB 摄像头。如果驱动支持，默认会在系统的 dev 下，直接拟出来设备(video0、video1…).树莓派 opencv可以直接这个 video0 数据，进行视频显示、处理、录制保存等功能(程序运行过程中，因为程序锁定了video1...)虚拟视频设备，拔插摄像头后，这个序列号可能会改变，比如默认的 video0，会变成 video1) 。

在插入USB摄像头前后都在命令窗口输入`ls /dev/video*`

![image](https://github.com/Edison-L1/build-raspi/assets/134476334/a173db99-b70a-4d18-9f47-4b54e9c792e2)

可以看到我们的摄像头设备为video0和video1。

