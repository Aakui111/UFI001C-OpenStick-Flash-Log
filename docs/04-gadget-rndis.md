# USB gadget 与 RNDIS：三个根因

Debian 起来了，但 USB 插到 Windows 上什么也没有。这一节是整个过程里最花时间的部分。

目标：USB 一根线同时给 Windows 提供 **ADB**（管理通道）和 **RNDIS 网卡**（数据通道）。

## 根因一：设备级 WinUSB 吞掉了复合子接口

**现象**：Windows 只枚举出一个复合父设备 `18D1:D001`，把 Google 的 `android_winusb.inf` 绑成 WinUSB，然后**没有任何 `MI_xx` 子节点**。ADB 能通，RNDIS 根本不存在。

**原因**：原厂 gadget 的 USB 描述符让 Windows 把整个设备当成单个 WinUSB 设备处理，没有暴露复合接口。

**处置**：保留 VID `18d1`，PID 改成 `4EE4`，gadget 按 **RNDIS → ADB** 的顺序重建。顺序很重要——RNDIS 排前面，占 `MI_00`；ADB 落 `MI_02`。

**结果**：Windows 枚举出 `USB\VID_18D1&PID_4EE4\<serial>`（绑定 `usbccgp`），子接口 `MI_00` = RNDIS，`MI_02` = ADB。

## 根因二：RNDIS 缺 Microsoft OS 描述符（Code 28）

`MI_00` 出现了，但 Windows 报 **Code 28**（驱动未安装）。

**现象**：`MI_00` 的 Compatible IDs 只有 `USB\Class_02&SubClass_06&Prot_00`，也就是 CDC ECM 的类码。Windows 内置的 `rndiscmp.inf` 需要的是 `USB\MS_COMP_RNDIS&MS_SUBCOMP_5162001`，两个对不上。

**设备端实读**（`/sys/kernel/config/usb_gadget/g1/`）：

| 位置 | 值 | 判定 |
|---|---|---|
| `os_desc/use` | `1` | ✅ |
| `os_desc/qw_sign` | `MSFT100` | ✅ |
| `os_desc/b_vendor_code` | `0xbc` | ✅ |
| `os_desc/c1.1` 链接 | 存在 | ✅ |
| `functions/rndis.rndis.1/os_desc/interface.rndis/compatible_id` | **8 个 NUL** | ❌ |
| `functions/rndis.rndis.1/os_desc/interface.rndis/sub_compatible_id` | **8 个 NUL** | ❌ |

gadget 级描述符全对，但**函数级**的两个属性是空的。

**源码原因**：HandsomeMod 的 `gc_rndis.c` 里明明定义了

```c
static struct usb_os_desc f_os_desc = { RNDIS, 5162001 };
```

却没有把它传给 `usb_create_function`。而 `gc` 这个 CLI 也没有对应参数。所以**函数级属性永远是空的**，只能手工写。

**处置**：往那两个属性写入 `RNDIS` 和 `5162001`。

> **时序是硬约束**：必须在 `gc -e`（绑定 UDC、真正让设备上电枚举）**之前**写完。绑完再写就晚了。

## 根因三：MAC 写入时序 + configfs 链接路径

想给 RNDIS 设固定 MAC，结果又炸了。

**问题一：时机错了**

原脚本在 `gc -a rndis` 之后写 `dev_addr` / `host_addr`。这时函数已经被 link 进配置，`opts->refcnt > 0`，内核拒绝修改。

- 上游内核返回 `EBUSY`
- 这台机器的厂商内核实测报 `I/O error`

**正确顺序**：

```
unlink configs/c1.1/rndis.1  →  写 MAC  →  回读确认  →  重新 link
```

**问题二：相对路径建链被拒**

重新 link 的时候，用相对路径：

```sh
ln -s ../../functions/rndis.rndis.1 configs/c1.1/rndis.1
```

内核判 `ENOENT`。

改绝对路径，同一个位置、同一个目标，立即成功：

```sh
ln -s /sys/kernel/config/usb_gadget/g1/functions/rndis.rndis.1 configs/c1.1/rndis.1
```

## 然后报 Code 10

修完这三个，Windows 能认出 `MI_01` 是 `Remote NDIS Compatible Device`，`rndiscmp.inf` 也装上了，硬件 ID 匹配 `USB\MS_COMP_RNDIS&MS_SUBCOMP_5162001`。

然后报 **Code 10**，`ProblemStatus 0xC0000001`，接口 LinkSpeed 0 bps。

我试过但**证伪**的方向：

**设备级 IAD 类别码 `EF/02/01`** —— 思路是让 Windows 把设备识别成「复合设备」。脚本先建 180 秒独立回滚 timer，再解绑 UDC、写类别码、回读、重绑。

