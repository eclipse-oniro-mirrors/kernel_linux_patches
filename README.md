# Patch<a name="EN-US_TOPIC_0000001078264110"></a>

-   [Introduction](#section11660541593)
-   [Directory Structure](#section21571344112)
-   [Usage](#section1393789267)
-   [Build](#section19369206113115)
-   [Repositories Involved](#section27639463106)

## Introduction<a name="section11660541593"></a>

The OpenHarmony Linux kernel evolves on top of the upstream Linux LTS branches: CVE fixes and OpenHarmony features are backported to form the Common Kernel baseline, and chip vendors then apply board driver patches to complete the adaptation.

This repository stores those **kernel patches**, organized by kernel version and chip platform. During the build, `kernel.mk` in the `kernel/linux/build` repository locates the `<platform>_patch` directory based on `DEVICE_NAME` and applies the patches in filename order. Kernel source code lives in the `linux-*` source repositories, defconfig files in the kernel\_linux\_config repository, and the build framework in the kernel\_linux\_build repository. All patches are licensed under GPL-2.0.

Two baselines are actively maintained (each platform name corresponds to a `<platform>_patch` directory):

| Kernel | Directory | Platforms supported |
| --- | --- | --- |
| 5.10.y | `linux-5.10` | rk3568, hispark\_taurus, hispark\_phoenix, imx8mm, khdvk\_3566b, ls3a5000, unionpi\_tiger, yangfan, zhiyuan, qemu-arm-linux, qemu-x86_64-linux |
| 6.6.y | `linux-6.6` | hispark\_aifly, p7885, rk3568, rk3588, qemu-arm-linux |

(The `unionpi_tiger` platform lives in the `unionpi_tiger_pacth` directory, keeping the existing spelling in the repository.)

A legacy `linux-4.19` patch set is kept as well: only HiSpark Taurus (Hi3516D V300), with no updates since March 2023.

For more information about the upstream LTS branches, visit the official kernel website: [5.10.y](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/log/?h=linux-5.10.y), [6.6.y](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/log/?h=linux-6.6.y); for the legacy branch see [4.19.y](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/log/?h=linux-4.19.y).

## Directory Structure<a name="section21571344112"></a>

```
kernel/linux/patches                      # Location of this repository in the project
├── linux-4.19
│   ├── common_patch
│   │   └── hdf.patch                     # Common HDF patches
│   ├── hispark_taurus_patch
│   │   └── hispark_taurus.patch          # Hi3516D V300 platform patches
│   └── prebuilts
│       └── usr
│           └── include                   # Prebuilt header files
├── linux-5.10
│   ├── common_patch
│   │   └── hdf.patch                     # Common HDF patches
│   ├── rk3568_patch                      # Platform patch directory, may hold multiple patches
│   │   ├── kernel.patch                  # Chip platform patches
│   │   └── hdf.patch                     # Customized HDF patches for this platform
│   ├── ...                               # Other platforms, see the baseline table above
│   └── prebuilts
│       └── usr
│           └── include
└── linux-6.6
    ├── common_patch
    │   └── hdf.patch                     # Common HDF patches
    ├── hispark_aifly_patch               # Numbered patches, see the list below
    ├── ...                               # Other platforms, see the baseline table above
    └── prebuilts
        └── usr
            └── include
```

Each `<platform>_patch` directory holds the patches required by that platform: it may contain only an `hdf.patch`, or a `kernel.patch` (chip and board adaptation), or several numbered patches (as with HiSpark AiFly). The directory name must be `<DEVICE_NAME>_patch`, which is what `kernel.mk` looks up.

Taking HiSpark AiFly on `linux-6.6` as an example, its patches live in `linux-6.6/hispark_aifly_patch` and `patch_hispark_aifly.sh` applies them in numeric order:

```
kernel/linux/patches/linux-6.6/hispark_aifly_patch
├── 0001-kernel-hispark_aifly.patch        # Basic HiSpark AiFly board adaptation patches
├── 0002-kernel-compile-support.patch      # Kernel compilation support patches
├── 0003-kernel-drm.patch                  # DRM patches
├── 0004-kernel-vo.patch                   # Video output (VO) patches
├── 0005-kernel-dhcp-support.patch         # DHCP support patches
├── 0006-kernel-mipi-support.patch         # MIPI support patches
├── 0007-kernel-nca9555.patch              # NCA9555 GPIO expander patches
├── 0008-power-key-dts.patch               # Power key device tree patches
├── 0009-hdf-soc-path.patch                # HDF SoC driver path patch for MIPI compilation
├── 0010-kernel-quectel-4g.patch           # Quectel EC20 4G module driver patches
└── patch_hispark_aifly.sh                 # Script that applies the patches above
```

## Usage<a name="section1393789267"></a>

1. Apply HDF patches.

	Apply the HDF kernel patches matching your kernel version. For details, see the method in **kernel.mk** in the **kernel/linux/build** repository.
	
	```
	$(OHOS_BUILD_HOME)/drivers/hdf_core/adapter/khdf/linux/patch_hdf.sh $(OHOS_BUILD_HOME) $(KERNEL_SRC_TMP_PATH) $(KERNEL_PATCH_PATH) $(DEVICE_NAME)
	```

2. Apply the chip driver patches.

	The following uses Hi3516D V300 as an example.
	
	Place the patches for the chip component in the corresponding path based on the path and naming rules for the patches of the chip component in **kernel.mk** in the **kernel/linux/build** repository.
	
	```
	DEVICE_PATCH_DIR := $(OHOS_BUILD_HOME)/kernel/linux/patches/${KERNEL_VERSION}/$(DEVICE_NAME)_patch
	DEVICE_PATCH_FILE := $(DEVICE_PATCH_DIR)/$(DEVICE_NAME).patch
	```

3. Modify the **config** file to build.

	Place the **config** file for the chip component in the corresponding path based on the path and naming rules of the chip component in **kernel.mk** in the **kernel/linux/build** repository.
	
	```
	KERNEL_CONFIG_PATH := $(OHOS_BUILD_HOME)/kernel/linux/config/${KERNEL_VERSION}
	DEFCONFIG_FILE := $(DEVICE_NAME)_$(BUILD_TYPE)_defconfig
	```
	
	> **Note**:
	>
	>In the OpenHarmony project build process, patches are installed after **kernel/linux/linux-\*\.\*** is copied. Before using the version-level build command of OpenHarmony, ensure that the **kernel/linux/linux-\*\.\*** source code is available.
	>
	>The kernel built is generated in the **kernel** directory under the **out** directory. Modify the **config** file based on the kernel built, and copy the generated **.config** file to the corresponding path in the **config** repository. Then, the configuration takes effect.


## Build<a name="section19369206113115"></a>

The following uses the Hi3516D V300 development board and Ubuntu x86 server as an example.

Perform a full build for the project to generate the **uImage** kernel image.

```
./build.sh --product-name Hi3516DV300              # Build the Hi3516D V300 image.
    --build-target build_kernel                    # Build the uImage kernel image of Hi3516D V300.
    --gn-args linux_kernel_version=\"linux-5.10\"  # Build the specified kernel version.
```

## Repositories Involved<a name="section27639463106"></a>

<u>kernel\_linux\_patches</u>
