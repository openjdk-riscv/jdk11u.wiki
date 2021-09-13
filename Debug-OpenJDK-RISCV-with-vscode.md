

## 使用vscode对openjdk-riscv进行调试

### 背景：

目前使用GDB调试，稍微麻烦了一些。如何使用IDE（clion，vscode，netbeans 等）进行跨平台调试，主要涉及开发工具IDE所在的机器上是否存在相应版本的GDB，远程机器上使用的是rv32版本的GDB启动。如果两端版本不一致，数据通信协议解析不了（已测试）



### 使用原生GDB调试教程：

https://github.com/openjdk-riscv/jdk11u/wiki/Debug-with-GDB-in-QEMU-user-mode



### 使用`vscode remote-ssh`进行开发及调试：

#### 介绍：

openjdk-riscv需要使用QEMU进行启动，并需要rv32相关的工具链，考虑到本地机器性能方面，我们选择将项目放在远程服务器，通过使用本地的`vscode`的`remote-ssh`功能，在远程服务器上进行开发编译及调试。

#### 步骤如下：
##### 1. 安装remote-ssh插件
![image](https://user-images.githubusercontent.com/16839929/133031595-6d1a1d02-548c-4e28-96d8-8ad85f26c0ee.png)
##### 2. 为remote-ssh 配置远程连接IP，端口，用户名，密码等信息（这里没有设置，因为使用的ssh秘钥登录）
![image](https://user-images.githubusercontent.com/16839929/133030575-7081499a-f6af-43fd-b08d-08d28bd7772a.png)
##### 3. 打开远程服务上的openjdk项目
![image](https://user-images.githubusercontent.com/16839929/133021054-d574eae0-4010-452b-9a78-64cf80f593a3.png)
##### 4. 为远程项目安装C/C++插件，便于使用GDB调试
![image](https://user-images.githubusercontent.com/16839929/133021402-a15b9e88-f774-4e3d-b4d6-f01158b82a29.png)
##### 5. 为远程项目添加GDB调试配置项（lunch.json），内容如下：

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

##### 6. 在QEMU上以GDB调试模式启动openjdk

例如调试`java -version`，首先进入到构建好的JDK镜像的`bin`目录下，然后在后台使用QEMU执行`java -version`，启动一个openjdk进行，如下

```
/path/to/qemu/bin/qemu-riscv32 -L /path/to/riscv32/sysroot -g 33334 ./java -version &
```

##### 7. 在QEMU上启动openjdk后，即可使用`vscode`的调试功能
调试方法：F5或者点击左侧debug图标，根据需要进行单步调试或者切换线程调试。

切换线程：切换进程如果不能鼠标左键点击左边进程栏的进程进行切换时，可以在命令行下输入命令`-exec t 2`进行切换。

##### 效果如下:

示例1，调试 main.c

![image](https://user-images.githubusercontent.com/16839929/132441814-b3d87b02-11aa-4a05-8a27-5f587107dafd.png)



示例2，调试 bytecodes.cpp

1.启动 debug，并切换到第二个执行线程
<img width="1356" alt="image-20210908181333463" src="https://user-images.githubusercontent.com/16839929/132493718-6b3a4c53-ebc7-4cfd-94e9-da759e699e95.png">

2.进行 bytecodes.cpp 调试
<img width="1358" alt="image-20210908181517388" src="https://user-images.githubusercontent.com/16839929/132493780-09cb6e7f-da72-4e0e-8477-214ec26f2ea2.png">

