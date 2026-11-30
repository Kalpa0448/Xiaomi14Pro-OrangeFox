# Xiaomi 14 Pro 的 OrangeFox

小米 14 Pro（shennong / SM8650）能用的 OrangeFox Recovery，基于 fox_14.1 编的。

做了两天，踩了不少坑，把过程和结论都记在这儿，省得别人再走一遍。

## 先说能干什么

- 进 recovery，界面正常，触摸能用
- FBE 解密正常，`/data` 能挂载
- 刷镜像（boot、vendor_boot、dtbo、vbmeta）
- 备份分区到 U 盘或内部存储
- 格式化 data
- 电量显示准确

## 不能干什么

- 主题是按 1080×1920 设计的，这台机器是 1440×3200。横向放大 1.33 倍、纵向 1.67 倍，图标和滑块会有一点点错位 —— 电池图标右边会多出一小块，滑块手柄旁边会露出半截相邻帧。**能用，就是不好看。** 后面换 20:9 主题可以解决。

## 为什么是 Android 14 的基线

一开始我用 fox_16.0 编，因为手机系统是 Android 16。结果全黑屏。

后来才搞明白：**recovery 该对齐的是 vendor，不是 system。**

```
system : Android 16 / SDK 36
vendor : Android 14 / SDK 34   ← recovery 跟它打交道
```

fox_16.0 的二进制要 `android.hardware.health-V3-ndk.so`、`keystore2-V4-ndk.so` 这些 A16 才有的库，你 vendor 上跑的是 A14 的 keymint/health 服务，握不上手。

用 fox_14.1 一次就过了。

## 为什么电量原来一直是 100%

vendor 的 health HAL 是 HIDL 2.1，recovery 走的是 AIDL 的 `IHealth`，调 `getCapacity` 直接返回 `EX_UNSUPPORTED_OPERATION`，然后 recovery 自己填了个假值 100。

修法是让它别走 HAL，直接读 sysfs：

```makefile
TW_USE_LEGACY_BATTERY_SERVICES := true
TW_CUSTOM_BATTERY_PATH := "/sys/class/power_supply/battery"
```

## 刷写

只写当前活动槽，另一个槽留着原厂 recovery 兜底。

```bash
# 看当前槽
fastboot getvar current-slot

# 假设是 b
fastboot flash recovery_b OrangeFox-shennong-v1.0.img
fastboot reboot recovery
```

进不去想回原厂：

```bash
fastboot flash recovery_b stock_recovery.img
```

原厂镜像在线刷包里：`shennong_images_*/images/recovery.img`，或者用 `fastboot fetch recovery_b stock_recovery.img` 从机器上直接抓。

**别两个槽一起刷。** 两个都刷坏就只能靠线刷包救了，虽然能救，但麻烦。

## 编译

需要一把完整 AOSP 14 的树（182 GB 左右）和 JDK 17。

```bash
# 1. 同步 OrangeFox 源码（走代理会快很多）
git clone https://gitlab.com/OrangeFox/sync.git
cd sync
./orangefox_sync.sh --branch 14.1 --path ~/fox_14.1

# 2. 把本仓库的 device/shennong 放到源码树里
cp -a device/shennong ~/fox_14.1/device/xiaomi/

# 3. 编
cd ~/fox_14.1
source build/envsetup.sh
lunch twrp_shennong-ap2a-userdebug
mka recoveryimage -j$(nproc)
```

产物：`out/target/product/shennong/recovery.img`，正好 100 MiB，和 recovery 分区一样大。

注意 lunch 的格式是 `产品-版本-类型`，A14 起必须有中间那段 `ap2a`，直接 `lunch twrp_shennong-userdebug` 会报 invalid combo。

## 几个容易踩的点

**内核不在镜像里**

原厂 recovery.img 的 kernel 字段就是 0，内核由 boot 分区提供。所以别想着往 recovery 里塞内核，塞了反而启动不了。

**AVB 必须不签名**

镜像要带 `--algorithm NONE`、`rollback index 0` 的 AVB 尾巴。用测试密钥签名的话，bootloader 会校验失败，开机黑屏然后自动重启。

`rollback index` 更不能乱给 —— 给个时间戳（17 亿），设备会把这数字写进防回滚计数器，之后连原厂 recovery（index=1）都会被拒绝。

**模块要放进 ramdisk 的 /vendor/lib/modules**

`synaptics_tcm2.ko`（触摸）和 `msm_drm.ko`（显示）都是 vendor_dlkm 里的模块，recovery 阶段 vendor 还没挂载，只能自己塞进 ramdisk。

依赖顺序要按 `modules.dep` 排，`msm_drm` 在 `drm_display_helper`、`pmic_glink` 这些之后加载。

**不要 fastboot boot**

这台机器的 ABL 不支持临时启动，`fastboot boot` 会卡第一屏。只能写分区测试。

## 目录

```
device/shennong/       设备树（BoardConfig、fstab、fox 配置、ramdisk overlay）
  recovery/root/vendor/lib/modules/   314 个 vendor 模块
  prebuilt/kernel                     从原厂 boot.img 提取的内核
docs/                  刷写和构建的补充说明
```

## 谢

- 设备树起点是 [QCerberusQ/OFRP-device_xiaomi_houji](https://github.com/QCerberusQ/OFRP-device_xiaomi_houji)，小米 14 的 OrangeFox，同 SoC，改板级差异就行
- [OrangeFox Recovery Project](https://gitlab.com/OrangeFox)
- 还有一位无名作者发我的 shennong TWRP 镜像，靠它才定位到 AVB 和 API 版本的问题

## License

GPLv3。OrangeFox 和 TWRP 都是 GPL，设备树基于 QCerberusQ 的树改的，一样。
