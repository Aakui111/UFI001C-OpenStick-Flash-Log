# 刷机步骤

> 主流程参考**酷安（Coolapk）**上的 410 随身 WiFi 刷机分享和 **OpenStick 官方文档**（[刷 Debian 指南](https://openstick.org/boards/ufi001/flashing/)）；完整的出处列表在 [README](../README.md#出处)。下面每一步补的是实际执行时的验证点、报错和坑。

按顺序来。每一步写完都要回读确认，不要相信「脚本没报错」。

## 步骤 0：确认 fastboot 通道

lk2nd 起来之后，设备应该枚举成 `18D1:D00D`。

**坑**：Windows 自带的 `fastboot.exe` 认不到这个 ID。设备其实枚举正常，问题在工具/驱动枚举路径。我最后用的是基于 libusb/pyusb 的 `pyfastboot.py`，它能直连。

```powershell
& $py "<work>\host-tools\pyfastboot.py" getvar version
```

返回 `0.5` 说明通了。

> 别因为 `fastboot.exe` 报错就判断「设备没进 fastboot」。我在这上面浪费了不少时间。

## 步骤 1：写入 lk2nd

通过 EDL 把 `lk2nd.img` 写到原厂 `boot` 分区（物理分区 0，sector 396384，669 sectors）。

实测约 11 MB/s，写完 reset。

lk2nd 是二级引导器，作用是让这台本来不支持 Fastboot 分区操作设备能接受 OpenStick 的分区流程。

## 步骤 2：写 OpenStick GPT

```powershell
& $py "<work>\host-tools\pyfastboot.py" flash partition "<work>\images\openstick-base\gpt_both0.bin"
```

**这一步必须走 Fastboot，不能走 EDL。** 原因见 [硬件基线](01-hardware.md#openstick-base-gpt-的一个陷阱)：模板里 `rootfs` 长度是 0，要 lk2nd 运行时补全。

写完立即回读：

```powershell
& $py "<work>\host-tools\pyfastboot.py" printgpt
```

确认 `rootfs` 起始 sector 659456、length `0xCDDFBE00`，`boot` 为 64 MiB。

## 步骤 3：写引导链分区

通过 pyusb Fastboot 依次写入：

- `hyp`、`rpm`、`sbl1`、`tz` —— 从 OpenStick base
- `fsc`、`fsg`、`modemst1`、`modemst2` —— **从你自己的备份里取**（这几个存着你的设备校准数据，不能用别人的）
- `aboot`、`cdt` —— OpenStick 版本
- `boot-generic.img`

## 步骤 4：写 Debian rootfs

`rootfs.img` 是 919,755,256 B 的 Android sparse 镜像，**超过 Fastboot 单次下载上限**。

改用 EDL 原生 sparse 写入：

```powershell
& $py "<work>\host-tools\edl-src\edl.py" w rootfs `
  "<work>\images\debian\rootfs.img" `
  "--loader=<work>\host-tools\loaders\<loader>.bin" `
  --memory=eMMC
```

日志确认写到 sector 659456、100%、无写入错误。

> **reset 阶段会报 `USBError(32, 'Pipe error')`。** 这是设备重置时的 USB 层错误，发生在写入**已经完成之后**。不要看到这个就以为 rootfs 没写进去，也不要重试整段写入。

## 步骤 5：换成 UFI001C 专用 boot

Debian 第一次能起来之后，设备会再重启回 bootloader。这时候写 `boot-ufi001c.img`，再启动。

起来后读 `/proc/cmdline`，确认 `root=PARTUUID=...` 与 base GPT 里 `rootfs` 的 unique GUID 一致。

## 步骤 6：推 modem 固件

32 个 UFI001C 专用的 modem / WCNSS / MBA 固件文件推到 `/lib/firmware/`，然后 `sync`。

```sh
# 在板子上
mmcli -m 0
```

能识别出 `UFI001CT` modem、支持 LTE，说明固件对了。我当时读到的主端口是一个 `ttyUSB*` 设备（具体编号随枚举变化，不在这里写死）。

**机型文件绝对不能混用**：UFI001B / UFI003 / QRZL903 / UFI001W 的 boot、DTB、modem 固件都跟 UFI001C 不通用。

## 步骤 7：4G profile（可选）

```sh
nmcli con add type gsm con-name 4G-LTE ifname <modem-port> apn internet
nmcli con mod 4G-LTE connection.autoconnect yes
```

我的机器当时是 `sim-missing` 状态——实体卡没插好或没插，所以 **4G 这一步我没验收过**。profile 建了，`mmcli` 能识别 modem，但没有实际移动数据连通验证。

运营商要求不同 APN 的话，把 `internet` 换成对应的。

## 到这一步的状态

- Debian 11 从 eMMC 冷启动 ✅
- modem 可识别 ✅
- 4G 实际联网 ❌（缺卡，未验证）
- USB 还是坏的 —— 下一步解决

继续：[USB gadget 与 RNDIS](04-gadget-rndis.md)。
