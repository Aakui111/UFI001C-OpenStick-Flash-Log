# 三个系统怎么选

OpenStick 这一代 msm8916 板子上能跑好几种 Linux。我在 2026-12 那几天把三套都下载并校验齐了，最后选了 Debian。

## 对比

| | OpenStick Debian | Armbian Noble | postmarketOS |
|---|---|---|---|
| 系统 | Debian 11 Bullseye | Ubuntu Noble | Alpine |
| 包管理 | `apt` | `apt` | `apk` |
| libc | glibc | glibc | musl |
| 内存占用 | 中等 | 较重 | 最轻 |
| 适合干什么 | 当 Linux 小主机、跑服务 | 完整 Ubuntu 生态 + Docker | 低内存、极简 |
| 上手难度 | 低 | 中 | 中（musl 会折磨人） |

## 我的选择：Debian

原因很简单：

- `apt` + glibc，**几乎所有教程和二进制都直接可用**
- 512 MB 内存跑得动，又不会像 Alpine 那样到处撞 musl 兼容问题
- 板子是 `UFI001C_MB_V01`，OpenStick 有**官方专用 boot 镜像**

Armbian 那套是从 `vip9418/msm8916-armbian` 来的，内核里带 `thwc,ufi001c` 和 `qcom,msm8916` 的 DTB 匹配，思路也能用。但要跑完整 Ubuntu + Docker，512 MB 内存会很难受，散热也压不住。

pmOS 是 Alpine，内存最省。代价是 musl 各种别扭，预编译二进制基本都要自己编。

## 一条重要的边界

**三套系统的 GPT / 引导链不是同一套，不能混刷。**

刷了 OpenStick base 之后，就锁在 OpenStick 的引导链上了。想换 Armbian 或 pmOS，得从头再来一遍 GPT。

这就是我为什么建议选择之前先问清楚「你到底要拿它干什么」——一旦开始刷，改主意成本很高。

## OpenWrt 呢

也能刷，但它是**路由器系统，不是 Linux 主机**。

- 想插卡当 4G 路由 / 热点、跑 PassWall / AdGuard / USB 共享 → OpenWrt 更合适
- 想 SSH 进去 `apt` 装东西、跑 Docker / Python 服务 → Debian / Armbian 更合适

OpenWrt 的包（我看到的那个还带了 Docker、Samba、Alist）跟 Debian 不是同一套 GPT / 引导链，不能混。

我当时的目标是「让这块板子当一个能跑服务的 Linux 主机，同时保留 4G」，所以选了 Debian。

## 我实际下的三套

都下了、都验了哈希，但只刷了 Debian：

| 系统 | 来源 | 状态 |
|---|---|---|
| OpenStick Debian | `OpenStick/OpenStick` release v1 | ✅ 刷了 |
| Armbian Noble | `vip9418/msm8916-armbian` | 下载校验过，未刷 |
| postmarketOS v26.06-4 | `roccoren/ufi001c-postmarketos` | 下载校验过，未刷 |

留着是为了万一 Debian 路线走不通，还有备选，不用重新下载。

## 关于 4G

三套系统都保留 UFI001C 的 modem / WCNSS 固件，所以理论上都能保 4G。

刷完之后 `mmcli` 能看到 modem、能读 LTE 能力，就算固件部分过了。但**能不能真的拨号上网，取决于 SIM 卡状态和运营商 APN**，那是另一回事。

见 [已知问题](07-known-issues.md#4-4g-没验收)。