结果：apply 成功，父设备和 ADB 都恢复了，但 `MI_01` 仍然 Code 10。

**结论：设备级 IAD 类别码不是根因，这条路别再走了。**

当时查到的线索：

- `setupapi.dev.log` 显示 `rndiscmp.inf` 的选择和安装流程**成功结束**，post-install 仍是 `0x0A` / `0xC0000001`
- Kernel-PnP Event 411 只给通用 `STATUS_UNSUCCESSFUL`，没有更细的内部错误
- 在 Microsoft 的 RNDIS 状态表里，`0xC0000001` 也对应 `RNDIS_STATUS_FAILURE`，但那本该出现在 `REMOTE_NDIS_INITIALIZE_CMPLT` 的响应里——不能只凭 PnP 的 ProblemStatus 就断定线上响应就是这个值
- 板端 `dmesg` / `journalctl -k` 在操作时段**没有任何** RNDIS、endpoint 或握手错误

**当时想到但没做成的路**：用 `logman` 建一个短时 `FullDataBusTrace`，覆盖三个 USB ETW provider：

```
Microsoft-Windows-USB-USBXHCI
Microsoft-Windows-USB-UCX
Microsoft-Windows-USB-USBHUB3
```

启动 trace 后只重启 `MI_01`，解析 ETL 里 `REMOTE_NDIS_INITIALIZE`、`INITIALIZE_CMPLT` 的 Status 字段和后续 OID Query/Set。这能直接分出是设备侧的初始化响应有问题，还是 Windows 侧的驱动栈问题。但自动化会话不是管理员，`pnputil /restart-device` 要管理员，所以这条**没做成**。

**真正的原因不在描述符，也不在驱动栈，在启动脚本。**

原版 `mobian-usb-gadget` 在 `gc -a rndis` 建立链接之后，还有一段 `rm -f "$RNDIS_LINK"` 把它删掉。`gc -a` 自建的链接没了，RNDIS 功能还挂在 configfs 里，却没有进配置——Windows 侧看到的是一个起来了却握不上手的 miniport，正是 Code 10 的样子。板端 dmesg 干净、驱动匹配正确、安装流程成功，全都对得上，因为设备端根本没报错，它只是把路拆了。

删掉那一段、保留 `gc -a rndis` 自建的链接之后：ADB 与 RNDIS 同时挂在 `c1.1` 里，UDC `ci_hdrc.0`，Windows 侧「以太网 3」变为 Up。**这一条是实测解决的，不是推测。**

## 一个隐藏的竞态

旧版 `mobian-usb-gadget` 脚本有个顺序问题：

- 第 14–16 行：`gc -a rndis`，指向 `configs/c1.1/rndis.1`
- 第 40–42 行：**立即**尝试建链
- 第 58 行：才 `gc -a ffs` 创建 ADB 和 config

目标目录还不存在的时候建链失败，而且**后面不会重试**。

修正版把顺序调成：先建 RNDIS/FFS 函数，等配置路径存在后再检查/补建链接，最后才 `gc -e` 启用 gadget。

这处竞态和上面那段自伤解链**不是同一个问题**：竞态是链接在配置目录出现之前就建、建失败；自伤解链是 `gc -a rndis` 建好了又自己删掉。

最终装上板子的是删掉自伤解链那一版。顺序那处我只做了离线候选，**没有单独验证过「只改顺序、不删 `rm -f`」会怎样**，所以这两处各占多少，我说不清。当时枚举到的链接是存在的，因此竞态本身不解释那次的 Code 10。

## 最危险的一次：改坏 gadget 脚本，三条通道同时断

我往 `/usr/sbin/mobian-usb-gadget` 里插了一段：在 `gc -a ffs` 之后写 RNDIS 的 `dev_addr` / `host_addr`、校验、补 `configs/c1.1/rndis.1`，任一步失败就 `return 1`。

**这段一旦失败就短路了后面所有步骤**：`mkdir /dev/usb-ffs/adb`、`mount -t functionfs`、`adbd -D`、`gc -e` 全都不执行。

结果：gadget 没启用，ADB / RNDIS / USB 节点**同时消失**。

回滚保护是 `systemd-run --on-active` 的临时 timer——**断电即失效**。如果这时候板子重启，坏脚本会照常执行，板子彻底失联。

末次实测：ADB 列表空；Windows 的 205 个在场设备里没有 `VID_18D1&PID_4EE4`，也没有 `VID_05C6&PID_9008`；COM1 能打开但零字节；Wi-Fi 扫描只有 1 个 SSID。

**教训**：改这种单通道设备的管理脚本，`systemd-run` 定时器不算兜底。要么先确保有一条与待改通道无关的恢复路径，要么别改。

继续：[板端桥接与热点](05-bridge-and-ap.md)。
