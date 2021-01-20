## Milestones

### 阶段一：实现RV64G的移植并upstream

来自华为的[毕昇JDK](https://gitee.com/openeuler/bishengjdk-11/tree/risc-v/)已经完成的RV64后端的移植，也可以访问github上的[镜像地址](https://github.com/isrc-cas/bishengjdk-11-mirror)。

### 阶段二：实现RV32G的移植

#### 构建编译环境：OpenJDK交叉编译、RISC-V工具链、仿真器

主线版本已经为ZERO增加了RV64的支持：[Add RISC-V support to Zero](https://bugs.openjdk.java.net/browse/JDK-8199138)，RV64的环境构建及编译可以参考：[【Java on RISC-V】交叉编译一个OpenJDK15（ZERO for RISCV）](https://zhuanlan.zhihu.com/p/265628548)

#### 为OpenJDK11增加RV32G支持

这一步需要修改make的构建脚本，除此之外由于kernel的[elf-em.h](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/elf-em.h)中`#define EM_RISCV	243`并没有区分32和64位，相比于RV64G需要在`src/hotspot/os/linux/os_linux.cpp`中增加`LP64_ONLY(ELFCLASS64) NOT_LP64(ELFCLASS32)`

#### Hotspot的移植

- 新增目录：在hotspot文件夹下的cpu文件夹中添加了值`riscv32`，并在os_cpu文件夹下添加`linux_riscv32`

- 汇编器、解释器的实现：主要解决的问题为堆栈设计、分支指令、原子比较交换，包括一些基本库移植工作，用来启用完整JDK的构建和基本功能
  - 汇编器和宏汇编器的实现
  - 解释器，包括“模板解释器”（官方版在用）和“C++解释器”（官方版不在用）
  - 禁用C1、C2编译器，构建时只编译解释器

- C1、C2的实现：其中与平台相关的移植工作重点在于指令分配、目标处理器的体系结构描述文件（AD文件）以及执行模式与上下文切换部分
  - 计划先实现C2端口的基本更改
  - 修复剩余问题和改善性能的一些额外的C2和runtime/GC的修改
- 剩余的一些其他需要修改的文件

#### 最终整合

- 性能测试
- 稳定/后期集成错误修复
- 验证所有变更
