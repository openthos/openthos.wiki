### Android AOSP镜像使用速度较快的x86_64的原生模拟器运行指南

* AOSP原生编译环境中运行方式

在AOSP源码repo中编译完x86_64架构的系统镜像后，使用x86_64架构的模拟器运行:
```
emulator
```
---
* 打包的x86_64原生模拟器运行方式

1. 先从服务器把Android 8的emulator包下载到本地；为方便开发人员使用，已把需要的部分打包好，并写好执行的脚本方便调用，包地址：http://192.168.0.180/dl/sdk/emulator_oreo.tar.gz
2. 同步并编译Android 8源码，将在out子目录中生成需要的img；
3. 解压下载的emulator_oreo.tar.gz，将新编译生成的out/target/product/emu_x86_64/system-qemu.img和out/target/product/emu_x86_64/system/build.prop替换解压目录对应位置的文件。
4. 运行模拟器
```
./run_emulator.sh
```
