# 板端桥接与热点

目标：`wlan0` 发 Wi-Fi 热点，`usb0` 走 USB RNDIS，两者桥在 `br0` 上做二层转发。

板子**不做** DHCP、不做 NAT —— 这两件事全部交给 Windows 侧。板端只负责把无线帧和 USB 帧桥起来。

## 三个 NetworkManager 配置

| 名字 | 设备 | 角色 |
|---|---|---|
| `MPW-UFI-Bridge` | `br0` | 网桥本体 |
| `MPW-UFI-USB` | `usb0` | 网桥从属 |
| `MPW-UFI-AP` | `wlan0` | AP 热点 |

关键的几个属性：

**桥本体**

```
bridge.stp no
ipv4.method disabled
ipv6.method ignore
```

`stp no` 是因为这里只有两个端口、没有环路，开 STP 只会拖慢收敛。

**AP**

```
wifi.mode ap
wifi.band bg
wpa-psk
```

我最后把信道固定到 2.4 GHz 的 **channel 1**。原因是实测：自动选信道时手机连在信道 6，附近有 RSSI 约 −63/−64 dBm 的邻网重叠；固定到信道 1 后同一文件段实测从 1.091 MB/s 提到 1.823 MB/s，提升约 67%。

信道 1 是我这一轮有效样本里最快的，**不是全局最优证明**。逐信道扫的结果也很不稳定。

## 关闭板端 DHCP / NAT

```sh
systemctl disable --now dnsmasq
```

然后把 `iptables -t nat` 里的 MASQUERADE 规则删干净：

```sh
iptables -t nat -D POSTROUTING -s 192.168.0.0/16 ! -d 192.168.0.0/16 -j MASQUERADE
iptables -t nat -D POSTROUTING -s 192.168.0.0/16 -j MASQUERADE
iptables-save -t nat
```

最后一条应该只剩空表。

**为什么必须关掉**：这套方案里，DHCP 和 NAT 是 Windows 网关的职责。板端如果也做一份，两边会打架——手机可能拿到板端发的地址，但那个地址没有出口。

## 验证

```
br0 / usb0 / wlan0 三者 operstate = up
carrier = 1
桥成员实测: usb0 + wlan0
```

## 为什么要这么绕

我一开始想的是让 MyPublicWiFi 直接管这块板子，最后发现行不通：MPW 的 Wi-Fi Direct 后端通过 `SNat32.dll` 工作，而且它会**自己选网卡**——可能选到你的上联网卡，失败还可能回退到 Windows 的 Hosted AP。

要让 MPW 严格绑定到 RNDIS 接口、排除上联网卡、禁止回退，改造量比重写一个大。

所以最后换了个思路：

- **板子**只做二层桥（`wlan0` ↔ `usb0`）
- **Windows** 用一个自己写的网关进程做 DHCP / NAT / 转发，出口是电脑的网卡

Windows 那一半在配套仓库里：[UFI001C-Gateway-Setup](https://github.com/Aakui111/UFI001C-Gateway-Setup)。

另一个当时查到但没验证的点：OpenStick 的本地文档提到，NetworkManager 用普通 shared 热点会让 RNDIS 失效，AP 与 RNDIS 共存需要专门方案。我这条路（AP + 二层桥 + 板端不做三层）绕过了这个问题，但我只确认了普通 AP 能力，**没确认 P2P GO 或并发场景**。

继续：[踩坑记录](06-pitfalls.md)。
