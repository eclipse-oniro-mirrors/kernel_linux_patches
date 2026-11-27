# Patch组件<a name="ZH-CN_TOPIC_0000001078264110"></a>

-   [简介](#section11660541593)
-   [目录](#section21571344112)
-   [使用说明](#section1393789267)
-   [构建说明](#section19369206113115)
-   [相关仓](#section27639463106)

## 简介<a name="section11660541593"></a>

OpenHarmony 的 Linux 内核基于开源 Linux 内核 LTS 分支演进：先回合 CVE 修复与 OpenHarmony 特性，形成 Common Kernel 基线；各芯片厂商再合入板级驱动补丁，完成单板适配。

本仓存放的正是这些**内核补丁（patch）**，按内核版本与芯片平台分目录组织。编译时由 `kernel/linux/build` 仓的 `kernel.mk` 依据 `DEVICE_NAME` 定位对应的 `<平台>_patch` 目录，再按文件名顺序合入。内核源码位于各 `linux-*` 源码仓，defconfig 配置位于 kernel\_linux\_config 仓，编译框架位于 kernel\_linux\_build 仓。所有补丁遵循 GPL-2.0 协议。

当前活跃维护两条基线（平台名对应仓内的 `<平台>_patch` 目录）：

| 内核版本 | 目录 | 已支持平台 |
| --- | --- | --- |
| 5.10.y | `linux-5.10` | rk3568、hispark\_taurus、hispark\_phoenix、imx8mm、khdvk\_3566b、ls3a5000、unionpi\_tiger、yangfan、zhiyuan、qemu-arm-linux、qemu-x86_64-linux |
| 6.6.y | `linux-6.6` | hispark\_aifly、p7885、rk3568、rk3588、qemu-arm-linux |

（`unionpi_tiger` 对应的目录名为 `unionpi_tiger_pacth`，沿用仓内现有拼写。）

另有 `linux-4.19` 一份存量补丁：仅 HiSpark Taurus（Hi3516D V300）一个平台，2023-03 后未再更新。

Linux 社区 LTS 分支信息见 kernel 官网：[5.10.y](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/log/?h=linux-5.10.y)、[6.6.y](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/log/?h=linux-6.6.y)；历史版本见 [4.19.y](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/log/?h=linux-4.19.y)。

## 目录<a name="section21571344112"></a>

```
kernel/linux/patches                      # 本仓在工程中的位置
├── linux-4.19
│   ├── common_patch
│   │   └── hdf.patch                     # 通用 HDF 补丁
│   ├── hispark_taurus_patch
│   │   └── hispark_taurus.patch          # Hi3516D V300 平台补丁
│   └── prebuilts
│       └── usr
│           └── include                   # 预编译头文件
├── linux-5.10
│   ├── common_patch
│   │   └── hdf.patch                     # 通用 HDF 补丁
│   ├── rk3568_patch                      # 平台补丁目录，可含多个 patch
│   │   ├── kernel.patch                  # 芯片平台补丁
│   │   └── hdf.patch                     # 该平台定制的 HDF 补丁
│   ├── ...                               # 其余平台目录见上方基线表
│   └── prebuilts
│       └── usr
│           └── include
└── linux-6.6
    ├── common_patch
    │   └── hdf.patch                     # 通用 HDF 补丁
    ├── hispark_aifly_patch               # 按序号排列，清单见下
    ├── ...                               # 其余平台目录见上方基线表
    └── prebuilts
        └── usr
            └── include
```

每个 `<平台>_patch` 目录内放该平台需要的内核补丁：可能只有一个 `hdf.patch`，也可能包含 `kernel.patch`（芯片与单板适配）或多个按序号排列的 patch（如 HiSpark AiFly）。目录名必须是 `<DEVICE_NAME>_patch`，`kernel.mk` 据此查找。

以 `linux-6.6` 的 HiSpark AiFly 为例，该平台补丁位于 `linux-6.6/hispark_aifly_patch`，由 `patch_hispark_aifly.sh` 按序号依次合入：

```
kernel/linux/patches/linux-6.6/hispark_aifly_patch
├── 0001-kernel-hispark_aifly.patch        # HiSpark AiFly开发板基础适配补丁
├── 0002-kernel-compile-support.patch      # 内核编译支持补丁
├── 0003-kernel-drm.patch                  # DRM补丁
├── 0004-kernel-vo.patch                   # 视频输出（VO）补丁
├── 0005-kernel-dhcp-support.patch         # DHCP支持补丁
├── 0006-kernel-mipi-support.patch         # MIPI支持补丁
├── 0007-kernel-nca9555.patch              # NCA9555 GPIO扩展芯片补丁
├── 0008-power-key-dts.patch               # 电源键设备树补丁
├── 0009-hdf-soc-path.patch                # HDF SoC驱动路径补丁（用于MIPI编译）
├── 0010-kernel-quectel-4g.patch           # 移远EC20 4G模组驱动补丁
└── patch_hispark_aifly.sh                 # 按顺序合入上述补丁的脚本
```

## 使用说明<a name="section1393789267"></a>

1. 合入HDF补丁

	在kernel/linux/build仓中，按照kernel.mk中HDF的补丁合入方法，合入不同内核版本对应的HDF内核补丁：
	
	```
	$(OHOS_BUILD_HOME)/drivers/hdf_core/adapter/khdf/linux/patch_hdf.sh $(OHOS_BUILD_HOME) $(KERNEL_SRC_TMP_PATH) $(KERNEL_PATCH_PATH) $(DEVICE_NAME)
	```

2. 合入芯片平台驱动补丁

	以Hi3516DV300为例：
	
	在kernel/linux/build仓中，按照kernel.mk中的芯片组件所对应的patch路径规则及命名规则，将对应的芯片组件patch放到对应路径下：
	
	```
	DEVICE_PATCH_DIR := $(OHOS_BUILD_HOME)/kernel/linux/patches/${KERNEL_VERSION}/$(DEVICE_NAME)_patch
	DEVICE_PATCH_FILE := $(DEVICE_PATCH_DIR)/$(DEVICE_NAME).patch
	```

3. 修改自己所需要编译的config

	在kernel/linux/build仓中，按照kernel.mk中的芯片组件所对应的patch路径规则及命名规则，将对应的芯片组件config放到对应路径下：
	
	```
	KERNEL_CONFIG_PATH := $(OHOS_BUILD_HOME)/kernel/linux/config/${KERNEL_VERSION}
	DEFCONFIG_FILE := $(DEVICE_NAME)_$(BUILD_TYPE)_defconfig
	```
	
	> **须知：** 
	>
	>由于OpenHarmony工程的编译构建流程中会拷贝kernel/linux/linux-\*\.\*的代码环境后进行打补丁动作，在使用OpenHarmony的版本级编译命令前，需要kernel/linux/linux-\*\.\*原代码环境。
	>
	>根据不同系统工程，编译完成后会在out目录下的kernel目录中生成对应实际编译的内核，基于此目录的内核，进行对应的config修改，将最后生成的\.config文件cp到config仓对应的路径文件里，即可生效。


## 构建说明<a name="section19369206113115"></a>

以hi3516dv300开源开发板+ubuntu x86主机开发环境为例

使用工程的全量编译命令，编译生成uImage内核镜像

```
./build.sh --product-name Hi3516DV300              # 编译hi3516dv300镜像
    --build-target build_kernel                    # 编译hi3516dv300的uImage内核镜像
    --gn-args linux_kernel_version=\"linux-5.10\"  # 编译指定内核版本
```

## 相关仓<a name="section27639463106"></a>

<u>kernel\_linux\_patches</u>

