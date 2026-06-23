---
title: "镜像站使用方法-以下载Qt源码为例"
description: "以 Qt 为例，对通过镜像站下载软件进行说明。"
date: 2026-06-18T06:42:20+08:00
image: 'anneef-swan-10219943.jpg'

categories:
    - Software
tags:
    - 笔记

slug: 012a7855ffe22f6d7a88ec37b253a4dfef2cc6cf9d4d4d69ca9a9dd08e95b266

math: true
comments: false
draft: false

weight: 1       # You can add weight to some posts to override the default sorting (date descending)

build:
    list: always    # Change to "never" to hide the page from the list
---

# 镜像站使用方法-以下载Qt源码为例

## 前言

这是从另一个项目拉过来的镜像站下载的例子，以Qt为例，简单讲了怎么完成Qt源码的下载。

注：这篇文章有一定的时间了，所以操作步骤或者界面可能都已经有所化简。

## 官方下载
既然要编译 Qt，那么第一步就是要搞到Qt的源码。Qt源码可以去[Qt官网][1]找，也可以去国内镜像站找。
![Qt下载](offical-page-of-qt.png)

但是在Qt官网下载需要登录/注册Qt账户，就是下面这个界面：
![Qt账户](qt-register.png)

所以显得有些麻烦，建议还是去国内镜像站下载，而且因为是国内镜像站，所以还会有网速加成<font color=#993300>（不过之后Qt登录还是需要Qt账号，所以还是建议去注册一个）</font>。总之登录之后再下载的话是这样：
![Thanks for downloading Qt](qt-downloading.png)
它会先下载一个类似下载器的东西，然后通过这个下载器来下载Qt本体。所以这里重点还是讲镜像站下载。

这里推荐几个我常用的镜像站：
1. 科大镜像站：https://mirrors.ustc.edu.cn/
2. 清华镜像站：https://mirrors.tuna.tsinghua.edu.cn/
2. 阿里镜像站：https://developer.aliyun.com/packageSearch

其他还有网易源、华为源、重大、电科源等等。各大高校一般都有自己的镜像站，能够使用自己学校的镜像站下载的话，速度应该是最快的。

## 镜像站使用
这里以科大镜像站为例，先讲一下镜像站的使用方法。

### 下载系统镜像
> 创建镜像站点通常是由于网络带宽限制、封锁或是其他原因，导致无法实现对主站点的正常访问。这时通过将主站点的信息资源移植转移到相对容易访问的本地服务器，以提高用户的访问效率。常见于内部网、校园网或是其他有较大存储设备的服务器。通过镜像站点，也可以实现多目标多线程的快速下载。例如Get Smart和Get Right正是使用了这种高级的多线程下载技术。像站点是通过主服务器增加转移存储地址来实现信息的异地备份。通常一个镜像会定期访问主网站，以更新其内容。镜像也有分一级、二级等等。二级镜像是指那些通过访问一级镜像网站来更新内容的网站，通常更新速度不如一级镜像，但不会给主网站增加负担。
> 以上引自[百度百科][2](这个索引怎么这么长！！！！！！)

总之就是，从国内镜像站下载对计算机来说也是少了一道出国的手续，能够使得我们访问需要的东西更快更方便更稳定。

现在一般大型的镜像站都有很多开源软件的镜像备份，比如大部分的Linux系统、很多主流的开源软件（像是GNU系列软件、vim、kde、kubernetes等等），因为都是开源软件，所以这里不会提供 Windows 系统或者 MacOS的下载，因为这俩都是闭源的，随便提供下载链接说不定会引上官司吧 (*^_^*)。

首先我们进入科大镜像站：
![USTC镜像站](mirror.ustc_01.png)

可以看到有个 `获取安装镜像` 的按钮，那个按钮为我们提供了几种常用的 Linux 系统的直接下载链接，点击了之后是这个样子：
![USTC镜像站-获取镜像链接](mirror.ustc_02.png)

然后就可以在下拉框里面选择需要的操作系统和发行版版本。选好之后点击<button>获取ISO</button>就会跳转到另一个网页，然后开始下载。顺带提一下，这里的ISO是CD光盘的一种格式，所以我们下载之后还需要制作系统盘等等操作才能装到电脑上（当然如果是虚拟机直接用就行了）。

当系统或者软件安装之后，有可能需要我们自行去下系统的包（比如Ubuntu上面的Python）和软件的一些插件（像是Python的pip等）（，这时候它们默认都是直接连接到他们国外的服务器的，如果直接下载的话，进度会很慢，但如果国内镜像站点里面有对应的软件源就好办了。
> 软件源定义：
> 软件源是Linux系统免费的应用程序安装仓库，很多的应用软件都会这收录到这个仓库里面，按类型分则有：
> 
> - 软件仓库：各类软件的二进制包和源代码
> - ISO仓库：发行版的ISO文件
> 软件源可以是网络服务器，是光盘，甚至是硬盘上的一个目录。
> 以上引自 [deepin wiki][3]

