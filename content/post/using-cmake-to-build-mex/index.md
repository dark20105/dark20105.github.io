---
title: "使用 CMake 编译 matlab mex 文件"
description: 
date: 2026-06-20T17:24:57+08:00
image: 

categories:
    - Matlab
tags:
    - matlab

slug: 4688c588c2ee3ac78aec4dca2ed2ccdd17c6421a986ed14b8fbd27e9fddcd8dc

math: true
comments: false
draft: false

weight: 1       # You can add weight to some posts to override the default sorting (date descending)

build:
    list: always    # Change to "never" to hide the page from the list
---

## 概述

本文介绍如何设置 matlab mex 依赖环境，并提供了一个示例工程/模板，可以在这里找到：
- 工程 [mex-cmake](https://github.com/pumpkin-rice/mex-cmake)

系统环境如下：
- System: Windows 10 专业版(22H2)
- matlab: '24.1.0.2537033 (R2024a)'
- C/C++开发环境: msys2
- mex C/C++ mingw64: mingw64-8.1.0


## MATLAB MEX 编译器路径设置

开始之前：
查阅页面 [Supported and Compatible Compilers - Windows](https://ww2.mathworks.cn/support/requirements/supported-compilers.html)，选择并安装合适编译器。

Microsoft Visual C++ 安装后会自动设置环境变量，在运行 mex 时，MATLAB 会自动读取这些变量，故 MSVC 安装后无需其他设置（所以这篇文章可能更适合使用 Linux 或 msys 的人）。
> 也有说 MSVC 需要先于 MATLAB 安装，mex 才能正常识别的资料，不过我觉得这个是不正常的情况：
> - MATLAB 不可能只在安装时读取环境变量，后面使用时不再读取（如果是这种情况的话，MinGW不是直接G？）；
> - MSVC 环境变量是由微软定义的，这个应该是 MATLAB 读取对应的数值，无需MATLAB自行设置。
>
>  关于这种情况是否真实，我没有实际操作过，需要自行判断——我相信大部分人都是先安装 MATLAB，再因为 mex 安装的 MSVC。


### MinGW64 配置

MinGW64 安装（解压）后不会自动设置环境变量，所以需要手动设置，不过过程也比较简单。

参考资料：
- I already have MinGW on my computer. How do I configure it to work with MATLAB?：https://ww2.mathworks.cn/matlabcentral/answers/313298-i-already-have-mingw-on-my-computer-how-do-i-configure-it-to-work-with-matlab

上面的资料里面也提供了通过 `setenv('MW_MINGW64_LOC',folder)` 设置临时变量的方法，这里不作介绍。

设置永久变量的主要步骤如下：
1. 进入 MinGW 安装目录，检查版本号是否正确（可有可无实际上）；
2. 设置 Windows 环境变量 `MW_MINGW64_LOC`（好想2017b开始，MATLAB 自带 `configuremingw` 来配置 MinGW 位置）：
MEX 使用 `MW_MINGW64_LOC` 来获取 MinGW 安装位置，并根据这个位置调用 gcc 等编译器：
![设置环境变量](path.png)

在系统变量中添加 `MW_MINGW64_LOC` 即可，变量值为 MinGW 安装位置，比如我这里解压放在下图中所示位置，则变量值为`F:\Software\mingw64-8.1.0`：
![MinGW 安装位置](position-of-mingw.png)
环境变量的值一定是 bin、lib 这一堆文件夹所在的位置。

3. 使用 mex 验证：
![command mex](matlab-cmd-mex.png)
出现 `MEX 配置为使用 'MinGW64 Compiler (C)' 以进行 C 语言编译。` 即表示环境变量设置成功，点击下面的 `mex -setup C++` 或者 `mex -setup FORTRAN` 设置 mex 需要编译的文件类型

## CMake 集成 MATLAB

本节参考资料：
- 高效集成 MATLAB：使用 CMake FindMatlab 编译 Engine 与 MEX 文件：https://runebook.dev/zh/docs/cmake/module/findmatlab

CMake 已经集成 Matlab 模块需要的基本功能，大部分情况下只需要使用 CMake 内部接口调用即可，可用接口如下：
- FindMatlab: https://cmake.org/cmake/help/latest/module/FindMatlab.html。

可用的 CMakeLists.txt 示例如下：
```cmake
cmake_minimum_required(VERSION 3.10)

# project(mex_modules)

# 设置编译好的 mex 文件存放位置
set(LIBRARY_OUTPUT_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/lib)
set(ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/lib)
# set(RUNTIME_OUTPUT_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/bin)

set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH})

add_subdirectory(pica-drive)

# 寻找 matlab mex 依赖，CMake 会自动寻找
find_package( Matlab COMPONENTS MX_LIBRARY )

if (Matlab_FOUND)
    # 配置正确，开始编译流程
    message(STATUS "MATLAB root directory found: ${Matlab_ROOT_DIR}.")

    matlab_add_mex(
        NAME mex_picadrive_bldc_foc
        MODULE
        mex_bldc_foc.cc # cpp 文件
        LINK_TO ${ARCHIVE_OUTPUT_DIRECTORY}/libpicadrive.a # 依赖库
    )

    set_target_properties(mex_picadrive_bldc_foc
        PROPERTIES
        COMPILE_FLAGS "-fvisibility=default"
        ARCHIVE_OUTPUT_DIRECTORY "${ARCHIVE_OUTPUT_DIRECTORY}"
        LIBRARY_OUTPUT_DIRECTORY "${ARCHIVE_OUTPUT_DIRECTORY}"
        RUNTIME_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}
    )

    target_include_directories(mex_picadrive_bldc_foc
        PRIVATE
            pica-drive/include
            pica-drive/src
    )

    message(STATUS "Mex file can be found in ${CMAKE_SOURCE_DIR}/bin")

else ()
    # 配置错误
    message(WARNING "MATLAB root directory not found. Failed to build MATLAB bindings.")
    set(BUILD_MATLAB_BINDINGS OFF)
endif ()
```

完成之后编译规则与普通 CMake 工程相同。

## 后记

另外 CMake 好像可以用于单元测试的样子，目前还没有研究：
- matlab_add_unit_test: https://cmake.org/cmake/help/latest/module/FindMatlab.html#command:matlab_add_unit_test
