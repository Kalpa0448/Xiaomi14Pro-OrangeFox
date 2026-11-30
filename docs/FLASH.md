# 刷写与回滚

## 准备

1. 手机解锁 bootloader，能进 fastboot
2. 电脑装好 platform-tools
3. **确认当前活动槽**，只刷那一个

```bash
fastboot getvar current-slot
```

输出 `a` 或 `b`，下面命令里的 `_b` 换成对应后缀。

## 备份原厂 recovery

```bash
fastboot fetch recovery_b stock_recovery.img
```

`fetch` 不支持的机型，直接从线刷包里拿：`shennong_images_*/images/recovery.img`。

## 刷

```bash
fastboot flash recovery_b OrangeFox-shennong-v1.0.img
fastboot reboot recovery
```

`fastboot reboot recovery` 在旧版本 fastboot 上可能没有，那就关机后按住 **音量上 + 电源**。

## 回滚

```bash
fastboot flash recovery_b stock_recovery.img
```

或者换槽启动：`fastboot --set-active=a`，前提是 a 槽还是原厂。

## 出问题时的现象对照

| 现象 | 含义 |
|---|---|
| 黑屏 + 自动重启 | bootloader 拒绝了镜像（AVB 签名或 rollback index 不对）|
| 直接进 fastboot | recovery 里的二进制崩溃，链接器找不到库 |
| 卡在 Fox 启动画面 | 初始化阶段某个服务起不来，需要看 `/tmp/recovery.log`|
| 能进界面但电量 100% | health HAL 不通，见 README 里的说明 |

卡住的时候如果 adb 还能连上，把日志抓出来基本就能定位：

```bash
adb shell "cat /tmp/recovery.log" > rec.log
adb shell "dmesg" > dmesg.log
adb shell "logcat -d" > logcat.log
```

## 恢复成出厂状态

线刷包里有 `flash_all.sh`，Linux 下可以直接跑，会把所有分区写回原厂。注意它会清数据。