上面那个截图右上角有一个help的链接，点击之后就可以进入到USTC的软件源帮助界面，同时点击下面这个位置也可以：
![USTC镜像站-镜像源配置](mirror.ustc_03.png)

点击之后我们就跳转到了 `USTC Mirror Help` 帮助页面，在左边点击选择我们需要的系统或者软件就好，然后网页右边部分会自动显示出配置软件源需要的配置流程：
![USTC镜像站-帮助页面-详细](mirror.ustc-help.png)

这里也提供了之前提到的Qt下载器的下载页面：
![USTC镜像站-帮助页面-Qt](mirror.ustc-help-qt.png)

其他镜像站的使用方式也和科大源大同小异，大家有兴趣可以自己去探索新的玩法和使用方法。下面我们继续讲Qt的下载。

### 下载 Qt
上面是一些主流软件的下载方式，下面介绍一下其他没有出现在下拉框里面的软件下载（像是Qt、Manjaro系统等都没有出现在里面），这里我以Qt为例，之后就不再介绍了。
![USTC镜像站-qtpriject](mirror.ustc-download-qt.png)

我们点击进入 `qtproject`，然后就会进入一个目录：
![USTC镜像站-qtpriject-dir](mirror.ustc-archive-qt.png)

接着我们继续点击，进入目录：http://mirrors.ustc.edu.cn/qtproject/archive/qt/5.12/5.12.11/
然后可以看到几个目录和文件：
![USTC镜像站-qtpriject-release](mirror.ustc_qt-archive-version.png)
其中上面两个目录里面一个是Qt整体的源码，一个是Qt各个子模块的源码。
下面三个文件分别是 Linux、MacOS、Windows下面的Qt安装包。
中间还有一个txt文件，里面是Qt各个安装包的md5校验码，用来验证下载的安装包有没有被篡改用的。

我们是做Qt嵌入式开发，需要先在桌面 Linux 上面编译好了软件再传输到嵌入式平台上面运行，所以我们需要下载`qt-opensource-linux-x64-5.12.11.run `，我们也需要下载Qt的源码，用来编译Qt在嵌入式平台上运行需要的各种依赖项（运行库），所以也需要下载 `single/ ` 目录下面的 `qt-everywhere-src-5.12.11.tar.xz`，下载之后在 Linux 系统下面解压。就可以得到 Qt 的源码了。

> 这里也可以用 其他的下载工具进行下载，我使用的是 `Free Download Manager`，一般能比浏览器下载快几分钟。

### 解压 Qt
解压命令：
```shell
$ tar -xvf ./qt-everywhere-src-5.12.11.tar.xz -C /path
```
`tar` 是linux 里面的一个解压命令，具体使用方法可以自行百度，里面的 `-C /path` 是将文件解压到指定路径（path）。

[1]:https://www.qt.io/zh-cn/
[2]:https://baike.baidu.com/item/%E9%95%9C%E5%83%8F%E7%BD%91%E7%AB%99/184890#:~:text=%E2%80%9C%E9%95%9C%E5%83%8F%E7%BD%91%E7%AB%99%E2%80%9D%EF%BC%88%E8%8B%B1%E6%96%87%3AMirror%20sites,%EF%BC%89%EF%BC%8C%E5%8F%88%E8%AF%91%E4%BD%9C%E2%80%9C%E2%80%9C%E9%95%9C%E5%83%8F%E7%AB%99%E7%82%B9%E2%80%9D%20%EF%BC%8C%E4%BA%A6%E5%8D%B3%E6%8A%8A%E4%B8%80%E4%B8%AA%E4%BA%92%E8%81%94%E7%BD%91%E4%B8%8A%E7%9A%84%E7%BD%91%E7%AB%99%E6%95%B0%E6%8D%AE%E2%80%9C%E6%8B%B7%E8%B4%9D%E2%80%9D%E5%88%B0%E6%9C%AC%E5%9C%B0%E6%9C%8D%E5%8A%A1%E5%99%A8%EF%BC%8C%E5%B9%B6%E4%BF%9D%E6%8C%81%E6%9C%AC%E5%9C%B0%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%95%B0%E6%8D%AE%E7%9A%84%E5%90%8C%E6%AD%A5%E6%9B%B4%E6%96%B0%EF%BC%8C%E5%9B%A0%E6%AD%A4%E4%B9%9F%E7%A7%B0%E4%B8%BA%E2%80%9C%E5%A4%8D%E5%88%B6%E7%BD%91%E7%BB%9C%E7%AB%99%E7%82%B9%E2%80%9D%20%E3%80%82
[3]:https://wiki.deepin.org/wiki/%E8%BD%AF%E4%BB%B6%E6%BA%90

> Photo by [AnNeef](https://pixabay.com/zh/users/anneef-3840743/) on [pexels](https://www.pexels.com)
