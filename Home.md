# OpenJDK-RISCV
**Welcome to openjdk-riscv wiki**

这是一个正在进行的项目，旨在为OpenJDK开发RISC-V后端。
- BishengJDK 团队在11月16日开源了他们 RV64G 后端。BishengJDK 是基于 OpenJDK 的Arm64优化定制项目，由华为工程师维护，目前开源托管在 openEuler 项目下。

  官方仓库: https://gitee.com/openeuler/bishengjdk-11/tree/risc-v

  也可以访问github上的镜像: https://github.com/isrc-cas/bishengjdk-11-mirror

- 此repo主要致力于RV32G的移植工作，并且为OpenJDK for RISC-V的upstream以及QEMU/实机测试提供支持。

供参考：[RISC-V ISA规范](https://riscv.org/specifications/)，以及[RISC-V标准ABI](https://github.com/riscv/riscv-elf-psabi-doc/)。

## 入门

- [交叉编译RV32G的OpenJDK11(ZERO)](https://zhuanlan.zhihu.com/p/344502147)
- [编译JDK所需额外库的安装脚本](External-Libraries)

## 项目管理

- [路线图](Project-Roadmap)
- [测试状态](Testing-Status)

## 社区活动

- 参加我们每两周一次的开发人员[Zoom Meeting](https://github.com/cnrv/RISCV-East-Asia-Biweekly-Sync)（与东亚时区RISCV双周会合并在一起）

## 相关资源

- 知乎-“Java on RISC-V” 专栏：https://www.zhihu.com/column/c_1287750038518161408
- bilibili-PLCT实验室OpenJDK相关公开报告：https://space.bilibili.com/296494084/video?keyword=openjdk