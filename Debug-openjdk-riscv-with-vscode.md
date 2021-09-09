#### 背景：

目前使用gdb调试，稍微麻烦了一些。如何使用IDE（clion，vscode，netbeans等）进行跨平台调试，主要涉及在IDE机器上是否存在相应版本的gdb，远程机器上使用的是rv32版本的gdb启动。如果两端版本不一致，数据通信协议解析不了（已测试）



#### 使用原生gdb调试教程：

https://github.com/openjdk-riscv/jdk11u/wiki/Debug-with-GDB-in-QEMU-user-mode



#### 使用vscode调试：

##### 步骤如下：

1.首先进入到构建好的JDK镜像的`bin`目录下，然后在后台使用QEMU执行`java -version`，如下

```
/path/to/qemu/bin/qemu-riscv32 -L /path/to/riscv32/sysroot -g 33334 ./java -version &
```

2.在vscode中配置debug选项，进行debug，gdb调试配置如下：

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
            "miDebuggerServerAddress": "localhost:33334",
            "program": "<path-to-jdk-src>/build/linux-riscv32-normal-core-slowdebug/jdk/bin/java",
            "args": ["-version"],
            "stopAtEntry": false,
            "cwd": "<path-to-jdk-src>",
            "environment": [],
            "externalConsole": false,
            "additionalSOLibSearchPath": "<path-to-jdk-src>/build/linux-riscv32-normal-core-slowdebug/jdk/lib:<path-to-jdk-src>/build/linux-riscv32-normal-core-slowdebug/jdk/lib/jli:<path-to-jdk-src>/build/linux-riscv32-normal-core-slowdebug/jdk/lib/server",
            "MIMode": "gdb",
            "miDebuggerPath": "<path-to-toolchain-riscv32>/bin/riscv32-unknown-linux-gnu-gdb",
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

##### 效果如下:

目前进展，可以在linux vscode进行调试。效果如下：

1.启动debug，并调试main.c

![image](https://user-images.githubusercontent.com/16839929/132441814-b3d87b02-11aa-4a05-8a27-5f587107dafd.png)



调试bytecodes.cpp

1.启动debug，并切换到第二个执行线程
<img width="1356" alt="image-20210908181333463" src="https://user-images.githubusercontent.com/16839929/132493718-6b3a4c53-ebc7-4cfd-94e9-da759e699e95.png">

2.进行bytecodes.cpp调试
<img width="1358" alt="image-20210908181517388" src="https://user-images.githubusercontent.com/16839929/132493780-09cb6e7f-da72-4e0e-8477-214ec26f2ea2.png">

