# OpenJDK-RISCV
**Welcome to openjdk-riscv wiki**

这是一个正在进行的项目，旨在为OpenJDK开发RISC-V后端，核心是RV64G/RV32G后端的移植、测试以及Upstream。

- RV64G后端

BishengJDK 团队在11月16日开源了RV64G后端，托管在 openEuler 项目下，主要由华为的工程师在维护。目前，BishengJDK 已经完成了RV64G的模版解释器和C1/C2的支持，正在进行B扩展和V扩展的支持。

  [BishengJDK官方仓库](https://gitee.com/openeuler/bishengjdk-11/tree/risc-v)    [BishengJDK github镜像](https://github.com/isrc-cas/bishengjdk-11-mirror)

- RV32G后端

本repo将负责项目中RV32G的移植。
RV32G的移植，基于OpenJDK的jdk-11.0.9-ga tag（commit 4611607d73fcce33bbaf282dde5406970a460293）。
移植进行中的代码在rv32g-dev分支上进行提交。

- 测试与Upstream

本项目还将为OpenJDK提供RISC-V后端（RV64G/RV32G）的QEMU/实机测试提供支持和Upstream。

测试用例库：https://github.com/openjdk-riscv/testcase-jdk11u-rv32g

## 入门

- [交叉编译RV32G的OpenJDK11(ZERO)](Build-OpenJDK11(zero-VM)-for-RV32G)
- [编译JDK所需额外库的安装脚本](External-Libraries)
- [编译配置简介](Configure-Guide)
- [使用QEMU用户模式执行Java二进制文件及调试](Run-or-debug-with-QEMU-user-mode)
- [使用GDB在QEMU用户模式中进行远程调试](Debug-with-GDB-in-QEMU-user-mode)
- [使用vscode对OpenJDK-RISCV进行调试](Debug-openjdk-riscv-with-vscode)
- [编译RV32G（OpenJDK 11）的hsdis](https://zhuanlan.zhihu.com/p/393535725)

## 项目管理

- [路线图](Project-Roadmap)
- [测试状态](Testing-Status)
- [使用SPECjvm2008进行基准测试](SPECjvm2008-Benchmark)

## 技术文章
  - [32位下lui/auipc和addi结合加载立即数时的补值问题](https://zhuanlan.zhihu.com/p/374235855)
  - [RV32I控制转移指令的偏移量计算问题](https://zhuanlan.zhihu.com/p/377200438)
  - [OpenJDK for RISC-V移植过程中的bytecode问题](https://zhuanlan.zhihu.com/p/436539175)

## 社区活动

- 参加我们每两周一次的开发人员[Zoom Meeting](https://github.com/cnrv/RISCV-East-Asia-Biweekly-Sync)（与东亚时区RISCV双周会合并在一起）

## 相关资源

1. [RISC-V ISA规范](https://riscv.org/specifications/)
2. [RISC-V标准ABI](https://github.com/riscv/riscv-elf-psabi-doc/)
3. [知乎-“Java on RISC-V” 专栏](https://www.zhihu.com/column/c_1287750038518161408)
4. [bilibili-PLCT实验室OpenJDK相关公开报告](https://space.bilibili.com/296494084/video?keyword=openjdk)