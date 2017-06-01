# openthos虚拟机测试配置
## openthos for vmware
1. 选择openthos for vmware的分支，repo sync更新代码并编译；

2. VMware机器设置中，Display选项，勾选“Accelerate 3D graphic”; 

3. 运行
- 对于编译生成的ISO镜像，在机器设置中，CD/DVD选项， “Use ISO image”中载入该ISO镜像;<br>
  启动VMware选择CD/DVD启动之；

- 对于编译生成的IMG镜像，需先将之dd到U盘；<br>
  VMware机器设置中，选择“Options“ --> "Advanced"， 勾选"Boot with EFI instead of BIOS";（如没有该选项，可编辑虚拟机文件vmx，加入一行：firmware = "efi" ）<br>
  把dd完成的U盘连接至VMware，启动之;     

注: 若vmware出现“No 3D graphic ...” 错误，可编辑虚拟机文件vmx，加入一行： mks.gl.allowBlacklistedDrivers = "TRUE" 。

---
## openthos for qemu
1. 同步代码编译
<br>编译生成iso: make iso_img
<br>编译生成img: make oto_img

2. 运行ISO镜像，启动至桌面进行各项测试
```
  qemu-system-x86_64 -enable-kvm -m 2G -serial stdio -cdrom android_x86_64.iso
```

3. 运行IMG镜像
<br>1) 下载Qemu的EFI bios文件[OVMF-X64](https://sourceforge.net/projects/edk2/files/OVMF/)
<br>2) 解压出Qemu EFI bios文件OVMF.fd ， 并运行Qemu，启动至桌面进行各项测试
```
qemu-system-x86_64 -enable-kvm -bios OVMF.fd -m 2G -serial stdio -hda android_x86_64_oto.img
```
  





