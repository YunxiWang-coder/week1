# Week1 实验报告
**GitHub仓库链接**
https://github.com/YunxiWang-coder/week1

## 1. 实验任务

本次实验主要完成以下任务：

**任务 1：安装双系统**
+ Ubuntu 安装完成截图
+ Windows + Ubuntu 双系统启动菜单截图
+ Ubuntu 桌面截图

**任务 2：VSCode 的安装与配置**
+ C++ 插件安装
+ 在 VSCode 中运行 C++ 的 Hello World


---

## 2. 实现过程

### 2.1 任务一步骤说明

实验过程主要包括以下步骤：

1. 第一步：  
   下载Ubuntu镜像文件
   [下载链接](https://mirrors.tuna.tsinghua.edu.cn/ubuntu-releases/20.04/ubuntu-20.04.6-desktop-amd64.iso)

2. 第二步：  
   制作Ubuntu启动盘，使用win32diskImager工具对U盘进行写入操作，写入过程结束后在windows系统下只能看到efi这一个文件,如下图所示
   ![写入结果](../imgs/写入结果.png)
3. 第三步：  
   + 首先确定电脑磁盘分区类型（GPT和MBR）
    ![步骤图](../imgs/step.png)
  
   + 之后在windows界面提前把磁盘空间预留好，要求必须是空闲的，预留不少于50G的空间
    ![示意图](../imgs/8.png)
4. 第四步：  
   + 保持U盘插入电脑的状态，重启电脑，在开机指示灯亮起时连续按F2键，进入BIOS界面。进入BIOS界面之后，首先确定启动盘对应的选项设置为“<打开>”，然后摁“F10”保存并退出
   + 退出后按F12进入选择启动设备界面（如下图所示），选择启动盘对应的选项，进入到ubuntu安装程序中
   ![10](../imgs/10.png)
   进入成功后会弹出如下窗口:
   ![3](../imgs/3.jpg)
5. 第五步：
   安装Ubuntu，进行磁盘分区，其中引导分区留500MB，交换空间留10G，剩余所有留给/根挂载点分区
6. 第六步：
   完成Ubuntu安装
   **界面展示**
   > Ubuntu安装完成截图

   ![1](../imgs/1.png)
   > Windows+Ubuntu双系统启动菜单

   ![3](../imgs/3.jpg)
   > Ubuntu桌面截图
   ![2](../imgs/2.png)

   
   

---

### 2.2 任务二步骤说明
1. 第一步：
   在Ubuntu中打开浏览器搜索VS code官网，往下找到 **Linux** 板块, 写着：`x64 · .deb · Debian, Ubuntu`，点击下载安装包
   [VS code官网链接](https://code.visualstudio.com/download)
2. 第二步：
   下载完成后在安装包所在文件夹右键打开终端，在终端中依次运行下面两行代码
   ```
   sudo dpkg -i code_*.deb
   sudo apt --fix-broken install
   ```

   执行完之后，输入：
   ```
   code --version
   ```
   
   如果出现版本版本号则代表安装成功
   ![code](../imgs/6.png)
3. 第三步：
   打开VS code，`Ctrl + Shift + X` 打开扩展面板，搜：`C/C++ Extension Pack` 安装C++插件
   >拓展面板

   ![7](../imgs/7.png)
   >安装C++插件

   ![5](../imgs/5.png)
4. 第四步：
   在VS code中运行C++的`Hello World`,如下图所示
   >新建文件夹并在VS code中打开，在文件夹内新建文件`hello.cpp`,并输入代码
   >保存，然后右键 → 在终端打开，编译运行,输出 `Hello World`

   ![4](../imgs/4.png)




---

## 3. 遇到的问题与解决方法

### 问题1：进入BIOS面板后找不到usb选项

- **原因分析**：  
  可能是操作步骤有误，或实验环境配置存在问题。

- **尝试过程**：  
  先检查操作步骤是否正确，再确认实验环境配置。

- **解决方案**：  
  在面板中选择右下角 `More Settings` → `Security`，把 `Secure Boot` 改成 `Disabled`，F10 保存重启。如果找不到`Secure Boot`或者选项为灰色,先设置用户密码和硬盘密码，再下拉寻找

### 问题2：再次开机时看不到windows选项直接进Ubuntu系统
- **原因分析**
  文件配置出问题
- **尝试过程**
  在 Ubuntu 终端里输入下方代码，回车打开,修改配置文件
```
  sudo nano /etc/default/grub
```
- **解决方案**
  打开文本编译器后，方向键移动光标，修改下面三行：
```
GRUB_DEFAULT=0
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=10
```

2. 保存退出：
   - `Ctrl + O` 保存，回车确认文件名
   - `Ctrl + X` 退出 nano
3. 最后执行下方代码·，让改动生效：

```
sudo update-grub
```
执行完重启，GRUB 菜单就会出现，同时列出 Ubuntu 和 Windows。





---

## 4. 总结与心得
### 知识点总结

1. **前期准备**

- 启动盘：用win32diskImager工具制作 Ubuntu 启动盘，优先选择 ISO 原版镜像，注意分区格式（GPT/MBR 要和主板模式匹配，UEFI 启动对应 GPT）。
- 磁盘规划：Windows 下提前压缩卷，留出空白未分配空间给 Ubuntu，**不要新建分区**，交给 Ubuntu 安装程序自动分区或手动分区（/ 根分区、swap 交换分区、/boot 引导分区）。
- 风险要点：操作磁盘分区有丢数据风险，必须提前备份重要文件。

2. **BIOS/UEFI 设置**

- 开机进入 BIOS，关闭安全启动`Secure Boot`，否则 Ubuntu 驱动、显卡容易异常；
- 启动顺序调整：U 盘启动盘放在第一位；

3. **Ubuntu 安装与分区**

- 安装类型：选择 “其他选项” 手动分区
- 分区参考：
  - `/boot`：引导分区，存放 GRUB 引导；
  - `/`（根目录）：系统主分区，所有系统文件；
  - `swap`：交换分区，相当于虚拟内存；
  - `/home`：用户数据分区，重装系统时可以保留个人文件。
- 引导安装位置：引导器 GRUB 安装到整块硬盘，不是某个分区，这样开机弹出 GRUB 菜单才能选择 Windows 或 Ubuntu。

4. **GRUB 引导（最常见故障点）**

  **GRUB 是双系统的开机引导管理器**
- 故障：装好之后直接进 Windows，看不到 GRUB 菜单 → 一般是 Windows 引导优先级更高，或者 GRUB 损坏；
- 修复：可以进 Ubuntu 启动盘，使用 boot-repair 工具一键修复引导。

5. **系统使用与互通**
- 时间差问题：Windows 和 Ubuntu 双系统经常出现时间不一致，是两者对硬件时间的读取方式不同，有命令可以统一校准。

6. **后期排查常见问题**

- 显卡驱动：安装后黑屏、分辨率异常，大多是显卡驱动没装好，在附加驱动里安装 NVIDIA 闭源驱动
- 网卡、蓝牙、外设失效：很多是 Secure Boot 没关闭导致驱动签名不通过
- 启动盘识别失败：镜像损坏、U 盘坏块、Rufus 写入参数错误。
### 实践心得

之前只在虚拟机里用过 Linux，这次独立配置双系统，才明白虚拟机和裸机安装差别很大。整个过程最难的不是点击安装，而是**磁盘分区逻辑和引导 GRUB**。一开始很容易分不清分区类型、启动模式，一不小心就会破坏 Windows 分区。

我学会了先查清楚主板启动方式再动手，遇到引导丢失、进不去系统的问题，不再盲目重装，而是优先用启动盘进入 live 环境修复引导。同时意识到磁盘操作容错率很低，每一步都要谨慎。

这次实践掌握了 Linux 底层启动原理、分区机制、引导流程，也熟悉了win32diskImager、boot-repair 这些工具，为后续 Apollo、自动驾驶框架、开发环境部署打下基础。

