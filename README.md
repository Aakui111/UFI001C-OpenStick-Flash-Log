# UFI001C → OpenStick Debian 刷机历程

把一台 **UFI001C 随身 Wi-Fi**（高通 MSM8916 / 骁龙 410）从原厂安卓刷成 **OpenStick Debian 11**，并保留实体 SIM 的 4G 能力。

这不是一份照着敲就能成功的教程。这是我在 2026-12 月那几天真实的操作记录、失败现场和踩过的坑，脱敏后公开，希望能让下一个动手的人少掉几条命。

---

> ### ⚠️ 先确认你真的需要刷
>
> **如果你只是想让手机有网：不要刷。**
>
> 原厂 UFI001C 插上 SIM 卡、开机、手机连它的热点，就能用自己的 4G 上网。这是出厂功能，零改动，也不用这个仓库里的任何东西。
>
> **只有当你需要「把手机的流量交给另一台电脑，走那台电脑的网络出口」时**，刷机才有意义——比如宿舍里 giwifi 按设备数限制，电脑已登录，手机想蹭这条连接。原厂固件做不到这件事，因为它会把热点流量 NAT 到自己的 4G，USB 共享又是单向的。
>
> 而且在动手之前也值得先想想：同样的需求，一个支持桥接模式的旅行路由器可能比刷这块板子更省事，性能也更好（这块板子实测无线下行只有 0.14 MB/s 量级）。

---

> **配套项目**：[UFI001C-Gateway-Setup](https://github.com/Aakui111/UFI001C-Gateway-Setup) —— 刷完之后，让手机通过这块板子上网的那一半（Windows 侧的网关安装包）。两者合起来才是完整链路：手机 → 板子热点 → USB → 电脑网关 → 外网。

## 出处

刷机这条路**不是我自己摸出来的**。主线来自两处：

**酷安（Coolapk）** —— 最早是照着这三篇找的方向：

| 帖子 | 内容 |
|---|---|
| [高通骁龙芯片的随身 WiFi 入门刷机教程](https://www.coolapk.com/feed/37834896?shareKey=OTQ3NWNhOTZkY2UwNjJkZjRhNDI) | 怎么看板号、备份原厂系统和分区、怎么恢复 |
| [410 随身 WiFi 刷 OpenWrt 和 Debian 概述](https://www.coolapk.com/feed/36942430?s=YzdkMDkxNTcwZzY4YjNiYzVhegi1551) | 列出 `QRZL903` 等板型；提醒同类板的基带文件可能不同 |
| [UFi-W-001 Debian 11 系统分享](https://www.coolapk.com/feed/38087560?shareKey=ODBmYTMzNTM3NWZmNjNjMmIxMTA~) | 启动镜像的适用板型说明 |

**OpenStick 官方文档** —— 具体命令和工具链基本照着这里做：

- [UFI001 刷 Debian 指南](https://openstick.org/boards/ufi001/flashing/)
- [工具准备](https://openstick.org/getting-started/tools-setup/)
- [备份与安全](https://openstick.org/getting-started/backup-safety/)
- [UFI001 已知问题](https://openstick.org/boards/ufi001/known-problems/)

这两处给了「怎么做」。这份文档里属于我自己的是：每一步的**实际回读验证**、我踩的坑（12 条，全是真实事故）、失败现场，以及到今天**还没解决**的问题（双设备互斥、0.14 MB/s 的下行瓶颈）。

> 酷安原帖需要登录才能完整阅读，链接可能随帖子状态变化。如果打不开，用帖子标题去搜。

## 心路历程

天下苦 giwifi 的设备限制久矣。

一台电脑只能自己上网，手机想用就得另想办法。我手上正好有一台高中时买的 UFI001C 随身 Wi-Fi——插上卡它自己就能上 4G，可那用的是它自己的流量，不是我要的校园网。

我想让它变成「电脑的上游」：手机连它的热点，流量经 USB 进电脑，再由电脑那条已经登录的连接转发出去。

问题是原厂固件不给这个机会。它是安卓，热点没法桥到 USB，Windows 侧拿不到一块能用的网卡，整条链路断在第一步。

要说明白一件事：**如果你只是想让手机有网，到这里就可以停了。** 插卡开机、手机连热点，本来就能上，那是它出厂就有的功能，不用刷机。

我要的不是这个。

所以对我来说只剩下一条路：把板子刷掉。

刷机本身不难——步骤清楚、工具现成、照着做就行。难的是刷完之后那根 USB。

先是认不出来，Windows 报 Code 28。查下去是描述符缺了一段：HandsomeMod 的 `gc_rndis.c` 定义了 Microsoft OS 描述符，却没把它传给 `usb_create_function`，函数级的 `compatible_id` 是八个零字节。手工写进去，认出来了。

然后报 Code 10。

这一步卡了很久。驱动匹配对了、安装流程成功结束了、板子上一点错都不报，可网卡就是不起来。试过改设备级类别码，没用，证伪。最后是回到脚本本身：原版建好 RNDIS 链接之后，还有一段 `rm -f` 把它删掉——自己拆自己的路，而且拆得毫无声响。

最险的一次是我自己弄的。我给那段脚本打了个补丁，写着「任一步失败就 return 1」。它真的失败了，于是后面挂载、起 adbd、启用 gadget 全都没执行——ADB、RNDIS、USB 三条通道同时消失，板子从电脑上彻底不见。

那次我提前做的「回滚保护」是 `systemd-run` 的一个临时定时器。定时器是临时的，断电就没了。我按着同一根线重新上电，坏脚本照常执行。**那不是兜底，是我给自己画的假保险。**

救回来靠 9008：按住那颗小按键进 EDL，用 Firehose 只覆盖两个文件的数据区，GPT 和 inode 一个字节没动。

所以这份记录里，坑比步骤多。不是因为我笨，是因为这条路每一步都摆着一个「看起来成功了」的假象在等你。

## 目录

| 文档 | 内容 |
|---|---|
| [docs/00-stock-firmware.md](docs/00-stock-firmware.md) | 原厂固件探明：怎么认板号、管理页能读到什么 |
| [docs/01-hardware.md](docs/01-hardware.md) | 硬件基线、原厂分区表、为什么必须重写 GPT |
| [docs/01b-toolchain.md](docs/01b-toolchain.md) | Windows 工具链：五个坑，全在驱动和 Python 环境 |
| [docs/02-backup.md](docs/02-backup.md) | **动手前必做**：EDL 整机 eMMC 备份 |
| [docs/02b-backup-scripts.md](docs/02b-backup-scripts.md) | 备份脚本细节：三层结构、交叉校验、恢复 |
| [docs/03-flash.md](docs/03-flash.md) | lk2nd、GPT、Debian rootfs、UFI001C 专用 boot |
| [docs/03b-os-choices.md](docs/03b-os-choices.md) | Debian / Armbian / pmOS / OpenWrt 怎么选 |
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

**适用**：手上有一台 UFI001C（板号 `UFI001C_MB_V01`），**并且确实需要「把手机的流量交给另一台电脑转发」**，愿意先做整机备份，能接受刷坏后自己用 EDL 救回来。

**不适用**：
- **只想要手机有网**——原厂固件插卡就能用，刷机是纯纯的倒退；
- 想找一键脚本的；
- 没有备份条件的；
- 把这块板子当生产设备的。

我没有在批量设备上验证过这套流程，只有我手上这一台。它是「我这么做成功了」，不是「你这么做一定成功」。

## 许可

文档采用 [MIT](LICENSE)。文中引用的 OpenStick、lk2nd、Debian、HandsomeMod 等第三方项目各有自己的许可，请遵守原项目条款。
