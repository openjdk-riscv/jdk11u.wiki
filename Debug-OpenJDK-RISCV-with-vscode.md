

## 使用VScode对openjdk-riscv进行调试

#### 背景：

当前 PLCT 实验室 OpenJDK 小队正在进行 OpenJDK 向 RISC-V 32G 的移植工作，为了方便，以下我们将 RISC-V 32G 版本的OpenJDK 简称为 openjdk-riscv。下面我们主要介绍两种方式对运行在 QEMU 模拟器中的 openjdk-riscv 进行调试，1. 使用GDB进行远程调试，2. 使用 VScode 工具进行远程开发及调试。



#### 1. 使用GDB进行远程调试

使用GDB进行远程调试，这种方式使用 GDB 远程调试模式对运行在 QEMU 上的  openjdk-riscv 进行调试，方法比较简单，推荐在使用 vscode 工具进行远程调试之前都先尝试使用 GDB 进行远程调试。

https://github.com/openjdk-riscv/jdk11u/wiki/Debug-with-GDB-in-QEMU-user-mode



#### 2.使用`VScode`工具进行远程开发及调试：

##### 介绍：

VSCode（全称：Visual Studio Code）是一款由微软开发且跨平台的免费源代码编辑器。关于如何安装 VScode ，我们只需要从官方下载然后进行正常的点击安装即可。安装文档也可以参考：[VScode 安装](https://www.runoob.com/w3cnote/vscode-tutorial.html) ，下面我们主要介绍使用 VScode 工具进行远程开发及调试，通过 VScode 的远程开发模式打开位于远程机器上的项目，相当于 VScode 运行在远程的机器上，我们执行的相关调试也都运行在远程机器上。使用 VScode 远程开发模式，我们需要进行下面几步操作：

##### 步骤如下：
##### 1. 为Vscode 安装远程开发插件（安装remote-ssh插件）

![image-20211205234733762](https://user-images.githubusercontent.com/16839929/144754706-9c6ac535-2104-4437-90ac-122d73b7d790.png)

##### 2. 为remote-ssh 配置远程连接IP，端口，用户名，密码等信息（这里没有设置，因为使用的ssh秘钥登录）

![image-20211206000123804](https://user-images.githubusercontent.com/16839929/144754737-13f3f89d-cf37-4432-9dab-e61ca0671e1f.png)

![image-20211205235801587](https://user-images.githubusercontent.com/16839929/144754758-6d4b30f1-9fbd-49eb-8eee-670f99d28850.png)

##### 3. 打开远程服务上的openjdk-riscv项目

![image-20211206000533664](https://user-images.githubusercontent.com/16839929/144754796-410f04d8-be4a-459d-b99d-607967ff7a0d.png)

![image-20211206000841338](https://user-images.githubusercontent.com/16839929/144754810-cb993ae9-e8bc-4208-8357-9a331df3d582.png)

成功打开远程机器上的项目后如下：

![image-20211206001149227](https://user-images.githubusercontent.com/16839929/144754826-30309603-ff0d-45d8-b0aa-28a923d23d98.png)

##### 4. 为远程项目安装C/C++插件，便于使用GDB调试（安装方式同安装remote-ssh插件）。

![image](https://user-images.githubusercontent.com/16839929/133021402-a15b9e88-f774-4e3d-b4d6-f01158b82a29.png)
##### 5. 为远程项目添加GDB调试配置

![image-20211206001638187](https://user-images.githubusercontent.com/16839929/144754865-22e0f4b0-b96d-49b7-b436-65b33afe671f.png)



GDB 调试配置内容如下：

```
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "(gdb) Launch",
            "type": "cppdbg",
            "request": "launch",
            "miDebuggerServerAddress": "localhost:33334", // GDB地址信息
            "program": "/usr/local/plct/jdk11u/build/linux-riscv32-normal-core-slowdebug/jdk/bin/java", //调试程序入口
            "args": ["-version"], // GDB参数
            "stopAtEntry": false,
            "cwd": "/usr/local/plct/jdk11u",  //源码位置
            "environment": [],
            "externalConsole": false,
            // 动态库路径
            "additionalSOLibSearchPath": "/usr/local/plct/jdk11u/build/linux-riscv32-normal-core-slowdebug/jdk/lib:/usr/local/plct/jdk11u/build/linux-riscv32-normal-core-slowdebug/jdk/lib/jli:/usr/local/plct/jdk11u/build/linux-riscv32-normal-core-slowdebug/jdk/lib/server",
            "MIMode": "gdb",
            "miDebuggerPath": "/usr/local/plct/riscv32/bin/riscv32-unknown-linux-gnu-gdb", //重点 GDB位置,需要使用riscv32-unknown-linux-gnu-gdb版本的GDB
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        }
    ]
}
```

##### 6. 在QEMU上以GDB调试模式启动openjdk-riscv

例如调试`java -version`，首先进入到构建好的JDK镜像的`bin`目录下，然后在后台使用QEMU执行`java -version`，如下

```
/path/to/qemu/bin/qemu-riscv32 -L /path/to/riscv32/sysroot -g 33334 ./java -version &
```

##### 7. 在QEMU上启动openjdk后，即可使用`vscode`的调试功能

##### 效果如下:

示例1，调试 main.c

![image](https://user-images.githubusercontent.com/16839929/132441814-b3d87b02-11aa-4a05-8a27-5f587107dafd.png)



示例2，调试 bytecodes.cpp

1.启动 debug，并切换到第二个执行线程
<img width="1356" alt="image-20210908181333463" src="https://user-images.githubusercontent.com/16839929/132493718-6b3a4c53-ebc7-4cfd-94e9-da759e699e95.png">

2.进行 bytecodes.cpp 调试
<img width="1358" alt="image-20210908181517388" src="https://user-images.githubusercontent.com/16839929/132493780-09cb6e7f-da72-4e0e-8477-214ec26f2ea2.png">



##### 注意：切换进程如果不能鼠标左键点击左边进程栏的进程进行切换时，可以在命令行下输入命令`-exec t 2`进行切换。

