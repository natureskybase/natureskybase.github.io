---
title: Ubuntu 内核与 NVIDIA 驱动
date: 2026-12-24
tags: [Linux, Ubuntu, NVIDIA, 内核]
categories: 工具
description: 复习 Ubuntu 内核与 NVIDIA 驱动的匹配关系，并记录外接屏失效后的两种处理办法
---

## 1. 内核与显卡驱动

### 1.1 内核、内核模块与用户态驱动

Ubuntu 上的 NVIDIA 驱动由三部分组成，三者版本必须对应。

| 名称 | 作用 | 本机对应项 |
|------|------|------------|
| 内核 | 操作系统核心，决定当前加载哪一套模块 | `6.17.0-14-generic`、`7.0.0-44-generic` |
| 内核模块 | 针对某一个内核版本编译的驱动文件 | `nvidia.ko`、`nvidia-drm.ko` |
| 用户态驱动 | 供 `nvidia-smi`、OpenGL、CUDA 调用的库 | `nvidia-driver-590-open`、`nvidia-driver-595-open` |

内核模块按内核版本分目录存放：

```text
/lib/modules/6.17.0-14-generic/kernel/nvidia-590-open/
/lib/modules/7.0.0-44-generic/kernel/nvidia-595-open/
```

对应关系如下：

- 内核模块必须**匹配**当前运行的内核版本；
- 用户态驱动版本必须**匹配**已加载的内核模块；
- 只升级内核、不安装对应模块时，NVIDIA 驱动无法加载。

本机为双显卡笔记本：内屏由 Intel 核显驱动，HDMI 外接屏由 RTX 3060 驱动。因此 NVIDIA 驱动未加载时，内屏仍可显示，外接屏无法输出。

### 1.2 系统内核更新后的故障现象

更新前外接屏工作正常。Ubuntu 自动更新并重启后，外接屏不再点亮。内屏仍可用，说明故障集中在更新后的内核与 NVIDIA 驱动匹配上。

当天 `unattended-upgrades` 升级了这些 HWE 内核包：

```text
linux-generic-hwe-24.04
linux-image-generic-hwe-24.04
linux-headers-generic-hwe-24.04
```

重启后检查结果：

- `uname -r` 为 `7.0.0-44-generic`；
- `nvidia-smi` 无法与驱动通信；
- `modprobe nvidia` 报错 `Module nvidia not found`；
- `/sys/class/drm` 中只剩 Intel 的 `eDP-1`；
- 旧内核 `6.17.0-14-generic` 仍安装在系统中，但默认启动项已切到 7.0。

### 1.3 驱动版本分析

更新前实际工作的驱动是 **590**，不是事后猜测。故障当时 `nvidia-smi` 已经无法通信，因此不能靠当前进程里的驱动版本判断。依据来自三处本机记录：已安装软件包、旧内核模块目录、上一回正常启动的内核日志。

```bash
dpkg -l 'nvidia-driver-*' 'linux-modules-nvidia-*'
ls /lib/modules/6.17.0-14-generic/kernel/nvidia-590-open/
journalctl -b -1 -k | grep -E 'nvidia|NVRM'
```

当时结果是：

- `nvidia-driver-590-open` 已安装，版本 `590.48.01`；
- `linux-modules-nvidia-590-open-6.17.0-14-generic` 已安装；
- `/lib/modules/6.17.0-14-generic/kernel/nvidia-590-open/` 中有 `nvidia.ko`；
- 上一回启动日志为 `NVRM: loading NVIDIA UNIX Open Kernel Module for x86_64 590.48.01`。

因此，更新前 HDMI 正常时，加载的是 590。

接着判断 7.0 能否继续用 590。按旧包命名去查 `linux-modules-nvidia-590-open-7.0.0-44-generic`，软件源中不存在该包。已安装的元包 `linux-modules-nvidia-590-open-generic-hwe-24.04` 在 7.0 版本上已变成过渡包，依赖 595。

