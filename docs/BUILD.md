# 构建细节

## 环境

- Ubuntu 26.04
- JDK 17
- 完整 AOSP 14 树（fox_14.1，182 GB）
- 磁盘至少留 250 GB

## 同步

```bash
git clone https://gitlab.com/OrangeFox/sync.git
cd sync
./orangefox_sync.sh --branch 14.1 --path ~/fox_14.1
```

不走代理的话 googlesource 会非常慢，可以先设：

```bash
export http_proxy=http://127.0.0.1:7897
export https_proxy=http://127.0.0.1:7897
git config --global http.proxy $http_proxy
```

## 编译

```bash
cp -a device/shennong ~/fox_14.1/device/xiaomi/

export JAVA_HOME=/path/to/jdk17
cd ~/fox_14.1
source build/envsetup.sh
lunch twrp_shennong-ap2a-userdebug
mka recoveryimage -j$(nproc)
```

A14 之后 lunch 必须是三段式 `<product>-<release>-<variant>`，`release` 用 `ap2a`。

## 设备树里几个关键项

```makefile
# 基线
BOARD_BOOT_HEADER_VERSION := 4
TARGET_USES_UEFI := true
BOARD_RAMDISK_USE_LZ4 := true
BOARD_EXCLUDE_KERNEL_FROM_RECOVERY_IMAGE := true   # 内核由 boot 分区提供

# AVB：不签名、rollback 0
BOARD_AVB_RECOVERY_ALGORITHM := NONE
BOARD_AVB_RECOVERY_ROLLBACK_INDEX := 0

# 解密
FIXED_DECRYPT := true
TW_INCLUDE_CRYPTO := $(FIXED_DECRYPT)
TW_INCLUDE_CRYPTO_FBE := $(FIXED_DECRYPT)

# 电量：vendor 是 HIDL 2.1，绕开 AIDL health HAL
TW_USE_LEGACY_BATTERY_SERVICES := true
TW_CUSTOM_BATTERY_PATH := "/sys/class/power_supply/battery"

# 触摸/显示：降低帧率，减少软件合成压力
TW_FRAMERATE := 60

# 模块加载顺序（依赖在前）
TW_LOAD_VENDOR_MODULES := "sync_fence.ko ... msm_drm.ko xiaomi_touch.ko synaptics_tcm2.ko"
```

## 模块从哪来

从 super.img 解出 vendor_dlkm：

```bash
simg2img super.img super.raw.img
lpunpack super.raw.img .
fsck.erofs --extract=./vdlkm vendor_dlkm_a.img
```

`vdlkm/lib/modules` 里的 `.ko` 全部复制到 `device/shennong/recovery/root/vendor/lib/modules/`。

加载顺序不能乱，按 `modules.dep` 做拓扑排序，否则 `msm_drm` 会因为依赖没就位而加载失败，表现是黑屏。
