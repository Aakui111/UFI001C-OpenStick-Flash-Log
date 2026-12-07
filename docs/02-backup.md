# 动手前必做：整机 eMMC 备份

**这一节是整份文档里最重要的部分。** 跳过它，后面任何一步写坏都可能让板子永久变砖。

## 为什么必须做

刷 OpenStick 会重写 GPT 和整条引导链。原厂安卓不再兼容，也没有可验证的通用原厂 Android 包可以刷回去。

唯一能回去的路是：**你刷之前那份完整 eMMC 镜像 + 与它匹配的 Firehose loader**。

我自己那份全盘镜像是 3,791,650,816 B，两个物理盘各存一份。这不是保守——我中途确实差点需要它。

## 怎么进入 EDL 9008（这一步最容易卡住）

板子上有个实体按键：

> **位置**：板子正面右上，二维码贴纸上方，银框黄心的那颗。

**操作顺序**（顺序错了进不去）：

1. 先拔掉 USB，确保板子断电
2. **按住**那颗按键不要松手
3. 保持按住的状态下，把 USB 插回电脑
4. 等 Windows 弹出「识别到新 USB 设备」的声音/提示，**这时才松手**

**不要碰按键旁边的焊盘。**

成功的话，Windows 设备列表里会出现 `QHSUSB__BULK`（`05C6:9008`）。

这个操作我在自己这台 `UFI001C_MB_V01` 上实测成功。

> **卡点预警**：这个设备一开始会报 **Code 28**（没有驱动）。需要手动装 Qualcomm QDLoader 9008 的 WinUSB 驱动——这一步要**管理员权限**，`pnputil` 和 Zadig 都要 UAC。我当初就卡在这里，工具连不上设备，什么也读不出来。先把驱动准备好再动手。

## 备份内容

| 项 | 值 |
|---|---|
| 全盘镜像 | `full_emmc.bin`，3,791,650,816 B |
| 分区镜像 | 27 个，每个 SHA-256 与全盘对应范围交叉校验一致 |
| 报告 | `backup-report.json`：`ok=true`、`warnings=[]`、`errors=[]` |
| 关键分区 | `fsc` / `fsg` / `modemst1` / `modemst2` / `persist` / `sec` / `modem` / `boot` / `aboot` / `recovery` 全部 `ok` |

**存两份物理盘。** 我当时一份在工作盘，一份在另一个本地盘。单个盘坏掉就全完了。

## ⚠️ 备份里含有不能公开的东西

`persist` / `sec` / `modemst*` 这些分区里含**设备身份信息**和**无线校准数据**。

- 不要上传到任何公开位置
- 不要贴进 issue、论坛、聊天
- 不要为了「求人帮看」把分区镜像发出去

我这份备份只留在本地，没有对外分享。

## 校验

备份完不要只看脚本说「成功」。重新跑一遍校验，把分区镜像的哈希和全盘对应范围的哈希对一遍：

```powershell
# 只读校验，不写设备
& $py "<work>\host-tools\check_backup.py" `
  --backup-dir "<backup-dir>" `
  --parts "<backup-dir>\partitions" `
  --report "<backup-dir>\backup-report.json" `
  --full "<backup-dir>\full_emmc.bin"
```

期望 `ok=true` 且 `warnings`、`errors` 都是空数组。

## 恢复（只在需要时）

**只有 EDL 9008 能恢复。** 其他模式都进不去。

```powershell
# 覆盖 eMMC user area。执行前反复确认设备是你那块、备份是那份。
& $py "<work>\host-tools\edl-src\edl.py" wf `
  "<backup-dir>\full_emmc.bin" `
  "--loader=<work>\host-tools\loaders\<loader>.bin" `
  --memory=eMMC
```

我**没有做过恢复演练**。所以严格来说，「这个备份能救回来」是我基于工具行为的判断，不是实测结论。你要是准备动手，建议先在一块不重要的设备上试一次恢复流程。

继续：[刷机步骤](03-flash.md)。
