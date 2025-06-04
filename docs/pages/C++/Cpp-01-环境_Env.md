# 1. C++ 环境配置

## 1. MinGW & Clion

1. 安装好 [Clion🔗](https://www.jetbrains.com/clion/)
2. 在 Clion 设置菜单`Toolchains`
3. Environment 下面选择 MinGW，可以点击右上角的 download 直接进入 MinGW 下载页面

    <img src='../images/install.png' alt='' width=600>

4. 在线安装 MinGW(Minimalist GNU for Windows)
   1. 从网站中下载 [MinGW🔗](http://mingw-w64.org/doku.php/download/mingw-builds) 安装包

        <img src='../images/MinGW.png' alt='' width=600>

   2. 这个是在线安装的安装包，根据设备选择架构，i686 表示 32 位，x86_64 是 64 位架构，要记住安装目录

        <img src='../images/MinGW_install.png' alt='' width=600>

   3. 在 Clion 设置选择 MinGW 的安装路径即可
   4. 查看已安装的版本`gcc -v`

5. 网络不好时可以选择离线安装
   1. [下载地址🔗](https://sourceforge.net/projects/mingw-w64/files/mingw-w64/)
   2. 下载界面往下拉，根据系统选择版本，Windows 建议 x86_64-posix-seh

        <img src='../images/mingw_download.png' alt=''>

   3. 解压下载的压缩文件即可
6. 根据自己的安装路径配置环境变量，在系统变量中的 path 中添加 mingw 的路径，最好重启一下使环境变量生效
   <img src='../images/Cpp-01-path.png' alt='' width=600>

7. 在命令行中输入`gcc -v`, 显示出 gcc 版本表示安装成功
   <img src='../images/Cpp-01-gcc-v.png' alt='' width=600>

## 2. VSCode 配置

1. 安装 C/C++ 插件

    <img src='../images/c++plug.png' alt=''>

2. 配置方法，这里以 C++为例，C 的配置方法相同，只不过生成的配置文件略有区别，`注意文件路径中不要使用中文，不然会出现找不到文件的错误`
   1. 先创建一个测试的 cpp 文件，比如

        ```cpp
        #include <iostream>
        using namespace std;

        int main()
        {
            cout << "hello" << endl;
            return 0;
        }
        ```

   2. 按 `f5` 依次选择环境 `C++(GDB/LLDB)`，选择配置 `g++.exe`，系统就会自动生成配置和编译文件，然后就可以开始调试了

        <img src='../images/c_vscode.gif' alt='' width=800>

   3. Debug 出现相对路径文件无法读取的问题时，需要修改 launch.json 文件，将`"cwd"`后面的路径修改成`"${fileDirname}"`, 即

        ```json
        "cwd": "${fileDirname}",
        ```

3. 也有不用配置的方法，可以直接运行 c++程序，但是不能调试

    > 下载安装插件 `C/C++ Compile Run`，只需安装下面的插件即可，`f6` 直接运行

    <img src='../images/C++CompileRun.png' alt=''>

    > 如果使用多种语言的话，推荐 `Code Runner` 插件

    <img src='../images/coderunner.png' alt=''>

## 3. Windows 下命令行编译

1. 编译成。o 文件

    ```bash
    g++ -c test.cpp
    ```

2. 编译成 exe 执行文件

    ```bash
    # 不命名的话会生成 a.exe
    g++ test.cpp -o test
    ```

## 4. 编译分析

### 4.1. ldd

### 4.2. nm

### 4.3. grof

### 4.4. makefile

1. make.conf 通过脚本判断系统

    ```bash
    OSTYPE := $(shell uname -r)     # 必须用 shell 的形式，不能直接用 uname
    ISKY := $(findstring ky, $(OSTYPE))     # 判断字符串中是否包含 ky
    ISARM := $(findstring aarch64,$(OSTYPE))    # 判断字符串中是否包含 aarch64

    ifeq ($(ISKY), ky)
        ifeq ($(ISARM), aarch64)
            OSINFO = "OS type is kylin_arm"
            # 相应系统操作
        else
            OSINFO = "OS type is kylin_x86"
            # 相应系统操作
        endif
    else
        ifeq ($(ISARM),aarch64)
            OSINFO =  "OS type is rocky_arm"
            # 相应系统操作
        else
            OSINFO = "OS type is rocky_x86"
            # 相应系统操作
        endif
    endif

    all:
        @echo $(OSINFO)
    ```

## 5. 参考文档

- [C/C++中关于静态链接库 (.a)、动态链接库（.so）的编译与使用](https://blog.csdn.net/qq_27825451/article/details/105700361)
