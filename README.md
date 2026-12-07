# UFI001C → OpenStick Debian 刷机历程

把一台 **UFI001C 随身 Wi-Fi**（高通 MSM8916 / 骁龙 410）从原厂安卓刷成 **OpenStick Debian 11**，并保留实体 SIM 的 4G 能力。

这不是一份照着敲就能成功的教程。这是我在 2026-12 月那几天真实的操作记录、失败现场和踩过的坑，脱敏后公开，希望能让下一个动手的人少掉几条命。

> **配套项目**：[UFI001C-Gateway-Setup](https://github.com/Aakui111/UFI001C-Gateway-Setup) —— 刷完之后，让手机通过这块板子上网的那一半（Windows 侧的网关安装包）。两者合起来才是完整链路：手机 → 板子热点 → USB → 电脑网关 → 外网。

## 出处

刷机的主流程**不是我自己摸出来的**，是从**酷安（Coolapk）上的一篇 UFI001C 刷 OpenStick 教程**学的。

那篇教程给了整条路线：lk2nd 二级引导、OpenStick GPT、Debian rootfs、UFI001C 专用 boot、modem 固件。我是照着它做的。

这份文档里属于我自己的部分是：每一步的**实际回读验证**、我踩的坑（12 条，全是真实事故）、失败现场，以及到今天**还没解决**的问题（双设备互斥、1 MB/s 下行瓶颈）。

> 原帖作者与链接：待补。（如果你就是作者，或知道原帖地址，欢迎提 issue 告诉我，我会补上。）

## 心路历程

天下苦 giwifi 的设备限制久矣。

一台电脑只能自己上网，手机想用就得另想办法。我手上正好有一台高中时买的 UFI001C 随身 Wi-Fi——它能发热点，但没有自己的上行，离开 4G 卡就是块砖。

我想让它变成「电脑的上游」：手机连它的热点，流量经 USB 进电脑，再由电脑的网卡转发出去。

问题是原厂固件不给这个机会。它是安卓，热点没法桥到 USB，Windows 侧拿不到一块能用的网卡，整条链路断在第一步。

所以只剩下一条路：**把板子刷掉**。

然后我发现，刷机本身不难，难的是刷完之后——

RNDIS 认不出来，Windows 报 Code 28；改了 PID 认出来了，又报 Code 10。USB gadget 改错一行，ADB 和 RNDIS 一起消失，板子彻底失联，只剩 EDL 全盘镜像这一条命。我确实差点把它变成砖。

下面写的就是这一路。

## 目录

| 文档 | 内容 |
|---|---|
| [docs/01-hardware.md](docs/01-hardware.md) | 硬件基线、原厂分区表、为什么必须重写 GPT |
| [docs/02-backup.md](docs/02-backup.md) | **动手前必做**：EDL 整机 eMMC 备份 |
| [docs/03-flash.md](docs/03-flash.md) | lk2nd、GPT、Debian rootfs、UFI001C 专用 boot |
| [docs/04-gadget-rndis.md](docs/04-gadget-rndis.md) | USB gadget：三个根因，从 Code 28 到能用 |
| [docs/05-bridge-and-ap.md](docs/05-bridge-and-ap.md) | 板端桥接 + 热点：`wlan0` 与 `usb0` 桥到 `br0` |
| [docs/06-pitfalls.md](docs/06-pitfalls.md) | 踩坑记录：每一条都是真实事故 |
| [docs/07-known-issues.md](docs/07-known-issues.md) | 已知问题：双设备互斥、下行速率 |

## 刷完能得到什么

- 板子从 eMMC 的 `rootfs` 冷启动 Debian 11 Bullseye（内核 `5.15.0-handsomekernel+`，aarch64）
- `wlan0` 发 Wi-Fi 热点，`usb0` 走 USB RNDIS，两者桥在 `br0` 上
- 板子自己不做 DHCP、不做 NAT —— 这两件事交给 Windows 侧，也正因为如此，手机拿到的地址由 Windows 网关分配，出口是电脑的网卡
- 实体 SIM 的 4G 能力保留（ModemManager 能识别 modem，但我的 SIM 当时是缺卡状态，4G 未实测）

## 动手前的三句话

1. **刷机不可逆。** OpenStick 会重写 GPT 和整条引导链，原厂安卓不再兼容。没有可验证的通用原厂安卓包，回滚只能靠你自己刷之前那份整机 eMMC 镜像 + 匹配的 loader。
2. **先备份，再动手。** 见 [docs/02-backup.md](docs/02-backup.md)。没有 `full_emmc.bin` 就别往下走。
3. **机型文件不能混用。** 只能用 UFI001C 专用的 boot 和 firmware。UFI001B、UFI003、QRZL903、UFI001W 的 boot/DTB/modem 都不能拿来用。

## 适用与不适用

**适用**：手上有一台 UFI001C（板号 `UFI001C_MB_V01`），愿意先做整机备份，能接受刷坏后自己用 EDL 救回来。

**不适用**：想找一键脚本的；没有备份条件的；把这块板子当生产设备的。

我没有在批量设备上验证过这套流程，只有我手上这一台。它是「我这么做成功了」，不是「你这么做一定成功」。

## 许可

文档采用 [MIT](LICENSE)。文中引用的 OpenStick、lk2nd、Debian、HandsomeMod 等第三方项目各有自己的许可，请遵守原项目条款。
