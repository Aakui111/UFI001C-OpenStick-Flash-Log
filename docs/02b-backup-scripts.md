# 备份脚本与校验

EDL 的全盘备份不是一个命令就完事。我这套分三层，每一层都能独立验证。

## 三层结构

| 层 | 内容 | 能恢复什么 |
|---|---|---|
| `full_emmc.bin` | 整盘逐字节镜像 | 一切 |
| `partitions/` | 27 个分区各自一份 | 单个分区被刷坏时 |
| `backup-report.json` | 校验报告 | 证明前两层是好的 |

## 为什么要分区镜像

全盘镜像那么大，真出事的时候你只想恢复 `boot` 或者 `modemst1`，不想整盘写回去。

分区镜像还能和全盘做交叉校验——**同一段数据的两个独立来源，哈希对上才算备份可信**。

`fsc` / `fsg` / `modemst1` / `modemst2` / `persist` / `sec` / `modem` / `boot` / `aboot` / `recovery` 这十个是关键分区，任何一个坏了都影响开机或信号。

## 流程

```powershell
$root = '<work>'
$py   = "$root\host-tools\edl-venv\Scripts\python.exe"
$edl  = "$root\host-tools\edl-src\edl.py"
$loader = "$root\host-tools\loaders\<loader>.bin"
$out  = "$root\backups\ufi001c_<时间戳>"
```

**1. 读分区表**

```powershell
& $py $edl printgpt "--loader=$loader" --memory=eMMC
```

先确认能通。这一步失败通常意味着 9008 驱动没绑好，或者 loader 不匹配。

**2. 逐分区读**

```powershell
& $py $edl rl partitions/ --loader=$loader --memory=eMMC
```

**3. 整盘读**

```powershell
& $py $edl rf full_emmc.bin --loader=$loader --memory=eMMC
```

**4. 校验**

跑一遍校验器，比对分区镜像和全盘对应范围：

```powershell
& $py "$root\host-tools\check_backup.py" `
  --backup-dir $out `
  --parts "$out\partitions" `
  --report "$out\backup-report.json" `
  --full "$out\full_emmc.bin"
```

期望 `ok=true`、`warnings=[]`、`errors=[]`。

## 我这份备份的数字

| 项 | 值 |
|---|---|
| 全盘镜像 | 3,791,650,816 B |
| 分区镜像 | 27 个 |
| GPT | 两份（主 + 备份）交叉校验通过 |
| 报告 | `ok=true`、`warnings=[]`、`errors=[]` |
| 双盘 | 一块工作盘 + 一块独立本地盘 |

**7.1 GB，两份。** 别省这个空间。

## ADB 快速备份（可选）

如果设备还能 ADB 进去，可以做一份「软备份」——直接从 `/dev/block/` 逐个分区 `dd` 出来。

**它不是 EDL 备份的替代品。** EDL 读的是裸 eMMC 用户区，ADB 读的是内核视角下的分区视图，两者不能保证一致。软备份只在还没进 9008 前的早期做一次，当参考。

## 一条硬规则

**关键分区里的设备身份和校准数据，绝不能外传。**

`persist` / `sec` / `modemst*` 含设备唯一标识和射频校准。上传、发帖、求人帮看——都不行。

我这套备份只存在本地两块盘上，从没往外发过。这也是为什么本文档里所有路径都是 `<work>`，不给真实路径。

## 恢复

```powershell
& $py $edl wf $out\full_emmc.bin "--loader=$loader" --memory=eMMC
```

**我没有做过恢复演练。** 所以「这个备份能救回来」是判断，不是实测。真要用之前，建议先在别的不重要设备上走一遍。

继续：[刷机步骤](03-flash.md)。