```bash
apt-cache policy linux-modules-nvidia-590-open-7.0.0-44-generic
apt-cache show linux-modules-nvidia-590-open-generic-hwe-24.04
apt-get install -s linux-modules-nvidia-590-open-generic-hwe-24.04
apt-cache policy linux-modules-nvidia-595-open-7.0.0-44-generic nvidia-driver-595-open
```

`apt-cache show` 的关键字段是：

```text
Depends: linux-modules-nvidia-595-open-generic-hwe-24.04
Description-en: Extra drivers for nvidia-590-open for the generic flavour (dummy transitional package)
 Transitional package for upgrades of -590-open to -595-open.
```

对该元包做安装模拟后(`--simulateh``或-s`参数)，实际会装入：

- `linux-modules-nvidia-595-open-7.0.0-44-generic`
- `nvidia-driver-595-open`

这两个包都来自 Ubuntu 官方源 `noble-security/restricted`。所以 7.0 上可安装的匹配驱动是 **595**。装之前只能判断：HDMI 依赖 NVIDIA 模块，7.0 提供的是 595。装完后 `nvidia-smi` 恢复，DRM 中重新出现 `HDMI-A-1`，外接屏才得到验证。

---

## 2. 两种解决方法

| 方法 | 做法 | 适合什么时候 |
|------|------|----------------|
| 回退旧内核 | 重新进入 `6.17`，继续用原来的 590 | 先恢复外接屏，暂时不动新内核 |
| 给新内核配驱动 | 留在 `7.0`，改装 595 | 继续用新内核，把驱动补齐 |

旧内核当时还在，所以两条路都能走。后来实际采用的是第二种。

### 2.1 方法一：回退到旧内核

这台机器是 UEFI，GRUB 菜单默认隐藏。重启时按住 `Esc`，进入：

```text
Advanced options for Ubuntu
Ubuntu, with Linux 6.17.0-14-generic
```

进去后确认：

```bash
uname -r
```

应看到 `6.17.0-14-generic`。这个内核上原来的 590 模块还在，外接屏通常会回来。

只选一次不够。要固定默认项，改 `/etc/default/grub`：

```bash
GRUB_DEFAULT="Advanced options for Ubuntu>Ubuntu, with Linux 6.17.0-14-generic"
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=5
```

然后：

```bash
sudo update-grub
```

如果还想避免以后再被自动换成 7.0，把旧内核相关包 hold 住：

```bash
sudo apt-mark hold \
  linux-image-6.17.0-14-generic \
  linux-headers-6.17.0-14-generic \
  linux-modules-nvidia-590-open-6.17.0-14-generic
```

### 2.2 方法二：给新内核安装匹配驱动

7.0 上不要再找 590 模块，直接装当前内核对应的 595：

```bash
sudo apt-get install -y --no-install-recommends \
  linux-modules-nvidia-595-open-7.0.0-44-generic \
  nvidia-driver-595-open
```

装完后可以先加载模块，不必立刻重装系统：

```bash
sudo modprobe nvidia
sudo modprobe nvidia-drm
nvidia-smi
```

这次装完后的结果：

- 驱动变成 `595.112.07`；
- `nvidia-smi` 能认出 RTX 3060；
- DRM 里重新出现 `HDMI-A-1`；
- 旧内核文件和 590 模块都还在。

为了不影响旧内核，安装前把 `6.17` 相关包 hold 住。DKMS 这次只给当前的 7.0 准备了模块，没有改写 `6.17` 的 590 模块。

注意：590 和 595 的用户态库可以同时装着，但真正生效的是当前选中的那一套。以后如果再进 `6.17`，要确认加载的是 590 模块，并且用户态也回到 590。

---

## 3. 总结

这次外接屏不亮，根因是 **内核和 NVIDIA 模块版本脱节**：自动更新把系统带到 `7.0.0-44`，590 没有对应模块，HDMI 也就起不来。处理上只有两条路：退回仍配着 590 的 `6.17`，或者留在 7.0 改装匹配的 595。判断时先看 `uname -r` 和 `/lib/modules/$(uname -r)`，不要先怀疑显示器本身。
