# 踩坑记录

每一条都是真实事故，不是「可能遇到的问题」。

---

## 1. GPT 模板不能直接用 EDL 写

`gpt_both0.bin` 里 `rootfs` 表项长度是 0（`first_lba=659456`, `last_lba=659455`）。它是个模板，靠 lk2nd 在 Fastboot 写入时补全真实长度。

**直接 EDL `w` 写会把分区表写坏。**

正确做法：Fastboot `flash partition`，写完 `printgpt` 回读确认 length 变成 `0xCDDFBE00`。

---

## 2. 官方 `flash.bat` 不能直接跑

脚本里先 `erase boot`，而且**不检查每一条 fastboot 返回是否成功**——失败了继续往下写。

「脚本跑完了」不等于「刷写成功了」。

我加了个备份门禁的包装脚本，但它转调的还是同一个 `flash.bat`，所以同一缺陷依然存在。

**只能一步一步走、一步一步核对。**

---

## 3. Windows `fastboot.exe` 认不到 `18D1:D00D`

设备实际枚举正常，问题在工具/驱动枚举路径。

用基于 libusb/pyusb 的客户端可以直连。但那个客户端也有个坑：`DATA` 响应处理要修，不修就传不稳。

> 不要因为 `fastboot.exe` 报错就断定设备没进 fastboot。

---

## 4. 大 sparse rootfs 要走 EDL，reset 的报错不要当真

rootfs 超出 Fastboot 单次下载上限，改用 EDL 原生 sparse 写入。

写完之后 reset 阶段报 `USBError(32, 'Pipe error')` —— 这是在**写入已完成之后**的重置阶段发生的，不是 rootfs 写失败。

看到这个报错去重刷，纯属浪费时间和寿命。

---

## 5. 竖线在远端 shell 里会变成管道

我在远端执行：

```sh
grep -nE 'RNDIS|ln -s|gc -a|gc -e' file
```

**没加引号**。竖线被当成管道符，实际串成了：

```sh
grep -E 'RNDIS' | ln -s | gc -a | gc -e
```

结果：UDC 解绑，USB 从 Windows 上直接消失，只能物理拔插重启。

> 一条「只读的命令」也能把设备搞掉线。

---

## 6. configfs 建链要用绝对路径

```sh
ln -s ../../functions/rndis.rndis.1 configs/c1.1/rndis.1   # ENOENT
ln -s /sys/kernel/config/usb_gadget/g1/functions/rndis.rndis.1 configs/c1.1/rndis.1  # OK
```

同一个位置、同一个目标，相对路径被内核判 `ENOENT`，绝对路径立即成功。

---

## 7. MAC 必须在 link 之前写

`gc -a rndis` 之后，函数已经 link 进配置，`opts->refcnt > 0`，内核拒绝改 `dev_addr` / `host_addr`。

顺序必须是：`unlink` → 写 MAC → 回读 → 重新 `link`。

---

## 8. `systemd-run --on-active` 不是回滚兜底

它是临时 timer，**断电即失效**。

我改坏 gadget 脚本那次，回滚保护就是这玩意。如果当时板子重启，坏脚本会照常执行，彻底失联。

改单通道设备的管理脚本之前，先确认有一条**与待改通道无关**的恢复路径。

---

## 9. 设备级 IAD 类别码 `EF/02/01` 是条死路

想让 Windows 把设备识别成复合设备，改了设备级类别码。

apply 成功、父设备和 ADB 都恢复，`MI_01` 仍然 Code 10。

**这个方向已经证伪，别再试。**

---

## 10. 板子时钟是错的

板端时钟停在 2021 年，和真实日期差很远。

journal 时间只能用相对顺序，不能和电脑/手机的墙钟直接并排比。

做因果对齐的时候，我是按两端的运行时长换算，只取近似，不当作毫秒级证据。

---

## 11. 机型文件不能混用

UFI001B / UFI003 / QRZL903 / UFI001W 的 boot、DTB、modem 固件跟 UFI001C 都不通用。

`fsc` / `fsg` / `modemst1` / `modemst2` 这四个**必须从你自己的备份里取**——里面是这台设备的校准数据。

---

## 12. 恢复入口只有 EDL 全盘镜像

OpenStick 重写了 GPT 和引导链，原厂安卓不再兼容。没有可验证的通用原厂 Android 包。

回滚只能靠 `full_emmc.bin` + 匹配的 loader。

而且我**没有做过恢复演练**——所以「这个备份真的能救回来」是判断，不是实测。

继续：[已知问题](07-known-issues.md)。
