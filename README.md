# OrangeFox Recovery for Xiaomi 14 Pro (shennong)

小米 14 Pro（shennong，SM8650）的 OrangeFox Recovery，基于 fox_14.1 编译。

## 支持情况

已实现：正常启动与触摸、FBE 解密与 `/data` 挂载、分区镜像刷写与备份、格式化 data、电量显示。

已知问题：主题按 1080×1920 设计，设备屏幕为 1440×3200，纵横缩放比分别为 1.33 与 1.67，图标存在轻微错位（电池图标右侧多出色块、滑块旁露出相邻帧）。仅影响显示，不影响功能。

## 已知限制

分身空间（XSpace，user 999）的数据无法在 recovery 内解密。

副用户的 FBE 密钥与主用户相互独立。与主用户共用锁屏的分身，其凭据由系统用 keystore 中的 `profile_key_name_decrypt_<user>.<handle>` 加密后保存在 `/data/system_de/<user>/spblob/<handle>.profile_pwd`。解密流程需要先取到与主用户 SID 对应的 auth token，再解开该文件。实测该机型（HyperOS 4，vendor A14）的 gatekeeper HAL 在 recovery 环境下拒绝基于 SP 的验证（返回 `EX_SERVICE_SPECIFIC -1`），因此这条路径走不通。

需要分身数据时，在系统内用 root 读取：

```bash
su -c "tar -C /data/user/999 -czf /sdcard/user999.tar.gz ."
```

实验性补丁保留在 `patches/tied-profile-decrypt.patch`，供后续研究。

## 编译基线

Recovery 需与 vendor 版本对齐，而非 system 版本。本机 system 为 Android 16（SDK 36），vendor 为 Android 14（SDK 34），因此采用 fox_14.1。

使用 fox_16.0 构建的镜像会因依赖 A16 的 NDK 库（`android.hardware.health-V3-ndk.so` 等）而无法启动；使用 fox_12.1 构建时，keystore2 与 A14 的 keymint HAL 通信失败，卡在启动界面。

电量固定显示 100% 的原因：vendor 的 health HAL 为 HIDL 2.1，不支持 AIDL 的 `getCapacity`。已改为直接读取 sysfs：

```makefile
TW_USE_LEGACY_BATTERY_SERVICES := true
TW_CUSTOM_BATTERY_PATH := "/sys/class/power_supply/battery"
```

## 刷写

仅刷入当前活动槽，另一槽保留原厂镜像以便回退。

```bash
# 查看活动槽（a 或 b）
fastboot getvar current-slot
```

不带槽位后缀时，fastboot 自动写入活动槽：

```bash
fastboot flash recovery OrangeFox-shennong-v1.0.img
fastboot reboot recovery
```

如需显式指定槽位，将 `<slot>` 替换为检测到的值：

```bash
fastboot flash recovery_<slot> OrangeFox-shennong-v1.0.img
```

回退：

```bash
fastboot flash recovery stock_recovery.img
```

原厂镜像可从线刷包 `images/recovery.img` 获取，或使用 `fastboot fetch recovery_<slot> stock_recovery.img` 从设备提取。

## 编译

需要完整 AOSP 14 源码树（约 182 GB）与 JDK 17。

```bash
git clone https://gitlab.com/OrangeFox/sync.git
cd sync
./orangefox_sync.sh --branch 14.1 --path ~/fox_14.1

cp -a device/shennong ~/fox_14.1/device/xiaomi/

cd ~/fox_14.1
source build/envsetup.sh
lunch twrp_shennong-ap2a-userdebug
mka recoveryimage -j$(nproc)
```

产物为 `out/target/product/shennong/recovery.img`，100 MiB。lunch 需使用三段式格式，A14 起必须包含 release 段 `ap2a`。

## 注意事项

- Recovery 镜像不包含内核，内核由 boot 分区提供，无需写入。
- AVB 必须不签名（`--algorithm NONE`、`rollback index 0`）。使用测试密钥签名会导致校验失败；过高的 rollback index 会写入设备防回滚计数器，导致原厂镜像被拒绝。
- 触摸驱动 `synaptics_tcm2.ko` 与显示驱动 `msm_drm.ko` 位于 vendor_dlkm，需随 ramdisk 一同打包至 `/vendor/lib/modules`，并按 `modules.dep` 顺序加载。
- 该设备 ABL 不支持 `fastboot boot`，测试须通过写入分区进行。

## 目录

```
device/shennong/                     设备树
  recovery/root/vendor/lib/modules/  314 个 vendor 模块
  prebuilt/kernel                    取自原厂 boot.img 的内核
docs/                                刷写与构建说明
```

## 致谢

设备树基于 [QCerberusQ/OFRP-device_xiaomi_houji](https://github.com/QCerberusQ/OFRP-device_xiaomi_houji) 修改。

## License

GPLv3。
