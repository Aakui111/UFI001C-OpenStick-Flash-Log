# 硬件基线

## 板子

| 项 | 值 |
|---|---|
| 板号 | `UFI001C_MB_V01` |
| SoC | 高通 MSM8916 / 骁龙 410 |
| 内存 | 512 MB |
| 存储 | 4 GB eMMC |
| eMMC 总容量 | 7,405,568 sectors = 3,791,650,816 B |
| SIM | 外置实体卡槽，设备树默认外置 SIM |

MSM8916 这一代是高通低端 4G 方案，被大量随身 Wi-Fi / 4G 棒采用。OpenStick 项目就是围绕这类设备做的，所以有现成的 Debian 镜像和引导方案。

## 原厂 stock GPT（实测）

原厂共 27 个分区，关键几项：

| 分区 | 起始 LBA | 大小 |
|---|---|---|
| `boot` | 396384 | 32,768 sectors = 16 MiB |
| `system` | — | 1,638,400 sectors = 838,860,800 B（800 MiB） |
| `userdata` | — | 4,977,535 sectors = 2,548,497,920 B（约 2.55 GB） |

**没有 `rootfs` 分区。** 这是后续必须重写整张 GPT 的原因——OpenStick 的方案是把一个叫 `rootfs` 的分区塞进去装 Debian。

## OpenStick base GPT 的一个陷阱

OpenStick 放出来的 `gpt_both0.bin`（34,304 B，16 个表项）里，第 14 项名为 `rootfs`：

```
first_lba = 659456
last_lba  = 659455
```

`last_lba < first_lba`，也就是 **长度为 0**。

这不是坏文件。它是**给 lk2nd 在运行时补全的模板**——必须走 lk2nd 的 Fastboot `flash partition` 流程写进去，lk2nd 会在写入时算出真实长度。写入之后回读，`rootfs` 变为起始 sector 659456、length `0xCDDFBE00`，`boot` 为 64 MiB。

**直接拿这个模板去 EDL `w` 写，会把分区表写坏。** 我在这上面专门记了一条 [坑](06-pitfalls.md)。

## 引导镜像要对得上

`boot-ufi001c.img`（13,588,480 B）的 cmdline 里带着：

```
root=PARTUUID=a7ab80e8-e9d1-e8cd-f157-93f69b1d141e
```

这个 PARTUUID 必须等于 base GPT 里 `rootfs` 分区的 unique GUID。两者对不上就是刷完起不来——而且起不来的时候你只能靠 EDL 重来。

这也是为什么我坚持每一步写完都回读 `printgpt`，而不是相信脚本的「跑完了」。

## 目录结构（我当时的工作区）

为了脱敏，这里用相对路径表示：

```
<work>/
├── images/
│   ├── openstick-base/     # lk2nd、gpt_both0.bin、boot-generic.img
│   ├── debian/rootfs.img   # 919,755,256 B
│   ├── boot-ufi001c.img    # 13,588,480 B
│   └── firmware-ufi001c/   # 32 个 modem/WCNSS/MBA 固件
├── host-tools/
│   ├── edl-src/edl.py      # EDL 工具
│   ├── pyfastboot.py       # pyusb 版 fastboot 客户端
│   ├── loaders/            # 匹配的 Firehose loader
│   └── backup-ufi001c.ps1
├── backups/                # 整机 eMMC 备份，见 02-backup.md
├── logs/
└── staging/                # 临时脚本
```

下一节：[动手前必做：整机备份](02-backup.md)。
