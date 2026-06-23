---
title: "双系统共用蓝牙设备"
description: "本文是本人在 Windows 和 Linux 下设置 Master 3S 的操作记录，简单介绍了在 Windows 和 Linux 双系统下使用同一蓝牙设备时需要进行的设置。"
date: 2026-06-18T06:23:23+08:00
image: 'frankyfromgermany-grey-crowned-cranes-540657_640.jpg'

categories:
    - Server
tags:
    - Linux
    - Windows
    - 记录

slug: pair-bt-for-dual-boot-computer

math: true
comments: false
draft: false

weight: 1       # You can add weight to some posts to override the default sorting (date descending)

build:
    list: always    # Change to "never" to hide the page from the list
---

参考资料：
1. Arch Linux Wiki——蓝牙：https://wiki.archlinux.org.cn/title/Bluetooth#Dual_boot_pairing

**注意：**
1. 本文中涉及到一些操作细节没有描述，文件修改操作前请先进行备份；
2. 本文中修改文件的操作均发生在Linux下，若修改出错后无法连接蓝牙设备，可以重新配对或从备份恢复；
3. 时间充裕或有兴趣的情况下，可以先看看参考资料，了解自己的操作意味着什么。

# 基本流程

蓝牙设备可以连接多台设备的原因：
- 蓝牙设备通过 MAC 地址标识对方：如 PC 在连接后就通过设备 MAC 标识鼠标、键盘、手机等，同时会使用 key 确保连接、通信过程中的安全性。

了解这个信息后，我们需要做的就明确了：确保设备在 Window 和 Linux 下的 MAC 和 key 信息一致即可。
具体操作流程如下：
1. 在 Linux 下配对蓝牙设备，配对完成后获取设备 MAC；
2. 在 Windows 下配对蓝牙设备；
3. 在 Windows 下使用 PSTools 获取蓝牙设备信息（包括 MAC 及各种注册表值）；
4. 重启回到 Linux 设备；
5. 在 Linux 下修改设备数据；
6. 修改完成后重启蓝牙服务 `systemctl restart bluetooth`。

下面举例说明。

# 罗技 Master3S
##  Linux 配对鼠标
鼠标配对后可以从图形界面或者命令行获取 MAC：
![MX Master3S蓝牙连接后状态 ](master3s-in-linux.png)
或者连接完成后使用 bluetooth：
```sh
▶ bluetoothctl      
[NEW] Media /org/bluez/hci0 
Agent registered
[CHG] Controller 28:0C:50:9B:B0:C6 Pairable: yes # 28:0C:50:9B:B0:C6 是 Linux 上蓝牙适配器 MAC,一般来说 Windows 下也是这个
[MX Master 3S]> devices Paired # 查看 配对的设备
Device DA:61:ED:C5:41:31 MX Master 3S # DA:61:ED:C5:41:31 MX Master 3S 的 MAC
```

## Windows 操作
1. 使用 Windows 连接鼠标；
2. 安装 PSTools（链接密钥的注册表项只能由 SYSTEM 帐户访问，而该帐户无法登录，但可以通过PSTools操作，获取方式：[微软官方 Windows Sysinternals 网站上的 PsExec 工具](docs.microsoft.com/en-us/sysinternals/downloads/psexec)）；
3. 以管理员身份运行 powershell 或 cmd，用 PSTools 打开注册表：
```sh
\path\to\PsExec64.exe -s -i regedit.exe
```
4. 注册表编辑器中导航到注册表项 `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\BTHPORT\Parameters\Keys`
该项中存储蓝牙适配器及其连接的设备的信息（以 MAC 地址命名）。
**注意：罗技 Master 3S 每次用同一个 槽位（即同一个灯指示的位置） 配对PC时，MAC 都会增加（这也是一种避免配对新电脑后，和旧电脑冲突的操作），如现在Windows下 MAC 应该是 `DA:61:ED:C5:41:32`**

6.  可以右键单击适配器表项导出 reg文件（文本文件），可以从中复制密钥。
7.  至此 Windows下操作完成，关闭 Windows。

## 修改 Linux 鼠标蓝牙信息
本节参考资料：
1. Arch Linux Wiki——蓝牙（该部分详细说明各种设备的配置文件应如何进行修改）：https://wiki.archlinux.org.cn/title/Bluetooth#Preparing_Bluetooth_5.1_Keys

1. 备份原本鼠标数据：
```sh
[root@atri dark]# cd /var/lib/bluetooth/28\:0C\:50\:9B\:B0\:C6/
attributes         cache/             DA:61:ED:C5:41:31/ settings           
[root@atri dark]# cd /var/lib/bluetooth/28\:0C\:50\:9B\:B0\:C6/DA\:61\:ED\:C5\:41\:31/
[root@atri DA:61:ED:C5:41:31]# cp info info.bak 
[root@atri DA:61:ED:C5:41:31]# ls
attributes  info  info.bak
```

2. 修改 info 文件，需要修改的地方已经有 `#` 注释（不同蓝牙设备info文件可能不同）：
```txt
[root@ATRI DA:61:ED:C5:41:2F]# cat info 
[General]
[IdentityResolvingKey]
Key=FF3126BD06F7E9195328CAA23DBB7822 # IRK

[PeripheralLongTermKey]
Key=C8C5C45A15847284356651AA0E279366 # LTK 的内容
[SlaveLongTermKey]
Key=C8C5C45A15847284356651AA0E279366 # LTK 的内容
```

3. Windows 中查看 配对信息时提到过，Master 3S MAC 已经发生变化，所以还要修改 MAC，使其与Windows下一致（DA:61:ED:C5:41:32），Linux中修改目录名称即可：
```sh
[root@atri 28:0C:50:9B:B0:C6]# mv 
attributes         cache/             DA:61:ED:C5:41:31/ settings           
[root@atri 28:0C:50:9B:B0:C6]# mv DA\:61\:ED\:C5\:41\:31/ DA\:61\:ED\:C5\:41\:32/
```

4. 重启蓝牙服务
```sh
systemctl restart bluetooth
```

重启后鼠标应该能自动连上，如果没有连上，可以再检查一下修改过程是否有误。

保险起见，可以切回 windows 查看连接是否正常。

> Photo by [FrankyFromGermany](https://pixabay.com/zh/users/frankyfromgermany-64960/) on [pixbay](https://pixabay.com)
